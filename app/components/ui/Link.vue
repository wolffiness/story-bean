<script setup lang="ts">
import type { State } from '~/types/link'

type BaseProps = {
	state?: State
}

type LinkProps = BaseProps & {
	href: string
	isButton?: false
}

type ButtonProps = BaseProps & {
	type: 'reset' | 'button' | 'submit' | undefined
	isButton: true
}

const props = defineProps<ButtonProps | LinkProps>()

const state = props.state !== undefined ? `state-${props.state}` : ''

const classes = `link ${state}`
</script>

<template>
	<button v-if="props.isButton" :type="props.type" :class="classes">
		<slot />
	</button>

	<a v-else>
		<slot />
	</a>
</template>

<style lang="scss">
a,
.link {
	text-decoration: underline;

	&:hover {
		cursor: pointer;
	}
}

button.link {
	background: transparent;
	padding: 0;
	margin: 0;
}
</style>
