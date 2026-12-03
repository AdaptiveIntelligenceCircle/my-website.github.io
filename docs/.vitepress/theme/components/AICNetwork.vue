<script setup>
// Deterministic spherical lattice: an open network, not a central authority.
const nodes = Array.from({ length: 104 }, (_, i) => {
  const y = 1 - (i / 103) * 2
  const radius = Math.sqrt(1 - y * y)
  const theta = i * Math.PI * (3 - Math.sqrt(5))
  const x = Math.cos(theta) * radius
  const z = Math.sin(theta) * radius
  return { x: 250 + x * 173, y: 250 + y * 173, z, opacity: 0.18 + (z + 1) * 0.32 }
})
const edges = nodes.flatMap((a, i) => nodes.slice(i + 1).flatMap((b, j) => {
  const distance = Math.hypot(a.x - b.x, a.y - b.y, (a.z - b.z) * 173)
  return distance < 69 ? [{ a, b, id: `${i}-${j}`, opacity: Math.min(a.opacity, b.opacity) * 0.55 }] : []
}))
</script>

<template>
  <div class="network-art">
    <div class="network-coordinate coordinate-top">DISTRIBUTED BY DESIGN</div>
    <svg viewBox="0 0 500 500" role="img" aria-label="A spherical network of interconnected peers, with no central node">
      <defs>
        <radialGradient id="network-halo">
          <stop offset="0" stop-color="#b2c98b" stop-opacity=".09" />
          <stop offset="1" stop-color="#b2c98b" stop-opacity="0" />
        </radialGradient>
      </defs>
      <circle cx="250" cy="250" r="245" fill="url(#network-halo)" />
      <g class="orbital-guides" fill="none" stroke="#849175" stroke-width=".6">
        <circle cx="250" cy="250" r="213" stroke-dasharray="2 7" opacity=".35" />
        <ellipse cx="250" cy="250" rx="241" ry="81" transform="rotate(-28 250 250)" opacity=".3" />
        <path d="M250 19v16m0 430v16M19 250h16m430 0h16" opacity=".7" />
      </g>
      <g class="network-sphere">
        <line v-for="edge in edges" :key="edge.id" :x1="edge.a.x" :y1="edge.a.y" :x2="edge.b.x" :y2="edge.b.y" stroke="#b3c49b" stroke-width=".7" :opacity="edge.opacity" />
        <circle v-for="(node, index) in nodes" :key="index" :cx="node.x" :cy="node.y" :r="node.z > .65 ? 2.5 : 1.5" :fill="index % 9 === 0 ? '#d2e6a7' : '#9eaf8c'" :opacity="node.opacity" />
        <circle :cx="nodes[36].x" :cy="nodes[36].y" r="7" fill="none" stroke="#d2e6a7" stroke-width=".6" opacity=".65" />
        <circle :cx="nodes[71].x" :cy="nodes[71].y" r="7" fill="none" stroke="#d2e6a7" stroke-width=".6" opacity=".65" />
      </g>
    </svg>
    <div class="network-caption"><span class="tiny-cross">+</span> MANY NODES. SHARED PRINCIPLES. <span class="tiny-cross">+</span></div>
    <div class="network-key"><i></i> Conceptual topology <span>Not a live network</span></div>
  </div>
</template>
