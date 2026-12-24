<script>
	import { browser } from '$app/environment';
	import { page } from '$app/stores';
	import { webVitals } from '$lib/vitals';
	import Header from './Header.svelte';

	import './styles.css';

	/** @type {import('./$types').LayoutServerData} */
	export let data;

	$: if (browser && data?.analyticsId) {
		webVitals({
			path: $page.url.pathname,
			params: $page.params,
			analyticsId: data.analyticsId
		});
	}
</script>

<div class="app">
	<Header />

	<main id="main-content" tabindex="-1">
		<slot />
	</main>

	<footer>
		<p>Amish Dahal <span aria-hidden="true">·</span> Civil Engineering student <span aria-hidden="true">·</span> Nepal</p>
	</footer>
</div>

<style>
	.app {
		display: flex;
		min-height: 100vh;
		flex-direction: column;
	}

	main {
		width: 100%;
		max-width: 72rem;
		flex: 1;
		margin: 0 auto;
		padding: 0 2rem;
		box-sizing: border-box;
	}

	footer {
		display: flex;
		justify-content: center;
		border-top: 1px solid var(--color-line);
		padding: 1.4rem 1rem;
		color: var(--color-faint);
		text-align: center;
	}

	footer p {
		margin: 0;
		font-size: 0.72rem;
		letter-spacing: 0.02em;
	}

	footer span {
		padding-inline: 0.35rem;
		color: var(--color-accent);
	}

	main:focus {
		outline: none;
	}

	@media (max-width: 480px) {
		main {
			padding-inline: 1.25rem;
		}
	}
</style>