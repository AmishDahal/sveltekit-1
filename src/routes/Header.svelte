<script>
	import { onMount } from 'svelte';

	let theme = 'light';
	let menuOpen = false;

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

	function closeMenu() {
		menuOpen = false;
	}
</script>

<header>
	<a class="skip-link" href="#main-content">Skip to content</a>
	<a class="brand" href="/" aria-label="Amish Dahal home" on:click={closeMenu}>
		<span>AD<span class="brand-dot">.</span></span>
		<strong>Amish Dahal</strong>
	</a>

	<div class="header-actions">
		<button class="menu-toggle" type="button" aria-expanded={menuOpen} aria-controls="main-nav" on:click={() => (menuOpen = !menuOpen)}>
			<span>{menuOpen ? 'CLOSE' : 'MENU'}</span>
			<span class="menu-icon" aria-hidden="true">{menuOpen ? '×' : '+'}</span>
		</button>
		<nav id="main-nav" class:open={menuOpen} aria-label="Main navigation">
			<a href="/#about" on:click={closeMenu}>About <span>01</span></a>
			<a href="/#interests" on:click={closeMenu}>Interests <span>02</span></a>
			<a href="/#now" on:click={closeMenu}>Now <span>03</span></a>
			<a href="/#contact" on:click={closeMenu}>Contact <span>04</span></a>
		</nav>
		<button class="theme-toggle" type="button" on:click={toggleTheme} aria-label={theme === 'light' ? 'Switch to dark theme' : 'Switch to light theme'} title={theme === 'light' ? 'Switch to dark theme' : 'Switch to light theme'}>
			<span aria-hidden="true">{theme === 'light' ? '◐' : '☼'}</span>
			<span class="toggle-label">{theme === 'light' ? 'DARK' : 'LIGHT'}</span>
		</button>
	</div>
</header>

<style>
	header { position: sticky; top: 0; z-index: 20; display: flex; min-height: 4.6rem; align-items: center; justify-content: space-between; gap: 1rem; border-bottom: 1px solid var(--color-line); padding: 0.8rem max(1rem, calc((100vw - 72rem) / 2)); background: color-mix(in srgb, var(--color-bg) 92%, transparent); backdrop-filter: blur(16px); }
	.skip-link { position: absolute; top: 0.5rem; left: 1rem; z-index: 30; transform: translateY(-150%); border: 1px solid var(--color-line); padding: 0.6rem 0.8rem; background: var(--color-bg); color: var(--color-text); }
	.skip-link:focus { transform: translateY(0); }
	.brand { display: inline-flex; align-items: center; gap: 0.65rem; color: var(--color-text); text-decoration: none; }
	.brand > span { color: var(--color-accent); font-family: var(--font-display); font-size: 1.4rem; font-style: italic; letter-spacing: -0.08em; }
	.brand-dot { color: var(--color-text); }
	.brand strong { font-size: 0.83rem; font-weight: 600; letter-spacing: -0.02em; }
	.header-actions, nav { display: flex; align-items: center; gap: clamp(0.8rem, 2.2vw, 1.6rem); }
	nav a, .theme-toggle, .menu-toggle { color: var(--color-muted); font-family: var(--font-mono); font-size: 0.58rem; letter-spacing: 0.08em; text-decoration: none; transition: color 160ms ease; }
	nav a { display: flex; align-items: center; gap: 0.4rem; }
	nav a span { color: var(--color-faint); font-size: 0.48rem; }
	nav a:hover, .theme-toggle:hover, .menu-toggle:hover { color: var(--color-accent); }
	.theme-toggle, .menu-toggle { display: inline-flex; min-height: 2.2rem; align-items: center; justify-content: center; gap: 0.45rem; border: 1px solid var(--color-line); padding: 0 0.75rem; background: transparent; cursor: pointer; }
	.theme-toggle span:first-child { font-size: 0.95rem; }
	.menu-toggle { display: none; }
	@media (max-width: 680px) {
		header { padding-inline: 1rem; }
		.header-actions { gap: 0.5rem; }
		.menu-toggle { display: inline-flex; }
		nav { position: absolute; top: calc(100% + 1px); right: 0; left: 0; display: none; flex-direction: column; align-items: stretch; gap: 0; border-bottom: 1px solid var(--color-line); padding: 0.5rem 1.25rem 1rem; background: var(--color-bg); }
		nav.open { display: flex; }
		nav a { justify-content: space-between; min-height: 3.4rem; border-bottom: 1px solid var(--color-line); font-size: 0.7rem; }
		nav a:last-child { border-bottom: 0; }
		.toggle-label { font-size: 0.52rem; }
	}
	@media (prefers-reduced-motion: reduce) { *, *::before, *::after { transition-duration: 0.01ms !important; } }
</style>