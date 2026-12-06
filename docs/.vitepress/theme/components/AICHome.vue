<script setup>
import {withBase} from 'vitepress' 
import AICIcon from './AICIcon.vue'
import AICNetwork from './AICNetwork.vue'

const siteHref = (href) => href.startsWith('http') ? href : withBase(href) 
const pillars = [
  { number: '01', icon: 'shield', title: 'Ethics at the kernel.', text: 'Not a policy layer added after launch. Refusal, audit, and fail-closed constraints belong near the point of authorization.', tag: 'ETHICAL BY ARCHITECTURE', href: '/technology/' },
  { number: '02', icon: 'network', title: 'Agency stays human.', text: 'Intelligence should expand human agency, not replace it. Meaning-critical decisions remain human-gated, even as systems evolve.', tag: 'HUMAN MEANING NETWORK', href: '/ecosystem/hmn' },
  { number: '03', icon: 'eye', title: 'Trust through scrutiny.', text: 'Inspectable artifacts. Accountable governance. No secret dual stack. We build in the open, so trust can be examined—not demanded.', tag: 'RADICAL TRANSPARENCY', href: 'https://github.com/AdaptiveIntelligenceCircle/AIC-TransparencyDashboard' }
]
const stages = [
  { name: 'Phase 0', label: 'FOUNDATIONS', text: 'Reference network & refusal baseline', status: 'Design / engineering' },
  { name: 'Emergence', label: 'TESTNET TRACK', text: 'Kernel, governance, DePin & agents', status: 'Parallel development' },
  { name: 'Resonance', label: 'TESTNET TRACK', text: 'Self-sovereign identity & HMN depth', status: 'Parallel development' },
  { name: 'Transcendence', label: 'TESTNET TRACK', text: 'Identity hardening & recovery', status: 'Parallel development' },
  { name: 'Covenant', label: 'CRITERIA-GATED', text: 'A main surface, only when earned', status: 'Not declared' }
]
const projects = [
  { type: 'INTELLIGENCE', name: 'AdaptiveAI', text: 'Core adaptive interaction work.', href: 'https://github.com/AdaptiveIntelligenceCircle/AdaptiveAI-' },
  { type: 'MEANING', name: 'Human Meaning Network', text: 'Human meaning in a post-integration world.', href: 'https://github.com/AdaptiveIntelligenceCircle/Human-Meaning-Network' },
  { type: 'GOVERNANCE', name: 'AIC Legal', text: 'The legal and governance foundations.', href: 'https://github.com/AdaptiveIntelligenceCircle/AIC-Legal' }
]
</script>

<template>
  <div class="home-page">
    <section class="hero container" aria-labelledby="hero-title">
      <div class="hero-content">
        <div class="eyebrow"><span class="status-dot"></span> INDEPENDENT MINDS. SHARED FUTURES.</div>
        <h1 id="hero-title">Intelligence,<br>with a <em>conscience.</em></h1>
        <p class="hero-description">An independent initiative building ethical coordination infrastructure for a world where humans and intelligent systems evolve together.</p>
        <div class="hero-actions">
          <a class="button button-primary" :href="withBase('/philosophy')">Explore our philosophy <AICIcon /></a>
          <a class="text-link" :href="withBase('/technology')>Discover the architecture <AICIcon name="northeast" /></a>
        </div>
        <div class="hero-footnote"><span class="short-line"></span> From the Global South. For a shared world.</div>
      </div>
      <AICNetwork />
    </section>

    <div class="status-strip">
      <div class="container status-strip-inner">
        <span class="status-label"><span class="status-dot"></span> OPEN BY DESIGN</span>
        <span>Non-profit oriented <b>/</b> Open-source foundations <b>/</b> Human-gated meaning</span>
        <a :href="withBase('/Roadmap')">Pre-Covenant · In development <AICIcon name="northeast" /></a>
      </div>
    </div>

    <section class="principles-section container section-space" aria-labelledby="principles-title">
      <div class="section-heading">
        <div><p class="eyebrow section-index">01 / THE FOUNDATION</p><h2 id="principles-title">Different by principle.<br>Not just by design.</h2></div>
        <p>More intelligence is not enough.<br>What matters is who it serves, what it refuses,<br class="desktop-break"> and what it leaves in human hands.</p>
      </div>
      <div class="pillar-grid">
        <a v-for="pillar in pillars" :key="pillar.number" class="pillar-card" :href="pillar.href">
          <div class="pillar-card-top"><AICIcon :name="pillar.icon" /><span>{{ pillar.number }}</span></div>
          <h3>{{ pillar.title }}</h3><p>{{ pillar.text }}</p>
          <div class="pillar-card-bottom"><span>{{ pillar.tag }}</span><AICIcon name="northeast" /></div>
        </a>
      </div>
    </section>

    <section class="third-path-section">
      <div class="container third-path-inner">
        <div class="third-path-label"><p class="eyebrow section-index">02 / THE THIRD PATH</p><div class="path-glyph" aria-hidden="true"><span></span><span></span><span></span></div></div>
        <div class="third-path-content"><h2>Neither captured by power.<br>Nor governed by profit.<br><em>Accountable to principle.</em></h2><p>We explore a third path for human–AI coordination: independent of pure state capture and commercial rule-power. A substrate for shared understanding—not another platform to own it.</p><a href="/philosophy/third-path" class="text-link">Understand the Third Path <AICIcon name="northeast" /></a></div>
      </div>
    </section>

    <section class="protocol-section container section-space" aria-labelledby="protocol-title">
      <div class="section-heading">
        <div><p class="eyebrow section-index">03 / A DELIBERATE EVOLUTION</p><h2 id="protocol-title">Built carefully.<br>Not declared prematurely.</h2></div>
        <div class="section-heading-aside"><p>Our protocol ladder is a map of intended capability,<br class="desktop-break"> not a claim of completed milestones.</p><a href="/Roadmap" class="text-link">Read the roadmap <AICIcon name="northeast" /></a></div>
      </div>
      <div class="protocol-stages">
        <article v-for="(stage, i) in stages" :key="stage.name" class="protocol-stage" :class="{ 'stage-current': i === 0, 'stage-gated': i === 4 }">
          <div class="stage-track"><span>{{ String(i + 1).padStart(2, '0') }}</span><i></i></div>
          <p class="eyebrow">{{ stage.label }}</p><h3>{{ stage.name }}</h3><p class="stage-description">{{ stage.text }}</p><span class="stage-status">{{ stage.status }}</span>
        </article>
      </div>
      <p class="protocol-note"><span class="status-dot"></span> TestNet proves refusal and audit. Slogans do not. <span>Covenant remains undeclared until its checklist passes.</span></p>
    </section>

    <section class="ecosystem-section container section-space" aria-labelledby="ecosystem-title">
      <div class="section-heading"><div><p class="eyebrow section-index">04 / CONNECTED, NOT CENTRALIZED</p><h2 id="ecosystem-title">One purpose.<br>Many open frontiers.</h2></div><a href="https://github.com/AdaptiveIntelligenceCircle" target="_blank" rel="noopener noreferrer" class="text-link">Explore the organization <AICIcon name="northeast" /></a></div>
      <div class="project-list">
        <a v-for="project in projects" :key="project.name" :href="project.href" target="_blank" rel="noopener noreferrer" class="project-row"><span class="eyebrow">{{ project.type }}</span><h3>{{ project.name }}</h3><p>{{ project.text }}</p><span class="project-arrow"><AICIcon name="northeast" /></span></a>
      </div>
      <div class="ecosystem-footnote">Independent projects. Shared ethical foundations. <a :href="withBase('/ecosystem')">See how they connect <AICIcon /></a></div>
    </section>

    <section class="invitation-section container">
      <p class="eyebrow"><span class="status-dot"></span> AN OPEN INVITATION</p>
      <h2>The future is not a spectator sport.<br><em>Bring your perspective.</em></h2>
      <p>We’re looking for thoughtful builders, researchers, and knowledge<br class="desktop-break"> companions. Not more noise. More substance.</p>
      <a :href="withBase('/Contribute')" class="button button-primary">Find your way to contribute <AICIcon name="northeast" /></a>
      <span class="invitation-note">No token grants authority. No partner owns the protocol.</span>
    </section>
  </div>
</template>
