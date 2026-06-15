<script>
	import { onMount } from 'svelte';
	import flower from './flower.png';

	let { cx = 150, cy = 150, scale = 8, color = '#60a5fa' } = $props();

	const icons = Array(75).fill(flower);

	let offset = $state(0);

	onMount(() => {
		let frame;

		function animate() {
			offset += 0.003;
			frame = requestAnimationFrame(animate);
		}

		animate();

		return () => cancelAnimationFrame(frame);
	});

	function heartPoint(t) {
		return {
			x: 16 * Math.pow(Math.sin(t), 3),
			y:
				13 * Math.cos(t) -
				5 * Math.cos(2 * t) -
				2 * Math.cos(3 * t) -
				Math.cos(4 * t)
		};
	}
</script>

<div class="heart">
	{#each icons as icon, i}
		{@const t = (i / icons.length) * Math.PI * 2 + offset}
		{@const p = heartPoint(t)}

		<div
			class="icon"
			style="
				left:{cx + p.x * scale}px;
				top:{cy - p.y * scale}px;
				--color:{color};
			"
		/>
	{/each}
</div>

<style>
	.heart {
		position: relative;
		width: 500px;
		height: 500px;
	}

	.icon {
		position: absolute;
		width: 14px;
		height: 14px;

		background-color: var(--color);

		-webkit-mask: url('./flower.png') center/contain no-repeat;
		mask: url('./flower.png') center/contain no-repeat;
	}
</style>
