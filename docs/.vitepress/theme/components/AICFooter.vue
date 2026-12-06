<script setup>
import AICIcon from './AICIcon.vue'
</script>

<template>
  <footer class="site-footer">
    <div class="footer-top container">
      <div class="footer-identity">
        <a class="footer-wordmark" :href="withBase('/')">AIC<span class="wordmark-dot"></span></a>
        <p>Independent by principle.<br>Interconnected by purpose.</p>
      </div>
      <div class="footer-column"><h2>Explore</h2><a :href="withBase('/Philosophy/')">Philosophy</a><a href="/technology/">Technology</a><a href="/ecosystem/">Ecosystem</a></div>
      <div class="footer-column"><h2>Understand</h2><a :href="withBase('/Roadmap')"</a><a href="/faq">Questions & answers</a><a href="/Institutional">Institutional engagement</a></div>
      <div class="footer-column"><h2>Connect</h2><a href="https://github.com/AdaptiveIntelligenceCircle" target="_blank" rel="noopener noreferrer">GitHub <AICIcon name="northeast" /></a><a :href="withBase('/Contribute')">Contribute <AICIcon name="northeast" /></a><a href="/founder">About the founder</a></div>
    </div>
    <div class="footer-bottom container">
      <span>© {{ new Date().getFullYear() }} Adaptive Intelligence Circle</span>
      <span>Open source. Open to scrutiny. <a href="https://github.com/AdaptiveIntelligenceCircle/my-website.github.io/blob/main/LICENSE" target="_blank" rel="noopener noreferrer">GPL-3.0 <AICIcon name="northeast" /></a></span>
      <a href="#main-content">Back to top ↑</a>
    </div>
  </footer>
</template>
