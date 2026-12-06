<script setup>
import { computed } from 'vue'
import { useData, withBase } from 'vitepress'
import AICNav from './components/AICNav.vue'
import AICFooter from './components/AICFooter.vue'
import AICHome from './components/AICHome.vue'

const { page } = useData()
const isHome = computed(() => page.value.relativePath === 'index.md')
</script>

<template>
  <div class="aic-root">
    <a class="skip-link" href="#main-content">Skip to content</a>
    <AICNav />

    <main id="main-content" class="aic-main" tabindex="-1">
      <div v-if="isHome">
        <AICHome />
        <section class="institutional-overview container" aria-label="Full institutional overview">
          <details>
            <summary><span>THE FULL PICTURE</span> Our commitments, boundaries & public status <span class="details-plus" aria-hidden="true">+</span></summary>
            <div class="reading overview-reading"><Content /></div>
          </details>
        </section>
      </div>

      <div v-else class="reading document-page">
        <a :href="withBase('/')" class="document-back">← Back to the circle</a>
        <Content />
      </div>
    </main>

    <AICFooter />

  </div>
</template>
