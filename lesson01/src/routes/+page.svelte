<script>
    let count = $state(0); //definisce una variabile
    let doubled = $derived(count * 2); //derived è come se fosse una funzione con input e output
        //analizza tutti glie elementi di state citati nelle graffe

    console.log('Hello World');
</script>

<h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>

<button onclick={() => count++}>
    Clicks: {count}
</button>

<span>Doubled: {doubled}</span>

<style>
	h1 {
		color: #9e6c6c;
	}
</style>