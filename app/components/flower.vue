<script setup>
defineProps({
  decorative: {
    type: Boolean,
    default: true,
  },
})
</script>

<template>
  <svg
    viewBox="0 0 400 400"
    class="flower-svg"
    :role="decorative ? 'presentation' : 'img'"
    :aria-hidden="decorative ? 'true' : undefined"
    :aria-label="decorative ? undefined : 'Ilustrasi bunga pastel'"
    xmlns="http://www.w3.org/2000/svg"
  >
    <g transform="translate(200 200)" stroke="var(--ink)" stroke-width="3">
      <g
        v-for="petal in 10"
        :key="petal"
        class="flower-petal"
        :style="{ '--petal-index': petal }"
        :transform="`rotate(${petal * 36})`"
      >
        <ellipse
        cx="0"
        cy="-67"
        rx="39"
        ry="77"
        :fill="petal % 2 ? 'var(--pink)' : 'var(--lavender)'"
        />
      </g>
      <circle r="43" fill="var(--sun)" />
      <circle r="8" fill="var(--pink)" stroke="none" />
    </g>
    <path
      d="M194 260 C180 300 181 326 166 351 M206 260 C220 300 219 326 234 351"
      fill="none"
      stroke="var(--mint)"
      stroke-width="12"
      stroke-linecap="round"
    />
    <path d="M183 315 C150 288 130 302 143 325 C155 339 172 331 183 315Z" fill="var(--mint)" stroke="var(--ink)" stroke-width="3" />
    <path d="M217 330 C250 303 270 317 257 340 C245 354 228 346 217 330Z" fill="var(--mint)" stroke="var(--ink)" stroke-width="3" />
  </svg>
</template>
