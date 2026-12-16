<script>
	import Select from 'svelte-select';
  import Standard from './standard.json';
	import Dataset from './dataset.json'
	import Withdrawal from './withdrawal.json'

	const MODES = new Set([
		'standard',
		'dataset',
		'withdrawal'
	]);

	function setMode() {
		const NEW_MODE = document.getElementById("mode-selector").value;

		MODES.forEach(mode => {
			const ELEMENTS = [...document.getElementsByClassName(mode)];
			
			if (mode === NEW_MODE) {
				ELEMENTS.forEach(element => {
					element.classList.remove('hidden');
				});
			} else {
				ELEMENTS.forEach(element => {
					element.classList.add('hidden');
				});
			}
		});

		setTimeout(() => {
			setSelectedItems();
		}, 1);
	}

	// actual selection stored here
	let selections = {};

	function setSelections(items){
		for(let g of Standard.groups){
			selections[g.name] = [];
		}

		if(!items){
			return;
		}

		for (let select of items){
			for(let g of Standard.groups){
				if (select.group == g.name) {
					selections[g.name] = [...selections[g.name], select];
				}
			}
		}
	}

	function handleSelect(items) {
		setSelections(items ?? []);
		setTimeout(() => {
			setSelectedItems();
		}, 1);
	}

	const groupBy = (item) => item.group;

	const FOURTEEN_DAYS = 12096e5;
	const WITHDRAWAL_DEADLINE = new Date(Date.now() + FOURTEEN_DAYS);
	const DEADLINE_STRING = `${WITHDRAWAL_DEADLINE.getFullYear()}-${WITHDRAWAL_DEADLINE.getMonth() + 1}-${WITHDRAWAL_DEADLINE.getDate()}`;

	function setSelectedItems() {
		let idSet = new Set();

		document.querySelectorAll('input').forEach(input => {
			const NAME = input.name;
			const ID = input.id;
	
			if ((ID === NAME) && (NAME != "" || ID != "")) {				
				idSet.add(ID);
			}
		});
		
		idSet.forEach(id => {
			inputHandler(id, "SKIP");
		});
	}

	function inputHandler(classIDName, defaultValue) {
		let newValue = document.getElementById(classIDName).value;
		const ELEMENT = [...document.getElementsByClassName(classIDName)];
		
		const DATE_FORMAT_REGEX = /^\d{4}-\d{2}-\d{2}$/;
		
		if (DATE_FORMAT_REGEX.test(newValue)) {
			const DATE_VALUES = newValue.split('-');
			const MONTHS = [ "January", "February", "March", "April", "May", "June", 
           					"July", "August", "September", "October", "November", "December" ];
			
			newValue = `${MONTHS[DATE_VALUES[1] - 1]} ${DATE_VALUES[2]}, ${DATE_VALUES[0]}`;
		}

		ELEMENT.forEach(e => {
			if (newValue === "" && defaultValue === "SKIP") { // Allows setSelectedItems() to populate fields properly when they render on the page 
				return;
			} else if (newValue === "") {
				e.textContent = defaultValue;
			} else {
				e.textContent = newValue;
			}
		});
	}

	function setDepositLink(anchorClassName, inputId) {
		const NEW_LINK = document.getElementById(inputId).value;
		const ANCHORS = [...document.getElementsByClassName(anchorClassName)];

		ANCHORS.forEach(a => {
			a.href = NEW_LINK;
		});
	}

	setTimeout(() => {
		const SELECT_INPUT = document.querySelector('.svelte-wcuznj');

		SELECT_INPUT.ariaLabel = "Select template items";
	}, 1);
</script>

<style>
  .app-container {
    width: 100vw;
		height: 100vh;

		.email-template {
			display: flex;
			flex-direction: row;
			flex-wrap: wrap;
			padding: 8px;
			justify-content: space-between;

			.left {
				width: calc(40% - 16px);
				padding: 0px 8px;

				.mode-selection {
					display: flex;
					flex-direction: row;
					align-items: center;
					
					label {
						margin-right: 0.5rem;
					}

					select {
						margin-bottom: 0;
					}
				}
				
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
				min-width: 580px;;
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
					overflow-y: scroll;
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
				min-width: 170px;

				input {
					width: 100%;
					max-width: 80%;
				}
			}
		}
  }
</style>

<div class="app-container">
	<div class="email-template">
		<div class="left">
			<div class="mode-selection">
				<label for="mode-selector">Template Selection:</label>
				<select name="mode-selector" id="mode-selector" on:change={() => setMode()}>
					{#each MODES as mode}
						<option value="{mode}">{@html mode.charAt(0).toUpperCase() + mode.slice(1)}</option>
					{/each}
				</select>
			</div>
			<hr>
			<div class="email-select">
				<div class="standard">
					<Select
						items={Standard.items}
						closeListOnChange={false}
						listOpen={true}
						oninput={handleSelect}
						multiple={true}
						placeholder="Please select template items..."
						{groupBy}
					>
					</Select>
				</div>
			</div>
		</div>
	
		<div class="right">
			<div class="email-text">
				<div class="standard">
					{@html Standard.preamble}
					{#each Standard.groups as group}
						{#if selections[group.name]?.length > 0 }
							<p>{@html group.preamble}</p>
							<ul>
								{#each selections[group.name] as i}
									<li><b>{i.label}</b>: {@html i.description}</li>
								{/each}
							</ul>
						{/if}
					{/each}
					{@html Standard.postscript}
				</div>

				<div class="dataset hidden">
					{@html Dataset.preamble}
					{@html Dataset.list}
					{@html Dataset.postscript}
				</div>

				<div class="withdrawal hidden">
					{@html Withdrawal.preamble}
					{@html Withdrawal.description}
					{@html Withdrawal.postscript}
				</div>
			</div>
		</div>
	</div>

	<div class="email-blank-space-text-fields">
		<div class="constant column">
			<h1>Constant Fields</h1>
			<input
				type="text"
				name="email-addressee"
				id="email-addressee"
				placeholder="Addressee"
				on:input={() => inputHandler("email-addressee", "[ADDRESSEE]")}
				data-1p-ignore
				data-lpignore="true"
				aria-label="Email Addressee"
			>
			<input
				type="text"
				name="email-sender"
				id="email-sender"
				placeholder="Sender"
				on:input={() => inputHandler("email-sender", "[SENDER]")}
				aria-label="Email Sender"
			>
			<input 
				type="text"
				name="deposit-text"
				id="deposit-text"
				placeholder="Deposit Title"
				on:input={() => inputHandler("deposit-text", "[DEPOSIT TITLE & LINK]")}
				aria-label="Deposit Link Text"
			>
			<input
				type="url"
				name="deposit-link"
				id="deposit-link"
				placeholder="Deposit Link"
				on:input={() => setDepositLink("deposit-text", "deposit-link")}
				aria-label="Deposit Link URL"
			>
		</div>

		<div class="standard required column">
			<h1>Required</h1>
			<input
				type="text"
				name="signature-page-number"
				id="signature-page-number"
				placeholder="Page Number"
				on:input={() => inputHandler("signature-page-number", "[PAGE NUMBER]")}
				aria-label="Signature Page Number"
			>
			<input
				type="text"
				name="other-requirement"
				id="other-requirement"
				placeholder="Other Requirement"
				on:input={() => inputHandler("other-requirement", "[OTHER REQUIREMENT...]")}
				aria-label="Other Requirement"
			>
		</div>

		<div class="standard suggestion column">
			<h1>Suggestion</h1>
			<input
				type="text"
				name="software-license"
				id="software-license"
				placeholder="Software License"
				on:input={() => inputHandler("software-license", "[LICENSE]")}
				aria-label="Software License"
			>
			<input
				type="text"
				name="other-suggestion"
				id="other-suggestion"
				placeholder="Other Suggestion"
				on:input={() => inputHandler("other-suggestion", "[OTHER SUGGESTION...]")}
				aria-label="Other Suggestion"
			>
		</div>

		<div class="standard correction column">
			<h1>Correction</h1>
			<input
				type="text"
				name="other-correction"
				id="other-correction"
				placeholder="Other Correction"
				on:input={() => inputHandler("other-correction", "[OTHER CORRECTION...]")}
				aria-label="Other Correction"
			>
		</div>
		
		<div class="withdrawal hidden column">
			<h1>Withdrawal</h1>
			<input
				type="date"
				name="provided-by"
				id="provided-by"
				value="{DEADLINE_STRING}"
				on:input={() => inputHandler("provided-by", "[DATE]")}
				aria-label="Provided by"
			>
			<input
				type="text"
				name="expected-outcome"
				id="expected-outcome"
				placeholder="Expected Outcome"
				on:input={() => inputHandler("expected-outcome", "[EXPECTED OUTCOME...]")}
				aria-label="expected outcome"
			>
		</div>
	</div>
</div>
