<script>
	import { onMount } from 'svelte';

	let theme = 'light';

	onMount(() => {
		const savedTheme = localStorage.getItem('amish-theme');
		theme = savedTheme === 'dark' ? 'dark' : 'light';
		document.documentElement.dataset.theme = theme;
	});

	function toggleTheme() {
		theme = theme === 'light' ? 'dark' : 'light';
		document.documentElement.dataset.theme = theme;
		localStorage.setItem('amish-theme', theme);
	}
</script>

<header>
	<a class="skip-link" href="#main-content">Skip to content</a>
	<a class="brand" href="/" aria-label="Amish Dahal home">
		<span>AD.</span>
		<strong>Amish Dahal</strong>
	</a>

	<div class="header-actions">
		<nav aria-label="Main navigation">
			<a href="/#about">About</a>
			<a href="/#contact">Contact</a>
		</nav>
		<button
			class="theme-toggle"
			type="button"
			on:click={toggleTheme}
			aria-label={theme === 'light' ? 'Switch to dark theme' : 'Switch to light theme'}
			title={theme === 'light' ? 'Switch to dark theme' : 'Switch to light theme'}
		>
			<span aria-hidden="true">{theme === 'light' ? '◐' : '☼'}</span>
			<span class="toggle-label">{theme === 'light' ? 'Dark' : 'Light'}</span>
		</button>
	</div>
</header>

<style>
	header {
		position: sticky;
		top: 0;
		z-index: 20;
		display: flex;
		min-height: 4.6rem;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		border-bottom: 1px solid var(--color-line);
		padding: 0.8rem max(1rem, calc((100vw - 72rem) / 2));
		background: color-mix(in srgb, var(--color-bg) 92%, transparent);
		backdrop-filter: blur(16px);
	}

	.skip-link {
		position: absolute;
		top: 0.5rem;
		left: 1rem;
		z-index: 30;
		transform: translateY(-150%);
		border: 1px solid var(--color-line);
		padding: 0.6rem 0.8rem;
		background: var(--color-bg);
		color: var(--color-text);
	}

	.skip-link:focus {
		transform: translateY(0);
	}

	.brand {
		display: inline-flex;
		align-items: center;
		gap: 0.65rem;
		color: var(--color-text);
		text-decoration: none;
	}

	.brand span {
		color: var(--color-accent);
		font-family: var(--font-display);
		font-size: 1.35rem;
		font-style: italic;
	}

	.brand strong {
		font-size: 0.88rem;
		font-weight: 600;
		letter-spacing: -0.02em;
	}

	.header-actions,
	nav {
		display: flex;
		align-items: center;
		gap: clamp(0.8rem, 2.5vw, 1.8rem);
	}

	nav a,
	.theme-toggle {
		color: var(--color-muted);
		font-size: 0.78rem;
		text-decoration: none;
		transition: color 160ms ease;
	}

	nav a:hover,
	.theme-toggle:hover {
		color: var(--color-accent);
	}

	.theme-toggle {
		display: inline-flex;
		min-height: 2.2rem;
		align-items: center;
		gap: 0.45rem;
		border: 1px solid var(--color-line);
		border-radius: 999px;
		padding: 0 0.8rem;
		background: transparent;
		cursor: pointer;
	}

	.theme-toggle span:first-child {
		font-size: 1rem;
	}

	@media (max-width: 460px) {
		header {
			padding-inline: 1rem;
		}

		.brand {
			gap: 0.4rem;
		}

		.brand strong {
			font-size: 0.8rem;
		}

		.header-actions {
			gap: 0.75rem;
		}

		nav {
			gap: 0.75rem;
		}

		nav a,
		.theme-toggle {
			font-size: 0.72rem;
		}

		.theme-toggle {
			padding-inline: 0.6rem;
		}
	}
</style>