<script>
	 let firstname = "Dylan";
	 let lastname = "James"
	 let beltColor = "black";

	//  reactive value
	$: fullname = `${firstname} ${lastname}`;
	// single reactive logging - logs when changes

	$: console.log(red);
	// multi reactive
	// logs when one variable changes
	$: {
		console.log(firstname);
		console.log(lastname);
	};

	 const updateBelt = () => {
		beltColor = "Rainbow";
	 }
	 const handleInput = (e) => {
		beltColor = e.target.value;
	 }
</script>

<main>
	<h1>Hello {fullname}!</h1>
	<p style="color:{beltColor}">{beltColor} belt!</p>
		<input type="text" placeholder="FirstName" bind:value={firstname}>
		<input type="text" placeholder="LastName" bind:value={lastname}>
	 <input type="text" placeholder="BeltColor" bind:value={beltColor}>

</main>

<style>
	main {
		text-align: center;
		padding: 1em;
		max-width: 240px;
		margin: 0 auto;
	}

	h1 {
		color: #ff3e00;
		text-transform: uppercase;
		font-size: 4em;
		font-weight: 100;
	}

	@media (min-width: 640px) {
		main {
			max-width: none;
		}
	}
</style>