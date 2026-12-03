<script lang="ts">
	import { onMount } from 'svelte';
	import { gsap, prefersReducedMotion, setupGsap } from '#lib/motion';
	import { splitReveal } from '#lib/split-reveal';
	import { room } from '#lib/room/room.svelte';
	import Countdown from './Countdown.svelte';
	import TonightStrip from './TonightStrip.svelte';
	import HeroBackground from './HeroBackground.svelte';

	let section: HTMLElement;

	onMount(() => {
		if (prefersReducedMotion()) return;

		setupGsap();

		const ctx = gsap.context(() => {
			gsap.from('[data-hero]', {
				opacity: 0,
				y: 12,
				duration: 0.45,
				stagger: 0.05,
				ease: 'power3.out'
			});
		}, section);

		return () => ctx.revert();
	});
</script>

<section
	id="top"
	class="relative flex min-h-[calc(100vh-64px)] min-h-[calc(100dvh-64px)] flex-col justify-between overflow-hidden"
	bind:this={section}
>
	<HeroBackground />

	<div
		class="relative z-10 mx-auto my-auto grid w-full max-w-[1400px] items-center gap-10 px-5 py-8 md:grid-cols-2 md:gap-10 md:py-12 lg:gap-16 lg:pb-16"
	>
		<div>
			<div class="flex items-center gap-2.5" data-hero>
				<span class="inline-flex items-center gap-1.5 rounded-full border border-lamp/35 bg-lamp/10 px-2.5 py-0.5 font-mono text-xs text-lamp">
					<span class="h-1.5 w-1.5 rounded-full bg-lamp"></span>
					Open night
				</span>
				<p class="eyebrow">Something's on tonight</p>
			</div>
			<h1
				class="mt-5 text-4xl sm:text-5xl font-medium leading-[1.04] tracking-tight md:text-6xl"
				data-split
				use:splitReveal={{ scroll: false, delay: 0.12, stagger: 0.06, yPercent: 120 }}
			>
				Show up.<br />Lock in till <span class="text-amber">sunrise</span>
			</h1>
			<p class="mt-5 max-w-[46ch] text-lg leading-relaxed text-taupe" data-hero>
				A shared focus room with synchronized music, chat, and a countdown.
			</p>
			<div class="mt-8 flex flex-wrap gap-3" data-hero>
				<a href={room.room ? `/room?room=${room.room}` : '/room'} class="btn btn-primary">Join a room</a>
				<a href="/archive" class="btn btn-ghost hover:border-lamp/40 hover:text-lamp transition-colors">Browse past nights</a>
			</div>
			<div class="mt-6" data-hero>
				<TonightStrip />
			</div>
		</div>

		<div class="relative w-full">
			<Countdown size="big" />
		</div>
	</div>
</section>
