<script>
	import Select from 'svelte-select';
  import Config from './config.json'

  // prop for url search params: ?select=opt1,opt2
	export let searchParams = [];

	// initial Config.items from searchParams
	let initialSelections = [];
	for(let v of searchParams){
		for (let i of Config.items){
			if (i.value == v){
				initialSelections = [...initialSelections,i]
			}
		}
	}

	// actual selection stored here
	let selections = {};
	setSelections(initialSelections);

	// link for this set of selections
	$: link = searchParams.join(",")

	function setSelections(items){
		console.log("setSelections() called...")
		
		for(let g of Config.groups){
			selections[g.name] = [];
			searchParams = [];
		}

		if(!items){
			return;
		}

		for (let select of items){
			for(let g of Config.groups){
				if (select.group == g.name) {
					selections[g.name] = [...selections[g.name], select];
					searchParams = [...searchParams, select.value]
				}
			}
		}
	}

	function handleSelect(items) {
		console.log("handleSelect() called...")
		setSelections(items ?? [])
	}

	const groupBy = (item) => item.group;

	const FOURTEEN_DAYS = 12096e5;
	const WITHDRAWL_DEADLINE = new Date(Date.now() + FOURTEEN_DAYS);
	const DEADLINE_STRING = `${WITHDRAWL_DEADLINE.getFullYear()}-${WITHDRAWL_DEADLINE.getMonth() + 1}-${WITHDRAWL_DEADLINE.getDate()}`

	function setBlankField(values) {
		const test = values.test

		console.log(test)
	}
</script>

<style>
  .app-container {
    width: 100vw;
		height: 100vh;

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
				display: flex;
				align-items: center;
				justify-content: center;
				flex-direction: column;
		
				.email-text{
					border: 1px solid #d8dbdf;
					border-radius: 3px;
					padding: 20px;
		
					p {
						margin: 0px;
					}
				}

				.tools {
					margin-top: 0.5rem;
					display: flex;
					justify-content: space-evenly;
					flex-direction: row;
					width: 100%;
					align-items: center;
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
					value={initialSelections} 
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
					{#if selections[group.name].length > 0 }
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
		
			<div class="tools">
				<button>
					<a href="?select={ link }">Email Link</a>
				</button>
			</div>
		</div>
	</div>

	<div class="email-blank-space-text-fields">
		<div class="constant column">
			<h1>Constant Fields</h1>
			<input type="text" name="addressee" id="addressee" placeholder="Addressee">
			<input type="text" name="sender" id="sender" placeholder="Sender">
			<input type="text" name="deposit-link" id="deposit-link" placeholder="Deposit Link">
		</div>
		<div class="required column">
			<h1>Required</h1>
			<input type="text" name="other-requirement" id="other-requirement" placeholder="Other Requirement">
		</div>
		<div class="suggestion column">
			<h1>Suggestion</h1>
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
