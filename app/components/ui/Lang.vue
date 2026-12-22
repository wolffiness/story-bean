<script setup lang="ts">
const { locales, setLocale } = useI18n()
</script>

<template>
	<ul>
		<li
			v-for="locale in locales"
			:key="locale.code"
			@click="setLocale(locale.code)"
		>
			<UiLink :is-button="true" type="button">
				{{ locale.name }}
			</UiLink>
		</li>
	</ul>
</template>

<style lang="scss">
ul {
	padding: 0;
}
</style>
