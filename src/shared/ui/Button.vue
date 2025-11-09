<script setup lang="ts">
</script>

<template>
	<button :class="$style['button']">
		<slot />
	</button>
</template>

<style lang="scss" module>
.button {
	display: flex;
	align-items: center;
	justify-content: center;

	padding: 0;
	margin: 0;
	border-radius: 0;
	background-color: transparent;
	color: inherit;
}
</style>
