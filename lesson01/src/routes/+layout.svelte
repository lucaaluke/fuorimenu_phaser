<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

{@render children()}

<footer>
	<p>&copy; 2026 polimi. All rights reserved.</p>
</footer>

<style>
	:global(p) {
		color: #76c932;
	}
</style>