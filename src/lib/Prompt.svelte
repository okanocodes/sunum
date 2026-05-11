<script lang="ts">
	interface Props {
		prompt?: string | null;
		textColor?: string;
		fontSize?: string;
	}
	let { prompt = 'Ask me anything...', fontSize, textColor }: Props = $props();
</script>

<div
	data-id="chatbox"
	class="border-input bg-background h-auto w-full max-w-(--breakpoint-md) cursor-text rounded-3xl border p-2 shadow-xs"
>
	<div
		bind:innerHTML={prompt}
		class="ring-ring/10! px-3! py-2! text-neutral-500!"
		contenteditable="true"
		style="font-size: {fontSize ? fontSize : '12'}px !important; color: {textColor
			? textColor
			: 'gray'} !important"
	></div>
	<div class="flex items-center justify-end gap-2 pt-2">
		<button
			title="Send"
			data-slot="tooltip-trigger"
			class="[&amp;_svg]:pointer-events-none [&amp;_svg:not([class*='size-'])]:size-4 [&amp;_svg]:shrink-0 ring-ring/10 dark:ring-ring/20 dark:outline-ring/40 outline-ring/50 bg-primary text-primary-foreground hover:bg-primary/90 inline-flex size-9 h-8 w-8 items-center justify-center gap-2 rounded-full text-sm font-medium whitespace-nowrap shadow-sm transition-[color,box-shadow] focus-visible:ring-4 focus-visible:outline-1 disabled:pointer-events-none disabled:opacity-50 aria-invalid:focus-visible:ring-0"
			data-state="closed"
			><svg
				xmlns="http://www.w3.org/2000/svg"
				width="24"
				height="24"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				class="lucide lucide-arrow-up size-5"
				><path d="m5 12 7-7 7 7"></path><path d="M12 19V5"></path></svg
			></button
		>
	</div>
</div>
