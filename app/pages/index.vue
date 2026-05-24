<script setup>
// Poin 10: Pengikatan Data Reaktif
const nama = "Feisal Purnomo Silaban"

// Poin Baru: Fetch API menggunakan data online gratis (JSONPlaceholder)
// Kita hanya mengambil 3 data teratas saja
const { data: listData, pending, error } = await useFetch('https://jsonplaceholder.typicode.com/posts?_limit=3')
</script>

<template>
  <div>
    <Header />
    
    <h1>Selamat Datang di Nuxt JS</h1>
    <p>Halo, nama saya adalah <strong>{{ nama }}</strong></p>
    <p>Belajar Nuxt untuk Mahasiswa Informatika.</p>
    
    <hr />
    
    <div v-if="pending">Sedang memuat data dari internet...</div>
    
    <div v-else-if="error">Gagal mengambil data: {{ error.message }}</div>
    
    <div v-else>
      <h3>Daftar Berita Terbaru (Hasil Fetch API):</h3>
      <ul>
        <li v-for="item in listData" :key="item.id" class="item-berita">
          <strong>{{ item.title }}</strong>
          <p>{{ item.body }}</p>
        </li>
      </ul>
    </div>

    <hr />
    <NuxtLink to="/about">Pergi ke Halaman About</NuxtLink>
  </div>
</template>

<style scoped>
h1 {
  color: blue;
}
.item-berita {
  margin-bottom: 15px;
  background-color: #f9f9f9;
  padding: 10px;
  border-left: 4px solid #1a365d;
  list-style-type: none;
}
</style>