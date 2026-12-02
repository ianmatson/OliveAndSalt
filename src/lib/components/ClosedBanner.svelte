<div class="closed-banner" role="status">
	<p>
		<span class="emoji" aria-hidden="true">🚚</span>
		<strong>We're moving!</strong>
		Olive &amp; Salt is no longer accepting new clients. Thank you so much for all the love and support.
		<span class="emoji" aria-hidden="true">🫒</span>
	</p>
</div>

<style>
	.closed-banner {
		position: relative;
		background: var(--terracotta);
		color: var(--bone);
		padding: 0.75rem 1rem calc(0.75rem + 6px);
		text-align: center;
		font-size: 0.95rem;
		line-height: 1.4;
	}

	/* Little caution-tape trim along the bottom edge */
	.closed-banner::after {
		content: '';
		position: absolute;
		left: 0;
		right: 0;
		bottom: 0;
		height: 6px;
		background: repeating-linear-gradient(-45deg, #f2c230 0 10px, #2b2b2b 10px 20px);
	}

	p {
		margin: 0 auto;
		max-width: 60rem;
	}

	strong {
		font-family: 'Merriweather', serif;
		margin-right: 0.25rem;
	}

	.emoji {
		margin: 0 0.25rem;
	}
</style>
