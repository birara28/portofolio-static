<script setup>
const { groups, tools, process } = useSkills()
useSeoMeta({ title: 'Skill | Ima Shabira', description: 'UI/UX design, frontend development, desain visual dan editing, data entry, tools, dan proses kerja.' })
</script>

<template>
  <div class="decor-page decor-page--skill">
    <Flower class="flower-decor" />
    <div class="wrap page-head">
      <h1>Skill</h1>
      <p>Bidang yang saya tekuni: UI/UX design, frontend development, desain visual dan editing, serta data entry.</p>
    </div>

    <section class="section">
      <div class="wrap">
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
        <div class="section-head"><h2>Tools & teknologi</h2></div>
        <ul class="tools-grid">
          <li v-for="t in tools" :key="t.name" :style="{ '--tool-color': t.color, '--tool-foreground': t.foreground || '#fff' }">
            <span class="tool-icon" aria-hidden="true">{{ t.icon }}</span>
            <span>{{ t.name }}</span>
          </li>
        </ul>
      </div>
    </section>

    <section class="section">
      <div class="wrap">
        <div class="section-head"><h2>Cara kerja</h2></div>
        <ol class="steps">
          <li v-for="s in process" :key="s.title">
            <h3>{{ s.title }}</h3>
            <p>{{ s.text }}</p>
          </li>
        </ol>
      </div>
    </section>
  </div>
</template>