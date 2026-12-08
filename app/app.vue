<script setup>
const profile = useProfile()
const links = [
  { to: '/', label: 'Beranda' },
  { to: '/project', label: 'Project' },
  { to: '/skill', label: 'Skill' },
  { to: '/tentang', label: 'Tentang' },
]
useHead({ htmlAttrs: { lang: 'id' } })
</script>

<template>
  <div class="site-shell">
    <div class="ambient-effects" aria-hidden="true">
      <span class="ambient-orb ambient-orb--lavender" />
      <span class="ambient-orb ambient-orb--mint" />
      <span class="ambient-orb ambient-orb--sun" />
      <span class="ambient-orb ambient-orb--peach" />
    </div>
    <a class="skip" href="#main">Lewati ke konten</a>
    <header class="site-header">
      <div class="wrap">
        <NuxtLink to="/" class="logo">Portofolio - {{ profile.name }}</NuxtLink>
        <nav class="nav" aria-label="Menu utama">
          <NuxtLink v-for="l in links" :key="l.to" :to="l.to">{{ l.label }}</NuxtLink>
        </nav>
      </div>
    </header>

    <main id="main">
      <NuxtPage :transition="{ name: 'page', mode: 'out-in', appear: true }" />
    </main>

    <footer class="site-footer">
      <div class="wrap">
        <p>© 2026 {{ profile.name }}</p>
        <p>
          <a v-for="(s, i) in profile.socials" :key="s.label" :href="s.url" target="_blank" rel="noopener">{{ s.label }}<span v-if="i < profile.socials.length - 1">, </span></a>
        </p>
      </div>
    </footer>
  </div>
</template>