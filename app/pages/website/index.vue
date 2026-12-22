<script setup lang="ts">
import logoImg from '@img/logo.svg'

definePageMeta({
	layout: 'website-no-header',
})

useHead({
	title: 'Story Bean',
})
</script>

<template>
	<main id="website">
		<section id="hero" class="shadow-md bg-accent">
			<div class="d-flex flex-col align-center">
				<UiImg alt="Logo" :src="logoImg" />

				<div class="d-flex flex-col align-center gap-2">
					<div class="d-flex flex-col gap-05">
						<h1>{{ $t('website-hero-h1') }}</h1>
						<p>{{ $t('website-hero-p') }}</p>
					</div>

					<div class="d-flex gap-1">
						<UiButton :is-link="true" href="/website/signup" btn-type="primary">
							{{ $t('website-hero-btn-signup') }}
						</UiButton>

						<UiButton
							:is-link="true"
							href="/website/login"
							btn-type="secondary"
						>
							{{ $t('website-hero-btn-login') }}
						</UiButton>
					</div>
				</div>
			</div>
		</section>
	</main>
	<footer id="website-footer">
		<div><UiLang /></div>
	</footer>
</template>

<style lang="scss">
#website section,
footer#website-footer {
	display: flex;
	flex-direction: column;
	align-items: center;
	width: 100%;

	& > div {
		max-width: var(--max-width);
	}
}

#website {
	#hero {
		padding: 3em 0;

		> div {
			img {
				height: 5em;
			}

			h1,
			p {
				color: var(--bg);
				@supports (color: contrast-color(var(--accent))) {
					color: contrast-color(var(--accent));
				}
				text-align: center;
			}

			p {
				font-size: var(--size-h5);
			}

			> div div:last-of-type {
				.btn-secondary {
					background-color: transparent;
					border-color: transparent;
					text-decoration: underline;
					color: var(--bg);
					@supports (color: contrast-color(var(--accent))) {
						color: contrast-color(var(--accent));
					}

					&:hover {
						background-color: var(--secondary);
						border-color: var(--secondary);
						color: var(--text);
					}
				}
			}
		}
	}
}

footer#website-footer {
	background-color: var(--bg-dark);
	& > div {
		width: 100%;
	}
}
</style>
