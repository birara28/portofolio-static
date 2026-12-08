<script setup>
const profile = useProfile()
const featured = useWorks().slice(0, 4)
const { groups } = useSkills()

useSeoMeta({
  title: `${profile.name} | ${profile.role}`,
  description: `Portofolio ${profile.name} dalam UI/UX design, frontend development, desain visual dan editing, serta data entry.`,
})
</script>

<template>
  <div>
    <section class="hero">
      <div class="wrap hero-grid">
        <div>
          <h1>{{ profile.name }}</h1>
          <p class="hero-role">{{ profile.role }}</p>
          <p class="hero-lead">Menggabungkan desain digital, pengembangan website, editing video, dan pengelolaan data dengan teliti.</p>
          <div class="hero-actions">
            <NuxtLink to="/project" class="btn">Lihat project</NuxtLink>
            <NuxtLink to="/kontak" class="btn btn-ghost">Hubungi saya</NuxtLink>
          </div>
        </div>

        <Flower class="hero-art" :decorative="false" />
      </div>
    </section>

    <section class="section">
      <div class="wrap">
        <div class="section-head">
          <h2>Project terbaru</h2>
          <NuxtLink to="/project" class="text-link">Semua project</NuxtLink>
        </div>
        <div class="works">
          <ProjectCard v-for="w in featured" :key="w.slug" :work="w" />
        </div>
      </div>
    </section>

    <section class="section">
      <div class="wrap">
        <div class="section-head">
          <h2>Yang saya kerjakan</h2>
          <NuxtLink to="/skill" class="text-link">Skill dan proses</NuxtLink>
        </div>
        <div class="skill-grid">
          <article v-for="g in groups" :key="g.title" class="skill-card" :style="{ '--bg': g.bg, '--fg': g.fg }">
            <h3>{{ g.title }}</h3>
            <p>{{ g.text }}</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="wrap">
        <div class="cta-band">
          <h2>Punya proyek untuk dikerjakan?</h2>
          <NuxtLink to="/kontak" class="btn">Ceritakan idemu</NuxtLink>
        </div>
      </div>
    </section>
  </div>
</template>