<script setup>
const profile = useProfile()
const portrait = { title: profile.name, shape: 'bloom', palette: ['#F6DFA0', '#F3BCCB', '#789CF5', '#1C2B49'], image: 'bira-biru.jpg' } // isi image: '/foto-ima-shabira.jpg' untuk foto asli
useSeoMeta({ title: 'Tentang | Ima Shabira', description: `Tentang ${profile.name}, ${profile.role}.` })
</script>

<template>
  <div class="decor-page decor-page--about">
    <Flower class="flower-decor" />
    <div class="wrap page-head">
      <h1>Tentang</h1>
    </div>

    <section class="section">
      <div class="wrap about-grid">
        <div class="portrait"><WorkArt :work="portrait" /></div>

        <div>
          <!-- GANTI: tulis bio aslimu di sini -->
          <div class="about-text">
            <p>Halo, perkenalkan, saya Ima Shabira siswi SMK Negeri 71 Jakarta pada jurusan Rekayasa Perangkat Lunak (RPL). Saya memiliki minat di bidang desain UI/UX, pengembangan frontend, desain visual dan editing, serta data entry. Saya senang merancang tampilan website, membuat poster dan mengedit foto atau video, serta mengelola data.</p>
            
            <p>Saya berharap melalui portofolio ini, saya bisa mengembangkan kemampuan dan mendapatkan pengalaman baru di dunia kerja.</p>
          </div>

          <!-- GANTI: pendidikan, pengalaman, dan pameran -->
          <ul class="facts">
            <li><b>2022-2025</b><span>SMP Negeri 92 Jakarta</span></li>
            <li><b>2025-2028</b><span>SMK Negeri 71 Jakarta</span></li>
          </ul>
          <div class="hero-actions">
            <NuxtLink to="/kontak" class="btn">Ajak saya bekerja sama</NuxtLink>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>