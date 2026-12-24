<svelte:head>
	<title>Amish Dahal — Personal website</title>
	<meta
		name="description"
		content="The personal website of Amish Dahal, a Civil Engineering student at IOE Purwanchal Campus, Nepal."
	/>
	<meta name="theme-color" content="#f7f6f2" />
</svelte:head>

<div class="page-shell">
	<section class="hero" aria-labelledby="page-title">
		<p class="eyebrow"><span class="eyebrow-line"></span> Personal website · Nepal</p>
		<h1 id="page-title">Amish<br /><span>Dahal.</span></h1>
		<div class="hero-bottom">
			<p class="intro">
				Civil Engineering student at IOE Purwanchal Campus.
				Interested in learning how things work, asking better questions,
				and making useful things along the way.
			</p>
			<a class="text-link" href="mailto:081bce012@ioepc.edu.np">
				Get in touch <span aria-hidden="true">↗</span>
			</a>
		</div>
		<div class="hero-index" aria-hidden="true">
			<span>01</span>
			<span>—</span>
			<span>INTRODUCTION</span>
		</div>
	</section>

	<section class="about section" id="about" aria-labelledby="about-title">
		<div class="section-meta">
			<span>01 / ABOUT</span>
			<span class="meta-rule"></span>
		</div>
		<div class="section-content">
			<h2 id="about-title">A little about me.</h2>
			<div class="about-copy">
				<p>
					I’m Amish, an undergraduate Civil Engineering student at the
					Institute of Engineering, Purwanchal Campus in Dharan, Nepal.
				</p>
				<p>
					This website is my small corner of the internet. A simple place
					to introduce myself, share what I’m learning, and leave room
					for whatever I make next.
				</p>
			</div>
		</div>
	</section>

	<section class="now section" aria-labelledby="now-title">
		<div class="section-meta">
			<span>02 / CURRENTLY</span>
			<span class="meta-rule"></span>
		</div>
		<div class="section-content now-content">
			<h2 id="now-title">In progress.</h2>
			<p>
				Studying Civil Engineering, building my understanding one subject
				at a time, and exploring ideas beyond the classroom.
			</p>
			<div class="now-note">
				<span class="note-dot" aria-hidden="true"></span>
				<span>Open to learning, collaboration, and good conversations.</span>
			</div>
		</div>
	</section>

	<section class="contact section" id="contact" aria-labelledby="contact-title">
		<div class="section-meta">
			<span>03 / CONTACT</span>
			<span class="meta-rule"></span>
		</div>
		<div class="section-content">
			<h2 id="contact-title">Say hello.</h2>
			<p class="contact-intro">For a conversation, an opportunity, or just to connect.</p>
			<a class="email-link" href="mailto:081bce012@ioepc.edu.np">
				081bce012@ioepc.edu.np <span aria-hidden="true">↗</span>
			</a>
			<div class="social-links" aria-label="Social media">
				<a href="https://www.instagram.com/amish_dahal/" target="_blank" rel="noreferrer">
					Instagram <span aria-hidden="true">↗</span>
				</a>
				<a href="https://www.facebook.com/amishdahal69" target="_blank" rel="noreferrer">
					Facebook <span aria-hidden="true">↗</span>
				</a>
			</div>
		</div>
	</section>

	<div class="page-end">
		<span>AMISH DAHAL</span>
		<span>MADE WITH INTENTION.</span>
		<a href="#page-title">BACK TO TOP ↑</a>
	</div>
</div>

<style>
	:global(html) {
		scroll-behavior: smooth;
		scroll-padding-top: 6rem;
	}

	.page-shell {
		width: 100%;
	}

	.hero {
		position: relative;
		display: flex;
		min-height: min(760px, calc(100svh - 5rem));
		flex-direction: column;
		justify-content: center;
		padding: clamp(5rem, 13vw, 10rem) 0 clamp(4rem, 8vw, 6rem);
	}

	.eyebrow,
	.section-meta,
	.hero-index,
	.page-end,
	.now-note {
		font-family: var(--font-mono);
		font-size: 0.68rem;
		letter-spacing: 0.12em;
		text-transform: uppercase;
	}

	.eyebrow {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		margin: 0 0 clamp(2.2rem, 6vw, 4rem);
		color: var(--color-muted);
	}

	.eyebrow-line {
		width: 2.25rem;
		height: 1px;
		background: var(--color-accent);
	}

	h1,
	h2,
	p {
		margin-top: 0;
	}

	h1 {
		margin: 0;
		color: var(--color-text);
		font-family: var(--font-display);
		font-size: clamp(5.5rem, 17vw, 13.5rem);
		font-weight: 500;
		letter-spacing: -0.085em;
		line-height: 0.76;
	}

	h1 span {
		color: var(--color-accent);
		font-style: italic;
		font-weight: 400;
	}

	.hero-bottom {
		display: flex;
		align-items: end;
		justify-content: space-between;
		gap: 2rem;
		margin-top: clamp(3rem, 8vw, 6rem);
	}

	.intro {
		max-width: 29rem;
		margin: 0;
		color: var(--color-muted);
		font-size: clamp(1rem, 1.6vw, 1.18rem);
		line-height: 1.8;
	}

	.text-link,
	.email-link {
		color: var(--color-text);
		text-decoration: none;
	}

	.text-link {
		flex: 0 0 auto;
		border-bottom: 1px solid var(--color-accent);
		padding-bottom: 0.45rem;
		font-size: 0.9rem;
	}

	.text-link span,
	.email-link span,
	.social-links span {
		color: var(--color-accent);
	}

	.hero-index {
		display: flex;
		gap: 0.8rem;
		align-items: center;
		margin-top: clamp(3rem, 8vw, 6rem);
		color: var(--color-faint);
	}

	.section {
		display: grid;
		grid-template-columns: minmax(7rem, 0.34fr) minmax(0, 1fr);
		gap: clamp(1.5rem, 5vw, 5rem);
		border-top: 1px solid var(--color-line);
		padding: clamp(3.5rem, 8vw, 6.5rem) 0;
	}

	.section-meta {
		display: flex;
		align-items: flex-start;
		gap: 1rem;
		padding-top: 0.55rem;
		color: var(--color-muted);
		white-space: nowrap;
	}

	.meta-rule {
		width: 2rem;
		height: 1px;
		margin-top: 0.42rem;
		background: var(--color-line-strong);
	}

	.section-content h2 {
		margin-bottom: 1.8rem;
		color: var(--color-text);
		font-family: var(--font-display);
		font-size: clamp(2.8rem, 6vw, 5.3rem);
		font-weight: 400;
		letter-spacing: -0.065em;
		line-height: 0.98;
	}

	.about-copy {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 2rem;
		max-width: 48rem;
	}

	.about-copy p,
	.now-content > p,
	.contact-intro {
		margin: 0;
		color: var(--color-muted);
		font-size: 1rem;
		line-height: 1.9;
	}

	.now-content > p {
		max-width: 37rem;
	}

	.now-note {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		margin-top: 2.5rem;
		color: var(--color-muted);
		letter-spacing: 0.06em;
		text-transform: none;
	}

	.note-dot {
		width: 0.45rem;
		height: 0.45rem;
		border-radius: 50%;
		background: var(--color-accent);
		box-shadow: 0 0 0 4px var(--color-accent-soft);
	}

	.contact-intro {
		margin-bottom: 1.6rem;
	}

	.email-link {
		display: inline-flex;
		align-items: center;
		gap: 0.7rem;
		border-bottom: 1px solid var(--color-line-strong);
		padding-bottom: 0.6rem;
		font-family: var(--font-display);
		font-size: clamp(1.2rem, 3vw, 2rem);
		letter-spacing: -0.035em;
		overflow-wrap: anywhere;
	}

	.social-links {
		display: flex;
		flex-wrap: wrap;
		gap: 1.6rem;
		margin-top: 2.5rem;
	}

	.social-links a,
	.page-end a {
		color: var(--color-muted);
		font-size: 0.82rem;
		text-decoration: none;
		transition: color 160ms ease;
	}

	.social-links a:hover,
	.page-end a:hover,
	.text-link:hover,
	.email-link:hover {
		color: var(--color-accent);
	}

	.page-end {
		display: flex;
		justify-content: space-between;
		gap: 1rem;
		border-top: 1px solid var(--color-line);
		padding: 1.5rem 0 2rem;
		color: var(--color-faint);
		font-size: 0.6rem;
	}

	.page-end a {
		font: inherit;
	}

	@media (max-width: 640px) {
		.hero {
			min-height: 690px;
			min-height: min(690px, calc(100svh - 4.5rem));
		}

		h1 {
			font-size: clamp(5rem, 21vw, 8rem);
		}

		.hero-bottom {
			align-items: flex-start;
			flex-direction: column;
			gap: 1.5rem;
		}

		.section {
			grid-template-columns: 1fr;
			gap: 2rem;
		}

		.section-meta {
			padding-top: 0;
		}

		.about-copy {
			grid-template-columns: 1fr;
			gap: 1rem;
		}

		.page-end {
			flex-wrap: wrap;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		:global(html) {
			scroll-behavior: auto;
		}
	}
</style>