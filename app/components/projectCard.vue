<script setup>
defineProps({
  work: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <figure class="work">
    <component
      :is="work.url ? 'a' : 'div'"
      class="work-link"
      :href="work.url || undefined"
      :target="work.url ? '_blank' : undefined"
      :rel="work.url ? 'noopener noreferrer' : undefined"
    >
      <div class="work-art"><WorkArt :work="work" /></div>
      <div class="work-copy">
        <h3>{{ work.title }}</h3>
        <p class="work-meta">{{ work.category }}{{ work.year ? ` · ${work.year}` : '' }}{{ work.tools ? ` · ${work.tools}` : '' }}</p>
        <p v-if="work.desc" class="work-desc">{{ work.desc }}</p>
        <span v-if="work.url" class="work-visit">Lihat project ↗</span>
      </div>
    </component>
  </figure>
</template>
