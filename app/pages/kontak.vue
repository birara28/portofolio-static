<script setup>
const profile = useProfile()
useSeoMeta({ title: 'Kontak | Ima Shabira', description: `Hubungi ${profile.name} untuk project UI/UX, frontend development, desain visual dan editing, serta data entry.` })
</script>

<template>
  <div class="decor-page decor-page--contact">
    <Flower class="flower-decor" />
    <div class="wrap page-head">
      <h1>Kontak</h1>
      <p>Ceritakan proyekmu: tujuan, ukuran, dan tenggat. Saya akan balas lewat email.</p>
    </div>

    <section class="section">
      <div class="wrap">
        <p v-if="profile.available" class="status">Menerima proyek baru</p>
        <div>
          <a class="big-mail" :href="`mailto:${profile.email}`">{{ profile.email }}</a>
        </div>

        <ul class="pills" style="margin-top: 2.5rem">
          <li v-for="s in profile.socials" :key="s.label">
            <a :href="s.url" target="_blank" rel="noopener">{{ s.label }}</a>
          </li>
        </ul>
      </div>
    </section>
  </div>
</template>