<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '../stores/auth'

const router = useRouter()
const auth = useAuthStore()
const email = ref('')
const password = ref('')
const error = ref('')
const loading = ref(false)

async function submit() {
  error.value = ''
  loading.value = true
  try {
    await auth.login(email.value, password.value)
    router.push('/upload')
  } catch (e) {
    error.value = e.message
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <main class="app-shell grid place-items-center">
    <div class="grid w-full max-w-5xl overflow-hidden border-2 border-[#171717] bg-[#fffdf7] shadow-[6px_6px_0_#171717] lg:grid-cols-[1.1fr_.9fr]">
      <section class="relative hidden min-h-[600px] overflow-hidden border-r-2 border-[#171717] bg-[#f6c84a] p-10 lg:flex lg:flex-col lg:justify-between">
        <div class="halftone absolute inset-0 opacity-70"></div>
        <div class="relative"><router-link to="/" class="comic-heading text-lg font-bold">MOTION COMICS<span class="text-[#f04435]">.</span></router-link><p class="eyebrow mt-16 text-[#171717]">PANEL TO MOTION / STUDIO</p><h1 class="comic-heading mt-4 max-w-md text-5xl font-bold leading-[.98] tracking-[-.05em]">A still frame is only the beginning.</h1><p class="mt-5 max-w-sm text-sm leading-6 text-[#494237]">Bawa karya komikmu ke layar bergerak. Susun adegan, arahkan kamera, hidupkan ceritanya.</p></div>
        <div class="relative grid grid-cols-3 gap-2 comic-label text-[9px] font-medium uppercase tracking-widest"><div v-for="(item, index) in ['Pilih panel', 'Atur gerak', 'Tonton']" :key="item" class="border-2 border-[#171717] bg-[#fffdf7] p-3"><strong class="mb-2 block text-lg">0{{ index + 1 }}</strong>{{ item }}</div></div>
      </section>
      <form @submit.prevent="submit" class="flex min-h-[600px] flex-col justify-center p-7 sm:p-12">
        <router-link to="/" class="comic-heading mb-12 text-sm font-bold lg:hidden">MOTION COMICS<span class="text-[#f04435]">.</span></router-link>
        <p class="eyebrow">SELAMAT DATANG KEMBALI</p><h2 class="comic-heading mt-3 text-3xl font-bold tracking-tight">Masuk ke studio.</h2><p class="mt-2 text-sm text-[#777168]">Lanjutkan storyboard yang sedang kamu kerjakan.</p>
        <div class="mt-8"><label class="mb-2 block text-sm font-semibold">Alamat email</label><input v-model="email" type="email" required autocomplete="email" class="field" placeholder="nama@email.com" /></div>
        <div class="mt-5"><label class="mb-2 block text-sm font-semibold">Kata sandi</label><input v-model="password" type="password" required autocomplete="current-password" class="field" placeholder="Masukkan kata sandi" /></div>
        <p v-if="error" class="mt-4 border-2 border-[#f04435] bg-[#f04435]/5 px-4 py-3 text-sm text-[#b52c22]">{{ error }}</p>
        <button type="submit" :disabled="loading" class="btn-primary mt-6 w-full">{{ loading ? 'Sedang masuk...' : 'Masuk ke studio →' }}</button>
        <p class="mt-6 text-center text-sm text-[#777168]">Belum punya akun? <router-link to="/register" class="font-bold text-[#f04435] hover:underline">Buat akun</router-link></p>
      </form>
    </div>
  </main>
</template>
