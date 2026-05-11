<script>
	 let name= "Mercylinah";
	 let hairColour ="Ginger"

	 const handleClick = () => {
		hairColour = "Black"
	 };

	 const handleInput = (e) => {
hairColor = e.target.value;
	 };

</script>

<main>
	<h1>Hello {name}!</h1>
	<p style = "color: {hairColour}">{hairColour} Hair</p>
	<button on:click={handleClick}>Change Hair color</button>
	<input type = "text" bind:value = {hairColour}>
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