<script setup>
// Poin 11: Penanganan Peristiwa (Event Handling)
function klikSaya() {
  alert("Tombol di halaman About berhasil diklik!")
}
</script>

<template>
  <div>
    <h1>Tentang Aplikasi Ini</h1>
    <p>Ini adalah halaman kedua yang dibuat menggunakan perutean otomatis Nuxt.</p>
    
    <button @click="klikSaya">Klik Saya</button>
    
    <br /><br />
    <NuxtLink to="/">Kembali ke Home</NuxtLink>
  </div>
</template>

<style scoped>
button {
  padding: 8px 12px;
  background-color: #007bc4;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>