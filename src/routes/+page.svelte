<script>
	import { onMount } from 'svelte';

	let selectedInterest = 0;
	let scrollProgress = 0;
	let copied = false;

	const interests = [
		{
			number: '01',
			name: 'Engineering',
			kicker: 'THE BUILT WORLD',
			description: 'I study how the world is put together — from structures and materials to roads, water, and the systems that make places work.',
			note: 'Civil Engineering · IOE Purwanchal Campus'
		},
		{
			number: '02',
			name: 'Digital things',
			kicker: 'MAKING & EXPLORING',
			description: 'I enjoy exploring the digital side of things: building small web experiences, understanding how tools work, and learning by experimenting.',
			note: 'Web · Design · Technology'
		},
		{
			number: '03',
			name: 'Stories',
			kicker: 'FILM & STORYTELLING',
			description: 'Films, memorable characters, clever storytelling, and the little details that make a story stay with you.',
			note: 'Cinema · Stories · Visual culture'
		}
	];

	$: activeInterest = interests[selectedInterest];

	onMount(() => {
		const updateProgress = () => {
			const scrollable = document.documentElement.scrollHeight - window.innerHeight;
			scrollProgress = scrollable > 0 ? (window.scrollY / scrollable) * 100 : 0;
		};
		updateProgress();
		window.addEventListener('scroll', updateProgress, { passive: true });
		window.addEventListener('resize', updateProgress);
		return () => {
			window.removeEventListener('scroll', updateProgress);
			window.removeEventListener('resize', updateProgress);
		};
	});

	async function copyEmail() {
		try {
			await navigator.clipboard.writeText('081bce012@ioepc.edu.np');
			copied = true;
			setTimeout(() => (copied = false), 1800);
		} catch {
			copied = false;
		}
	}
</script>

<svelte:head>
	<title>Amish Dahal — Personal website</title>
	<meta name="description" content="The personal website of Amish Dahal, a Civil Engineering student at IOE Purwanchal Campus, Nepal." />
	<meta name="theme-color" content="#f7f6f2" />
</svelte:head>

<div class="reading-progress" style="transform: scaleX({scrollProgress / 100})" aria-hidden="true"></div>

<div class="page-shell">
	<section class="hero" aria-labelledby="page-title">
		<div class="hero-topline">
			<p class="eyebrow"><span class="status-dot"></span> Independent mind · Nepal</p>
			<span class="edition">PERSONAL EDITION / 2026</span>
		</div>

		<div class="hero-title-wrap">
			<p class="hero-pretitle">A STUDENT, A WORK IN PROGRESS.</p>
			<h1 id="page-title">Amish<span class="name-period">.</span><br /><em>Dahal</em></h1>
			<div class="hero-side-note">
				<span class="side-line"></span>
				<span>Curious by nature.<br />Learning as I go.</span>
			</div>
		</div>

		<div class="hero-bottom">
			<p class="intro">
				Civil Engineering student at IOE Purwanchal Campus.
				Interested in the built world, digital ideas, and stories worth remembering.
			</p>
			<a class="round-link" href="#about" aria-label="Scroll to about section">
				<span>SCROLL TO EXPLORE</span>
				<span class="round-arrow" aria-hidden="true">↓</span>
			</a>
		</div>
		<div class="hero-foot">
			<span>26° 39′ N — 87° 11′ E</span>
			<span>BASED IN NEPAL</span>
			<span>SCROLL TO DISCOVER ↓</span>
		</div>
	</section>

	<section class="about section" id="about" aria-labelledby="about-title">
		<div class="section-meta"><span>01</span><span>THE PERSON</span></div>
		<div class="section-content about-layout">
			<div>
				<p class="micro-label">A BRIEF INTRODUCTION</p>
				<h2 id="about-title">Not a finished<br /><em>story.</em></h2>
			</div>
			<div class="about-copy">
				<p class="lead-copy">I’m Amish — an undergraduate Civil Engineering student at the Institute of Engineering, Purwanchal Campus in Dharan, Nepal.</p>
				<p>This site is a little space on the internet that belongs to me. No grand claims or carefully manufactured persona. Just an introduction, a few interests, and room to grow.</p>
				<a class="inline-link" href="mailto:081bce012@ioepc.edu.np">A note, an idea, or a hello <span>↗</span></a>
			</div>
		</div>
	</section>

	<section class="interests section" id="interests" aria-labelledby="interests-title">
		<div class="section-meta"><span>02</span><span>THINGS I LIKE</span></div>
		<div class="section-content">
			<div class="interests-heading">
				<div>
					<p class="micro-label">A FEW OPEN TABS IN MY MIND</p>
					<h2 id="interests-title">Things that<br /><em>hold my attention.</em></h2>
				</div>
				<p class="heading-aside">Select a subject.<br />Stay a little.</p>
			</div>

			<div class="interest-explorer">
				<div class="interest-list" role="tablist" aria-label="Interests">
					{#each interests as interest, i}
						<button
							class:active={selectedInterest === i}
							class="interest-option"
							role="tab"
							aria-selected={selectedInterest === i}
							aria-controls="interest-panel"
							id="interest-tab-{i}"
							on:click={() => (selectedInterest = i)}
						>
							<span class="interest-number">{interest.number}</span>
							<span class="interest-name">{interest.name}</span>
							<span class="interest-arrow" aria-hidden="true">↗</span>
						</button>
					{/each}
				</div>

				<div class="interest-detail" id="interest-panel" role="tabpanel" aria-labelledby="interest-tab-{selectedInterest}">
					<div class="detail-topline"><span>{activeInterest.kicker}</span><span>{activeInterest.number} / 03</span></div>
					<div class="detail-symbol" aria-hidden="true">
						{#if selectedInterest === 0}
							<svg viewBox="0 0 180 140" fill="none"><path d="M25 116V24h130v92M25 55h130M25 86h130M58 24v92M90 24v92M122 24v92" stroke="currentColor" stroke-width="1"/><path d="m25 24 65 31 65-31M25 116l65-30 65 30" stroke="currentColor" stroke-width="1.5"/></svg>
						{:else if selectedInterest === 1}
							<svg viewBox="0 0 180 140" fill="none"><rect x="24" y="19" width="132" height="102" rx="2" stroke="currentColor"/><path d="M43 45h94M43 60h60M43 91h94M43 106h48" stroke="currentColor"/><circle cx="126" cy="75" r="15" stroke="currentColor"/><path d="M126 66v18m-9-9h18" stroke="currentColor"/></svg>
						{:else}
							<svg viewBox="0 0 180 140" fill="none"><path d="M35 22h110v96H35z" stroke="currentColor"/><path d="m74 50 39 20-39 20V50Z" stroke="currentColor" stroke-width="1.5"/><path d="M22 12h136M22 128h136" stroke="currentColor" stroke-dasharray="2 5"/></svg>
						{/if}
					</div>
					<p class="detail-description">{activeInterest.description}</p>
					<p class="detail-note"><span class="detail-dot"></span>{activeInterest.note}</p>
				</div>
			</div>
			<p class="explorer-hint"><span>TIP</span> Tap another subject to explore it.</p>
		</div>
	</section>

	<section class="now section" id="now" aria-labelledby="now-title">
		<div class="section-meta"><span>03</span><span>RIGHT NOW</span></div>
		<div class="section-content now-layout">
			<div>
				<p class="micro-label">A SNAPSHOT, NOT A STATUS REPORT</p>
				<h2 id="now-title">Still figuring<br /><em>things out.</em></h2>
			</div>
			<div class="now-card">
				<div class="now-card-head"><span class="live-indicator"></span><span>THE PRESENT</span><span>01—03</span></div>
				<p>Currently studying, learning new things, and trying to make more thoughtful use of my time.</p>
				<div class="now-card-foot"><span>STUDENT LIFE</span><span>ONGOING ↗</span></div>
			</div>
		</div>
	</section>

	<section class="contact section" id="contact" aria-labelledby="contact-title">
		<div class="section-meta"><span>04</span><span>GET IN TOUCH</span></div>
		<div class="section-content contact-content">
			<p class="micro-label">THE NEXT PART IS YOURS</p>
			<h2 id="contact-title">Have something<br /><em>to say?</em></h2>
			<p class="contact-intro">I’m always glad to hear from people. Drop a message and let's start there.</p>
			<div class="contact-actions">
				<a class="email-link" href="mailto:081bce012@ioepc.edu.np">081bce012@ioepc.edu.np <span>↗</span></a>
				<button class="copy-button" on:click={copyEmail} aria-live="polite">{copied ? 'COPIED ✓' : 'COPY EMAIL +'}</button>
			</div>
			<div class="social-links">
				<a href="https://www.instagram.com/amish_dahal/" target="_blank" rel="noreferrer">INSTAGRAM <span>↗</span></a>
				<a href="https://www.facebook.com/amishdahal69" target="_blank" rel="noreferrer">FACEBOOK <span>↗</span></a>
			</div>
		</div>
	</section>

	<footer class="page-end">
		<a class="footer-mark" href="#page-title">AD<span>.</span></a>
		<span>AN OPEN TAB ON THE INTERNET.</span>
		<a class="back-top" href="#page-title">BACK TO TOP ↑</a>
		<span class="copyright">© AMISH DAHAL 2026</span>
	</footer>
</div>

<style>
	:global(html) { scroll-behavior: smooth; scroll-padding-top: 6rem; }
	.page-shell { width: 100%; }
	.reading-progress { position: fixed; z-index: 50; top: 0; left: 0; width: 100%; height: 2px; background: var(--color-accent); transform-origin: left; pointer-events: none; }
	.hero { position: relative; display: flex; min-height: min(820px, calc(100svh - 4.6rem)); flex-direction: column; justify-content: space-between; padding: clamp(2.8rem, 6vw, 5rem) 0 1.5rem; }
	.hero-topline, .hero-foot { display: flex; align-items: center; justify-content: space-between; gap: 1rem; }
	.eyebrow, .edition, .hero-pretitle, .hero-foot, .section-meta, .micro-label, .detail-topline, .detail-note, .explorer-hint, .now-card-head, .now-card-foot, .copy-button, .social-links, .page-end { font-family: var(--font-mono); font-size: 0.62rem; letter-spacing: 0.12em; }
	.eyebrow { display: flex; align-items: center; gap: 0.65rem; margin: 0; color: var(--color-muted); text-transform: uppercase; }
	.status-dot, .live-indicator, .detail-dot { width: 0.42rem; height: 0.42rem; border-radius: 50%; background: var(--color-accent); box-shadow: 0 0 0 4px var(--color-accent-soft); }
	.edition { color: var(--color-faint); }
	.hero-title-wrap { position: relative; margin: auto 0; padding: clamp(4rem, 9vw, 7rem) 0; }
	.hero-pretitle, .micro-label { color: var(--color-muted); }
	.hero-pretitle { margin-bottom: 1.7rem; }
	h1, h2, p { margin-top: 0; }
	h1 { margin: 0; color: var(--color-text); font-family: var(--font-display); font-size: clamp(6rem, 19vw, 15rem); font-weight: 400; letter-spacing: -0.095em; line-height: 0.72; }
	h1 em, h2 em { color: var(--color-accent); font-weight: 400; }
	h1 em { display: inline-block; margin-left: clamp(2.5rem, 15vw, 13rem); }
	.name-period { color: var(--color-accent); }
	.hero-side-note { position: absolute; right: 2%; bottom: 19%; display: flex; align-items: center; gap: 0.8rem; color: var(--color-muted); font-family: var(--font-mono); font-size: 0.62rem; line-height: 1.8; }
	.side-line { width: 2.5rem; height: 1px; background: var(--color-accent); }
	.hero-bottom { display: flex; align-items: end; justify-content: space-between; gap: 2rem; }
	.intro { max-width: 29rem; margin: 0; color: var(--color-muted); font-size: clamp(1rem, 1.6vw, 1.18rem); line-height: 1.85; }
	.round-link { display: inline-flex; align-items: center; gap: 1rem; color: var(--color-muted); font-family: var(--font-mono); font-size: 0.58rem; letter-spacing: 0.1em; text-decoration: none; }
	.round-arrow { display: grid; width: 2.7rem; height: 2.7rem; place-items: center; border: 1px solid var(--color-line-strong); border-radius: 50%; color: var(--color-accent); font-size: 1.1rem; transition: transform 220ms ease, background 220ms ease; }
	.round-link:hover .round-arrow { transform: translateY(4px); background: var(--color-accent-soft); }
	.hero-foot { margin-top: 4rem; border-top: 1px solid var(--color-line); padding-top: 1rem; color: var(--color-faint); font-size: 0.55rem; }
	.section { display: grid; grid-template-columns: minmax(7rem, 0.28fr) minmax(0, 1fr); gap: clamp(1.5rem, 5vw, 5rem); border-top: 1px solid var(--color-line); padding: clamp(4.5rem, 10vw, 8rem) 0; }
	.section-meta { display: flex; align-items: flex-start; gap: 0.8rem; padding-top: 0.55rem; color: var(--color-muted); white-space: nowrap; }
	.section-meta span:first-child { color: var(--color-accent); }
	.section-content { min-width: 0; }
	.micro-label { margin-bottom: 1.5rem; }
	h2 { margin-bottom: 2rem; color: var(--color-text); font-family: var(--font-display); font-size: clamp(3.2rem, 7vw, 6.3rem); font-weight: 400; letter-spacing: -0.075em; line-height: 0.91; }
	.about-layout, .now-layout { display: grid; grid-template-columns: minmax(0, 1.05fr) minmax(15rem, 0.8fr); gap: clamp(2rem, 7vw, 7rem); align-items: end; }
	.about-copy { padding-bottom: 0.35rem; }
	.about-copy p, .now-card > p, .contact-intro { color: var(--color-muted); font-size: 0.98rem; line-height: 1.9; }
	.about-copy .lead-copy { color: var(--color-text); font-family: var(--font-display); font-size: clamp(1.35rem, 2.4vw, 1.8rem); line-height: 1.45; }
	.inline-link { display: inline-block; margin-top: 1rem; border-bottom: 1px solid var(--color-line-strong); padding-bottom: 0.45rem; color: var(--color-text); font-size: 0.82rem; text-decoration: none; transition: color 180ms ease, border-color 180ms ease; }
	.inline-link span, .email-link span, .social-links span { color: var(--color-accent); }
	.inline-link:hover { border-color: var(--color-accent); color: var(--color-accent); }
	.interests-heading { display: flex; justify-content: space-between; align-items: end; gap: 2rem; margin-bottom: 3rem; }
	.interests-heading h2 { margin-bottom: 0; }
	.heading-aside { margin: 0 0 0.4rem; color: var(--color-faint); font-family: var(--font-mono); font-size: 0.62rem; line-height: 1.8; text-align: right; }
	.interest-explorer { display: grid; grid-template-columns: minmax(14rem, 0.82fr) minmax(0, 1.18fr); border-top: 1px solid var(--color-line-strong); border-bottom: 1px solid var(--color-line-strong); }
	.interest-list { display: flex; flex-direction: column; border-right: 1px solid var(--color-line); }
	.interest-option { display: grid; grid-template-columns: 2.5rem 1fr 1rem; align-items: center; gap: 0.7rem; min-height: 5.3rem; border: 0; border-bottom: 1px solid var(--color-line); padding: 0 1.3rem 0 0; background: transparent; color: var(--color-muted); text-align: left; cursor: pointer; transition: color 180ms ease, padding 180ms ease, background 180ms ease; }
	.interest-option:last-child { border-bottom: 0; }
	.interest-option:hover, .interest-option.active { padding-left: 0.7rem; color: var(--color-text); background: var(--color-surface); }
	.interest-number { color: var(--color-faint); font-family: var(--font-mono); font-size: 0.62rem; }
	.interest-name { font-family: var(--font-display); font-size: clamp(1.35rem, 2.5vw, 2rem); letter-spacing: -0.04em; }
	.interest-option.active .interest-number, .interest-option.active .interest-arrow { color: var(--color-accent); }
	.interest-arrow { opacity: 0; transition: opacity 180ms ease, transform 180ms ease; }
	.interest-option.active .interest-arrow, .interest-option:hover .interest-arrow { opacity: 1; transform: translate(2px, -2px); }
	.interest-detail { display: flex; min-height: 22rem; flex-direction: column; justify-content: space-between; padding: 1.5rem clamp(1.5rem, 4vw, 3.5rem); animation: detail-in 280ms ease both; }
	@keyframes detail-in { from { opacity: 0.3; transform: translateY(7px); } to { opacity: 1; transform: translateY(0); } }
	.detail-topline { display: flex; justify-content: space-between; gap: 1rem; color: var(--color-faint); font-size: 0.56rem; }
	.detail-symbol { display: flex; height: 7rem; align-items: center; justify-content: center; color: var(--color-accent); }
	.detail-symbol svg { width: 10rem; max-width: 100%; height: 7rem; }
	.detail-description { max-width: 30rem; margin: 0 0 1.5rem; color: var(--color-text); font-family: var(--font-display); font-size: clamp(1.2rem, 2.1vw, 1.65rem); line-height: 1.45; }
	.detail-note { display: flex; align-items: center; gap: 0.7rem; margin: 0; color: var(--color-muted); font-size: 0.55rem; letter-spacing: 0.06em; text-transform: uppercase; }
	.detail-dot { width: 0.35rem; height: 0.35rem; box-shadow: none; }
	.explorer-hint { margin: 1rem 0 0; color: var(--color-faint); font-size: 0.55rem; letter-spacing: 0.06em; }
	.explorer-hint span { margin-right: 0.6rem; color: var(--color-accent); }
	.now-card { border: 1px solid var(--color-line); padding: 1.5rem; background: var(--color-surface); }
	.now-card-head, .now-card-foot { display: flex; align-items: center; gap: 0.65rem; color: var(--color-muted); font-size: 0.55rem; }
	.now-card-head span:last-child { margin-left: auto; color: var(--color-faint); }
	.live-indicator { width: 0.36rem; height: 0.36rem; }
	.now-card > p { min-height: 7rem; margin: 2.7rem 0; color: var(--color-text); font-family: var(--font-display); font-size: clamp(1.35rem, 2.5vw, 1.8rem); line-height: 1.45; }
	.now-card-foot { justify-content: space-between; border-top: 1px solid var(--color-line); padding-top: 1rem; }
	.contact-content h2 { font-size: clamp(4rem, 10vw, 9rem); }
	.contact-intro { max-width: 28rem; margin-bottom: 2rem; }
	.contact-actions { display: flex; flex-wrap: wrap; align-items: center; gap: 1.2rem; }
	.email-link { display: inline-flex; align-items: center; gap: 0.7rem; border-bottom: 1px solid var(--color-line-strong); padding-bottom: 0.55rem; color: var(--color-text); font-family: var(--font-display); font-size: clamp(1.1rem, 2.5vw, 1.8rem); letter-spacing: -0.035em; text-decoration: none; overflow-wrap: anywhere; }
	.copy-button { border: 1px solid var(--color-line); padding: 0.7rem 0.85rem; background: transparent; color: var(--color-muted); font-size: 0.55rem; cursor: pointer; transition: border-color 180ms ease, color 180ms ease; }
	.copy-button:hover { border-color: var(--color-accent); color: var(--color-accent); }
	.social-links { display: flex; gap: 1.8rem; margin-top: 3.5rem; }
	.social-links a { color: var(--color-muted); font-size: 0.58rem; text-decoration: none; transition: color 180ms ease; }
	.social-links a:hover { color: var(--color-accent); }
	.page-end { display: grid; grid-template-columns: 1fr 2fr 1fr auto; align-items: center; gap: 1rem; border-top: 1px solid var(--color-line); padding: 1.5rem 0 2rem; color: var(--color-faint); font-size: 0.53rem; }
	.footer-mark { color: var(--color-text); font-family: var(--font-display); font-size: 1.5rem; font-style: italic; letter-spacing: -0.08em; text-decoration: none; }
	.footer-mark span { color: var(--color-accent); }
	.page-end > span:nth-child(2) { text-align: center; }
	.back-top { color: var(--color-muted); text-align: right; text-decoration: none; }
	.copyright { text-align: right; }
	@media (max-width: 760px) {
		.hero { min-height: 740px; min-height: min(740px, calc(100svh - 4.6rem)); }
		h1 { font-size: clamp(5.5rem, 20vw, 10rem); }
		.hero-side-note { right: 0; bottom: 10%; }
		.section { grid-template-columns: 1fr; gap: 2.5rem; }
		.section-meta { gap: 0.7rem; }
		.about-layout, .now-layout { grid-template-columns: 1fr; gap: 2rem; }
		.about-layout h2, .now-layout h2 { margin-bottom: 0; }
		.interest-explorer { grid-template-columns: 1fr; }
		.interest-list { border-right: 0; border-bottom: 1px solid var(--color-line); }
		.interest-option { min-height: 4.3rem; }
		.interest-detail { min-height: 20rem; }
		.page-end { grid-template-columns: 1fr 1fr; }
		.page-end > span:nth-child(2) { text-align: right; }
		.copyright { text-align: right; }
	}
	@media (max-width: 480px) {
		.hero { min-height: 690px; }
		.hero-topline { align-items: flex-start; flex-direction: column; }
		.edition { font-size: 0.52rem; }
		h1 { font-size: clamp(5rem, 22vw, 7.5rem); }
		h1 em { margin-left: 1.8rem; }
		.hero-side-note { position: static; margin: 2rem 0 0 1.8rem; }
		.hero-bottom { align-items: flex-start; flex-direction: column; gap: 1.5rem; }
		.hero-foot span:last-child { display: none; }
		.interests-heading { align-items: flex-start; flex-direction: column; }
		.heading-aside { text-align: left; }
		.detail-symbol { height: 5rem; }
		.detail-symbol svg { height: 5rem; }
		.detail-description { font-size: 1.25rem; }
		.contact-content h2 { font-size: clamp(3.7rem, 17vw, 5.5rem); }
		.email-link { font-size: 1.12rem; }
		.page-end { font-size: 0.48rem; }
	}
	@media (prefers-reduced-motion: reduce) {
		:global(html) { scroll-behavior: auto; }
		*, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
	}
</style>