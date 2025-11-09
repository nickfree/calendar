<script setup lang="ts">
import { ref } from 'vue';
import { Calendar } from './features/Calendar/';

const date = ref('');

const onChangeDate = (value: string) => {
	date.value = value;
}
</script>

<template>
	<div :class="$style['app']">
		Календарь с текущей датой
		<Calendar @change-date="onChangeDate" />

		Календарь с предустановленной датой
		<Calendar value="2020-10-14" @change-date="onChangeDate" />

		Выбранная дата
		<div>{{ date }}</div>
	</div>
</template>

<style lang="scss" module>
.app {
	display: flex;
	flex-direction: column;
	gap: 20px;
}
</style>
