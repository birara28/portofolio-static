<script setup>
const works = useWorks()

useSeoMeta({ title: 'Project | Ima Shabira', description: 'Pilihan project dan poster Ima Shabira.' })
</script>

<template>
  <div class="decor-page decor-page--project">
    <Flower class="flower-decor" />
    <div class="wrap page-head">
      <h1>Project</h1>
      <p>Beberapa eksplorasi desain, mulai dari UI/UX hingga identitas visual dan poster.</p>
    </div>

    <section class="section">
      <div class="wrap">
        <div v-if="works.length" class="works">
          <ProjectCard v-for="w in works" :key="w.slug" :work="w" />
        </div>
        <p v-else class="empty">Belum ada project yang ditampilkan.</p>
      </div>
    </section>
  </div>
</template>