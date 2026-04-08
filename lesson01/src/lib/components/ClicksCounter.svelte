<script>
    let { initialCount } = $props();
    
    let count = $state(initialCount); //definisce una variabile
    let doubled = $derived(count * 2); //derived è come se fosse una funzione con input e output analizza tutti glie elementi di state citati nelle graffe
</script>

<h3>Clicks Counter</h3>

<button onclick={() => count++}>
    Clicks: {count}
</button>

<span>Doubled: {doubled}</span>