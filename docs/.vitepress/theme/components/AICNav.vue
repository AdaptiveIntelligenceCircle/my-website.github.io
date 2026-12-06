<script setup>
import { ref, watch } from 'vue'
import { useRoute, withBase } from 'vitepress'
import AICIcon from './AICIcon.vue'

const route = useRoute()
const open = ref(false)
const links = [
  ['Philosophy', '/philosophy/'],
  ['Ecosystem', '/ecosystem/'],
  ['Technology', '/technology/'],
  ['Roadmap', '/Roadmap']
]
watch(() => route.path, () => { open.value = false })
</script>

<template>
  <header class="site-header" @keydown.esc="open = false">
    <div class="nav-shell">
      <a :href="withBase('/')" class="brand" aria-label="Adaptive Intelligence Circle home">
        <span class="brand-symbol" aria-hidden="true"><span></span><span></span><span></span></span>
        <span class="brand-name">AIC<span>Adaptive Intelligence Circle</span></span>
      </a>
      <button class="mobile-toggle" type="button" :aria-expanded="open" aria-controls="main-navigation" @click="open = !open">
        {{ open ? 'Close' : 'Menu' }} <span aria-hidden="true">{{ open ? '−' : '+' }}</span>
      </button>
      <nav id="main-navigation" class="main-navigation" :class="{ 'is-open': open }" aria-label="Main navigation">
        <a v-for="[label, href] in links" :key="href" :href="withBase(href)" :aria-current="route.path === href ? 'page' : undefined">{{ label }}</a>
        <a class="nav-github" href="https://github.com/AdaptiveIntelligenceCircle" target="_blank" rel="noopener noreferrer" aria-label="AIC on GitHub (opens in new tab)"><AICIcon name="github" /></a>
        <a class="nav-participate" href="/Contribute">Participate <AICIcon name="northeast" /></a>
      </nav>
    </div>
  </header>
</template>
