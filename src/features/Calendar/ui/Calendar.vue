<script setup lang="ts">
import { ref, computed } from "vue";
import { Button, getDaysInMonth, locales } from "../../../shared";

interface Props {
	value?: string;
}

const props = defineProps<Props>();
const emit = defineEmits(['change-date']);

const makeDate = (value?: string) => {
	try {
		if (value) {
			const [year, month, day] = value.split('-');

			return new Date(Number(year), Number(month), Number(day));
		}
	} catch (error) {
		console.warn(error);
	}

	return new Date();
}

const dateObj = makeDate(props.value);

const currentDate = ref(dateObj.getDate());
const currentMonth = ref(dateObj.getMonth());
const currentYear = ref(dateObj.getFullYear());
const title = ref('');
const currentLocale = ref(locales.ru);

const locale = computed(() => currentLocale.value?.value || locales.ru.value);
const monthDaysCount = computed(() => getDaysInMonth(currentYear.value, currentMonth.value));
const days = computed(() => {
	const value = [];
	const firstDayOfMonthDate = new Date(currentYear.value, currentMonth.value, 1).getDay();

	for (let i = 0; i < firstDayOfMonthDate; i++) {
		value.push(0);
	}

	for (let i = 0; i < monthDaysCount.value; i++) {
		value.push(i + 1);
	}

	return value;
});

const formattedDate = computed(() => `${currentYear.value}-${String(currentMonth.value).padStart(2, '0')}-${String(currentDate.value).padStart(2, '0')}`);

const daysOfWeek = computed(() => {
	const days: string[] = [];
	const date = new Date();
	let progress = false;

	for (let i = 1; i < 14; i++) {
		date.setDate(i);
		const day = date.getDay();

		if (!day) {
			progress = true;
		}

		if (progress) {
			days.push(date.toLocaleDateString(locale.value, {
				weekday: 'short',
			}));

			if (day === 6) {
				break;
			}
		}
	}

	return days;
});

const setTitle = () => {
	title.value = dateObj.toLocaleDateString(locale.value, {
		month: "short",
		year: "numeric"
	});
};

const setDate = (value: number) => {
	currentDate.value = value;
	dateObj.setDate(value);

	// странно было бы возвращать только число, поэтому возвращаем всю дату в установленном api формате
	emit('change-date', formattedDate.value);
};

const setMonth = (value: number) => {
	if (value < 0) {
		currentYear.value--;
		dateObj.setFullYear(currentYear.value);

		value = 11
	}

	if (value > 11) {
		currentYear.value++;
		dateObj.setFullYear(currentYear.value);

		value = 0;
	}

	currentMonth.value = value;
	dateObj.setMonth(value);

	setTitle();
}

const setLocale = (event: Event) => {
	const localeKey = (event.target as any)?.value as keyof typeof locales;

	currentLocale.value = locales[localeKey];

	setTitle();
}

setTitle();
</script>

<template>
	<div :class="$style['calendar']">
		<div>
			<select @change="setLocale">
				<option v-for="(item, index) in locales" :value="index">{{ item.label }}</option>
			</select>
		</div>

		<div :class="$style['calendar__header']">
			<Button :class="$style['calendar__month-change-button']" @click="setMonth(currentMonth - 1)">
				&lsaquo;
			</Button>

			<div :class="$style['calendar__title']">
				{{ title }}
			</div>

			<Button :class="$style['calendar__month-change-button']" @click="setMonth(currentMonth + 1)">
				&rsaquo;
			</Button>
		</div>

		<div :class="$style['calendar__days-names']">
			<div :class="$style['calendar__day-name']" v-for="dayName in daysOfWeek">{{ dayName }}</div>
		</div>

		<div :class="$style['calendar__days']">
			<Button v-for="day in days"
				:class="[!day && $style['calendar__day_hidden'], day === currentDate && $style['calendar__day_highlighted']]"
				@click="setDate(day)">
				{{ day }}
			</Button>
		</div>
	</div>
</template>

<style lang="scss" module>
@use '../../../shared/ui/design' as design;

.calendar {
	display: flex;
	flex-direction: column;

	padding: design.$size-padding;

	background: design.$color-background;
	color: design.$color-text;

	&__header {
		display: flex;
		height: design.$size-tile;
	}

	&__title {
		display: flex;
		flex-grow: 1;
		justify-content: center;
		align-items: center;
	}

	&__month-change-button {
		width: design.$size-tile;
	}

	&__days-names {
		display: flex;

		background-color: design.$color-primary-800;
	}

	&__day-name {
		width: design.$size-tile;
		flex-shrink: 0;
	}

	&__days {
		display: grid;
		grid-template-columns: design.$size-tile design.$size-tile design.$size-tile design.$size-tile design.$size-tile design.$size-tile design.$size-tile;
		grid-template-rows: design.$size-tile design.$size-tile design.$size-tile design.$size-tile design.$size-tile design.$size-tile ;
	}

	&__day {
		&_hidden {
			visibility: hidden;
		}

		&_highlighted {
			background-color: design.$color-accent;
		}
	}
}
</style>
