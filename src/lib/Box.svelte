<script lang="ts">
	let { color = 'grey', size = 40, ...restProps } = $props();
</script>

<div
	style="background: {color};width:{size}px; height: {size}px"
	class="rounded-md!"
	{...restProps}
></div>
