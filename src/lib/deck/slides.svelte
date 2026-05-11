<script lang="ts">
	import { onMount } from 'svelte';
	import Reveal from 'reveal.js';
	// import 'reveal.js/reveal.css';
	// import 'reveal.js/theme/black.css';
	import Presentation from './presentation.svelte';

	onMount(() => {
		const deck = new Reveal();

		deck.initialize({
			autoAnimateEasing: 'ease',
			autoAnimateDuration: 1,
			hash: false,
			controls: true,
			progress: true,
			margin: 0.04
		});
	});
</script>

<div class="reveal">
	<div class="slides">
		<Presentation />
	</div>
</div>
