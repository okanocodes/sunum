<script lang="ts">
	import { type Snippet } from 'svelte';
	interface Props {
		id?: string | null;
		animate?: boolean;
		restart?: boolean;
		backgroundColor?: string | null;
		// iframe?: string | null;
		children: Snippet;
	}

	let {
		id = null,
		animate = false,
		restart = false,
		backgroundColor,
		// iframe,
		children,
		...restProps
	}: Props = $props();
</script>

<section
	data-auto-animate-id={id}
	data-auto-animate={animate || null}
	data-auto-animate-restart={restart || null}
	data-background-color={backgroundColor}
	// data-background-iframe={iframe}
	// data-background-interactive={iframe ? true : false}
	{...restProps}
>
	{@render children()}
</section>
