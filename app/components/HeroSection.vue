<script setup lang="ts">
const { t } = useI18n()
const years = useExperienceYears()

const words = computed(() => t('hero.tagline').split(' '))
</script>

<template>
  <section
    aria-labelledby="hero-title"
    class="relative flex min-h-[calc(100svh-6rem)] flex-col overflow-hidden"
  >
    <div class="relative z-10 mx-auto w-full max-w-7xl px-4 pt-10 sm:px-8 sm:pt-14 lg:my-auto lg:pt-0 lg:pb-[12vh]">
      <div class="max-w-xl lg:max-w-2xl">
        <h1
          id="hero-title"
          class="font-display text-highlighted"
        >
          <i18n-t
            keypath="hero.greeting"
            tag="span"
            scope="global"
            data-greeting
            class="block text-[clamp(2rem,4.5vw,3.5rem)] leading-none font-semibold"
          >
            <template #name>
              <span class="text-primary">Dimitrije</span>
            </template>
          </i18n-t>

          <span class="sr-only">{{ t('hero.tagline') }}</span>
          <span
            :key="t('hero.tagline')"
            aria-hidden="true"
            class="mt-4 block text-[18.5vw] leading-[0.86] font-extrabold tracking-[-0.01em] text-balance uppercase sm:text-[clamp(3.25rem,9vw,7.75rem)] sm:leading-[0.88]"
          >
            <template
              v-for="(word, i) in words"
              :key="i"
            >
              <span data-word-mask><span
                data-word
                :style="{ '--i': i }"
              >{{ word }}</span></span>{{ ' ' }}
            </template>
          </span>
        </h1>

        <p class="mt-6 max-w-136 text-base leading-relaxed text-muted sm:mt-8 sm:text-xl">
          <span class="block">{{ t('hero.role') }}</span>
          <span class="block">{{ t('hero.subtitle', years) }}</span>
        </p>

        <!-- On phones the two buttons split the width, with the profiles in a row below -->
        <div class="mt-8 grid grid-cols-2 gap-3 sm:mt-10 sm:flex sm:flex-wrap">
          <UButton
            to="#work"
            size="xl"
            class="justify-center rounded-lg px-6 text-white"
          >
            {{ t('hero.seeWork') }}
          </UButton>
          <UButton
            to="#contact"
            size="xl"
            color="neutral"
            variant="outline"
            class="justify-center rounded-lg px-6"
          >
            {{ t('hero.getInTouch') }}
          </UButton>

          <div class="col-span-2 -ml-2.5 flex items-center gap-1 sm:ml-2">
            <UButton
              v-for="social in socials"
              :key="social.to"
              :to="social.to"
              target="_blank"
              rel="noopener me"
              :icon="social.icon"
              :aria-label="social.label"
              size="xl"
              color="neutral"
              variant="ghost"
              square
              class="rounded-lg text-muted hover:text-(--brand)"
              :style="{ '--brand': social.brand }"
            />
            <UButton
              to="/dimitrije-gerencic-cv.pdf"
              external
              download="Dimitrije Gerencic CV.pdf"
              icon="i-lucide-download"
              size="xl"
              color="neutral"
              variant="ghost"
              class="rounded-lg text-muted hover:text-primary"
            >
              {{ t('hero.downloadCv') }}
            </UButton>
          </div>
        </div>
      </div>
    </div>

    <div class="relative mt-8 flex min-h-56 w-full flex-1 flex-col max-sm:max-h-[60svh] sm:mt-12 sm:h-88 sm:flex-none lg:absolute lg:inset-x-0 lg:bottom-0 lg:mt-0 lg:h-[min(78%,max(64%,26vw))]">
      <MountainRidge
        parallax
        class="w-full flex-1"
      />
    </div>
  </section>
</template>

<style scoped>
/* Each word rises out of its own line mask, one after another */
[data-word-mask] {
  display: inline-block;
  overflow: hidden;
  /* Room above for accents like the caron in Š, and below for descenders */
  padding-top: 0.14em;
  margin-top: -0.14em;
  padding-bottom: 0.06em;
  margin-bottom: -0.06em;
  vertical-align: top;
}

[data-word] {
  display: inline-block;
}

@media (prefers-reduced-motion: no-preference) {
  [data-greeting] {
    opacity: 0;
    animation: greet 0.7s cubic-bezier(0.22, 1, 0.36, 1) 0.1s forwards;
  }

  [data-word] {
    transform: translateY(140%);
    animation: rise 0.9s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    animation-delay: calc(0.45s + var(--i) * 0.08s);
  }
}

@keyframes greet {
  from {
    opacity: 0;
    transform: translateY(0.4em);
  }

  to {
    opacity: 1;
    transform: none;
  }
}

@keyframes rise {
  to {
    transform: translateY(0);
  }
}
</style>
