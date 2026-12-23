<!--Logic Section-->
<script>
  import { tick } from 'svelte';

let { project, number, final = false } = $props();

	const numerals = ["I", "II", "III", "IV", "V", "VI", "VII", "VIII", "IX", "X"];
	let numeral = $derived(numerals[number - 1]);
  let flipped = $state(false);
  let href = $derived(project.site ?? project.github);

  let tiltX = $state(0);
  let tiltY = $state(0);

  let frontButton = $state();
  let backButton = $state();

	

  async function flipCard() {
    flipped = !flipped;
    await tick();
    if (flipped) {
      backButton.focus();
    } else {
      frontButton.focus();
    }
  }

  function handlePointerMove(event) {
    if (event.pointerType !== 'mouse') return;
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;

    const rect = event.currentTarget.getBoundingClientRect();
    const x = (event.clientX - rect.left) / rect.width - 0.5;
    const y = (event.clientY - rect.top) / rect.height - 0.5;

    tiltY = x * 24;
    tiltX = -y * 24;
  }

  function handlePointerLeave() {
    tiltX = 0;
    tiltY = 0;
  }
</script>

<!--Card Section-->
<li
  class="card"
  class:flipped
  onpointermove={handlePointerMove}
  onpointerleave={handlePointerLeave}
>
  <div
    class="card-tilt"
    style:--tilt-x="{tiltX}deg"
    style:--tilt-y="{tiltY}deg"
  >
    <div class="card-inner">
      {#if final}
        <div class="card-face card-front card-final">
          <p class="numeral" aria-hidden="true">∞</p>
          <h2>{project.title}</h2>
        </div>
      {:else}
      <!-- Front Face -->
			<div class="card-face card-front" inert={flipped}>
				<button
					class="flip-button"
					bind:this={frontButton}
					aria-label={`Show details for ${project.title}`}
					onclick={flipCard}
				></button>
				<span class="flip-hint" aria-hidden="true">↻</span>
				<h2>{project.title}</h2>
				<p class="status">{project.status}</p>
				<p class="numeral" aria-hidden="true">{numeral}</p>
			</div>

      <!-- Back Face -->
      <div class="card-face card-back" inert={!flipped}>
        <button
          class="flip-button"
          bind:this={backButton}
          aria-label={`Show front of ${project.title} card`}
          onclick={flipCard}
        ></button>
        <span class="flip-hint" aria-hidden="true">↻</span>
        <p>{project.summary}</p>
        <p>{project.purpose}</p>
        <ul class="stack">
          {#each project.stack as tech}
            <li>{tech}</li>
          {/each}
        </ul>
        {#if href}
          <a href={href} target="_blank" rel="noopener noreferrer">View project ↗</a>
        {/if}
      </div>
      {/if}
    </div>
  </div>
</li>

<!--Style Section-->
<style>
	.numeral {
  	margin-top: 1.5rem;
  	font-size: 3rem;
  	font-weight: 700;
  	color: var(--color-accent);
	}
  .card {
    list-style: none;
    flex: 0 0 auto;
    width: 18rem;
    aspect-ratio: 7 / 12;
    perspective: 1000px;
    scroll-snap-align: center;
  }

  .card-tilt {
    height: 100%;
    transform-style: preserve-3d;
    transform: rotateX(var(--tilt-x, 0deg)) rotateY(var(--tilt-y, 0deg));
    transition: transform 0.15s ease-out;
  }

  .card-inner {
    position: relative;
    height: 100%;
    transform-style: preserve-3d;
    transition: transform 0.6s ease;
  }

  .card.flipped .card-inner {
    transform: rotateY(180deg);
  }

  .card-face {
    position: absolute;
    inset: 0;
    backface-visibility: hidden;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    padding: 1.5rem;
    background: radial-gradient(circle, var(--color-parchment) 55%, #d3b988);
    border: 1px solid var(--color-line);
    border-radius: 0.75rem;
    --color-text: var(--color-ink);
    --color-accent: var(--color-burgundy);
    --color-line: #b08d57;
    color: var(--color-text);
  }

  .card-face::before {
    content: '';
    position: absolute;
    inset: 0.5rem;
    border: 2px solid #d9a84e;
    border-radius: 0.4rem;
    pointer-events: none;
  }

	.card-front {
		align-items: center;
		justify-content: center;
		text-align: center;
	}

  .card-back {
    transform: rotateY(180deg);
  }

  .card-face h2,
  .card-face p {
    margin: 0;
  }

	.card-back p + p,
	.card-back p + .stack {
  	border-top: 1px solid var(--color-line);
  	padding-top: 0.75rem;
	}

  .card-final {
    --color-text: var(--color-parchment);
    --color-accent: var(--color-parchment);
    background: var(--color-burgundy)
  }

  .status {
    color: var(--color-accent);
  }

  .stack {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin: 0;
    padding: 0;
    list-style: none;
  }

	.stack li {
  	padding: 0.15rem 0.5rem;
  	border: 1px solid var(--color-line);
  	border-radius: 0.25rem;
  	font-size: 0.875rem;
	}
	
  .flip-button {
    position: absolute;
    inset: 0;
    background: none;
    border: none;
    border-radius: inherit;
    cursor: pointer;
  }

  .flip-button:focus-visible {
    outline: 2px solid var(--color-accent);
    outline-offset: 4px;
  }

  .card-back a {
    position: relative;
    z-index: 1;
    margin-top: auto;
    color: var(--color-accent);
  }

  .flip-hint {
    position: absolute;
    top: 0.75rem;
    right: 0.75rem;
    color: var(--color-accent);
  }

  @media (prefers-reduced-motion: reduce) {
    .card-tilt,
    .card-inner {
      transition: none;
    }
  }
</style>