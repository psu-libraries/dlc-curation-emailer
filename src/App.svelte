<script>
	import Select from 'svelte-select';
  import Config from './config.json'

	// actual selection stored here
	let selections = {};

	function setSelections(items){
		for(let g of Config.groups){
			selections[g.name] = [];
		}

		if(!items){
			return;
		}

		for (let select of items){
			for(let g of Config.groups){
				if (select.group == g.name) {
					selections[g.name] = [...selections[g.name], select];
				}
			}
		}
	}

	function handleSelect(items) {
		setSelections(items ?? [])
	}

	const groupBy = (item) => item.group;

	const FOURTEEN_DAYS = 12096e5;
	const WITHDRAWL_DEADLINE = new Date(Date.now() + FOURTEEN_DAYS);
	const DEADLINE_STRING = `${WITHDRAWL_DEADLINE.getFullYear()}-${WITHDRAWL_DEADLINE.getMonth() + 1}-${WITHDRAWL_DEADLINE.getDate()}`

	function setBlankField(values) {
		const test = values.test
	}
</script>

<style>
  .app-container {
    width: 100vw;
		height: 100vh;

		user-select: none;
		-webkit-user-select: none;
		-moz-user-select: none;

		.email-template {
			display: flex;
			flex-direction: row;
			padding: 8px;
			justify-content: space-between;

			.left {
				width: calc(40% - 16px);
				padding: 0px 8px;
				.email-select {
				--height: 40px;
				--multiItemBorderRadius: 2px;
				--multiClearHeight: 10px;
				--multiClearWidth: 10px;
				--multiClearTop: 11px;
				--multiClearRadius: 50%;
				}
			}
	
			.right {
				width: 60%;
				max-height: 50vh;
				height: 50vh;
				display: flex;
				align-items: center;
				justify-content: center;
				flex-direction: column;

				user-select: text;
				-webkit-user-select: text;
				-moz-user-select: text;
		
				.email-text{
					max-height: 50vh;
					height: 50vh;
					overflow: scroll;
					border: 1px solid #d8dbdf;
					border-radius: 3px;
					padding: 20px;
		
					p {
						margin: 0px;
					}
				}
			}
		}

		.email-blank-space-text-fields {
			padding: 8px;
			display: flex;
			flex-direction: row;
			flex-wrap: wrap;
			justify-content: space-evenly;
			
			.column {
				width: 20%;
				text-align: center;
			}
		}
  }
</style>

<div class="app-container">
	<div class="email-template">
		<div class="left">
			<div class="email-select">
				<Select
					items={Config.items}
					closeListOnChange={false}
					listOpen={true}
					oninput={handleSelect}
					multiple={true}
					{groupBy}
				>
				</Select>
			</div>
		</div>
	
		<div class="right">
			<div class="email-text">
				{@html Config.preamble}
				{#each Config.groups as group}
					{#if selections[group.name]?.length > 0 }
						<p>{@html group.preamble}</p>
						<ul>
							{#each selections[group.name] as i}
								<li><b>{i.label}</b>: {@html i.description}</li>
							{/each}
						</ul>
					{/if}
				{/each}
				{@html Config.postscript}
			</div>
		</div>
	</div>

	<div class="email-blank-space-text-fields">
	<!-- TODO change the below names and ids to the labels used in the config.json (where appropriate). This should simplify activation. -->
		<div class="constant column">
			<h1>Constant Fields</h1>
			<input type="text" name="addressee" id="addressee" placeholder="Addressee">
			<input type="text" name="sender" id="sender" placeholder="Sender">
			<input type="text" name="deposit-link" id="deposit-link" placeholder="Deposit Link">
		</div>
		<div class="required column">
			<h1>Required</h1>
			<input type="number" name="signature-page-number" id="signature-page-number" placeholder="0">
			<input type="text" name="other-requirement" id="other-requirement" placeholder="Other Requirement">
		</div>
		<div class="suggestion column">
			<h1>Suggestion</h1>
			<input type="text" name="software-license" id="software-license" placeholder="Software License">
			<input type="text" name="other-suggestion" id="other-suggestion" placeholder="Other Suggestion">
		</div>
		<div class="correction column">
			<h1>Correction</h1>
			<input type="text" name="other-correction" id="other-correction" placeholder="Other Correction">
		</div>
		<div class="withdrawl column">
			<h1>Withdrawl</h1>
			<input type="date" name="provided-by" id="provided-by" value="{DEADLINE_STRING}">
			<input type="text" name="expected-outcome" id="expected-outcome" placeholder="Expected outcome">
		</div>
	</div>
</div>
