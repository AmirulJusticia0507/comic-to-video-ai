<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { api } from '../api/client'

const router = useRouter()
const email = ref('')
const password = ref('')
const error = ref('')
const loading = ref(false)

async function submit() {
  error.value = ''
  loading.value = true
  try {
    await api('/auth/register', { method: 'POST', body: { email: email.value, password: password.value } })
    router.push('/login')
  } catch (e) {
    error.value = e.message
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <main class="app-shell grid place-items-center">
    <form @submit.prevent="submit" class="surface w-full max-w-md p-7 sm:p-10">
      <router-link to="/" class="comic-heading mb-9 block text-sm font-bold">MOTION COMICS<span class="text-[#f04435]">.</span></router-link>
      <p class="eyebrow">MULAI EDISI PERTAMAMU</p><h1 class="comic-heading mt-3 text-3xl font-bold tracking-tight">Buat akun studio.</h1><p class="mt-2 text-sm leading-6 text-[#777168]">Sepuluh kredit render sudah termasuk untuk memulai.</p>
      <div class="mt-8"><label class="mb-2 block text-sm font-semibold">Alamat email</label><input v-model="email" type="email" required autocomplete="email" class="field" placeholder="nama@email.com" /></div>
      <div class="mt-5"><label class="mb-2 block text-sm font-semibold">Kata sandi</label><input v-model="password" type="password" required minlength="8" autocomplete="new-password" class="field" placeholder="Minimal 8 karakter" /></div>
      <p v-if="error" class="mt-4 border-2 border-[#f04435] bg-[#f04435]/5 px-4 py-3 text-sm text-[#b52c22]">{{ error }}</p>
      <button type="submit" :disabled="loading" class="btn-primary mt-6 w-full">{{ loading ? 'Membuat akun...' : 'Buat akun →' }}</button>
      <p class="mt-6 text-center text-sm text-[#777168]">Sudah punya akun? <router-link to="/login" class="font-bold text-[#f04435] hover:underline">Masuk ke studio</router-link></p>
    </form>
  </main>
</template>
