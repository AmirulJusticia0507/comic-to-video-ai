<script setup>
import { onMounted, ref } from 'vue'
import { api } from '../api/client'
import { useAuthStore } from '../stores/auth'

const auth = useAuthStore()
const projects = ref([])
const loading = ref(true)
const error = ref('')

async function load() {
  try { projects.value = await api('/projects') }
  catch (e) { error.value = e.message }
  finally { loading.value = false }
}

function logout() {
  auth.logout()
  window.location.href = '/login'
}

onMounted(async () => {
  await auth.fetchUser()
  await load()
})
</script>

<template>
  <main class="app-shell">
    <div class="mx-auto max-w-6xl">
      <nav class="mb-10 flex items-center justify-between border-b-2 border-[#171717] pb-4">
        <router-link to="/" class="flex items-center gap-3">
          <span class="grid h-11 w-11 place-items-center border-2 border-[#171717] bg-[#f04435] font-black text-white shadow-[3px_3px_0_#171717]">CM</span>
          <span><strong class="comic-heading block text-lg leading-none">MOTION COMICS</strong><small class="comic-label mt-1 block text-[9px] uppercase tracking-[.18em] text-[#777168]">The panel comes alive</small></span>
        </router-link>
        <div class="flex items-center gap-2 sm:gap-3">
          <span v-if="auth.user" class="status-pill">{{ auth.user.is_superadmin ? '∞ credits' : `${auth.user.credits} credits` }}</span>
          <button @click="logout" class="btn-secondary px-3 py-2 text-xs">Keluar</button>
        </div>
      </nav>

      <header class="relative mb-10 overflow-hidden border-2 border-[#171717] bg-[#f6c84a] px-6 py-8 shadow-[5px_5px_0_#171717] sm:px-10 sm:py-10">
        <div class="halftone absolute inset-y-0 right-0 w-1/2 opacity-60"></div>
        <div class="relative flex flex-col gap-6 sm:flex-row sm:items-end sm:justify-between">
          <div><p class="eyebrow text-[#171717]">STUDIO / PROJECTS</p><h1 class="comic-heading mt-3 max-w-2xl text-4xl font-bold leading-[.98] tracking-[-.055em] sm:text-6xl">Every great story<br />moves one panel at a time.</h1><p class="mt-4 max-w-lg text-sm leading-6 text-[#494237]">Susun panel, arahkan gerak, lalu ubah halaman komikmu menjadi adegan hidup.</p></div>
          <router-link to="/upload" class="btn-primary shrink-0">＋ Buat proyek</router-link>
        </div>
      </header>

      <p v-if="error" class="mb-5 border-2 border-[#f04435] bg-white p-4 text-sm text-[#b52c22]">{{ error }}</p>
      <div class="mb-4 flex items-center justify-between"><h2 class="comic-heading text-xl font-bold">Rak cerita</h2><span class="comic-label text-[10px] uppercase tracking-wider text-[#777168]">{{ projects.length }} PROJECT{{ projects.length === 1 ? '' : 'S' }}</span></div>

      <div v-if="loading" class="surface grid min-h-48 place-items-center comic-label text-xs uppercase tracking-widest text-[#777168]">Memuat cerita...</div>
      <div v-else-if="projects.length === 0" class="surface relative overflow-hidden p-8 sm:p-12">
        <div class="absolute right-8 top-5 rotate-6 border-2 border-[#171717] bg-[#f6c84a] px-3 py-1 comic-label text-[10px] font-bold uppercase">Issue #001</div>
        <p class="eyebrow">HALAMAN PERTAMA</p><h2 class="comic-heading mt-3 text-3xl font-bold">Meja gambarmu masih kosong.</h2><p class="mt-2 max-w-md text-sm text-[#777168]">Mulai dari satu halaman komik. Kami bantu mengubahnya menjadi rangkaian adegan bergerak.</p><router-link to="/upload" class="btn-primary mt-6">Mulai cerita ↗</router-link>
      </div>
      <div v-else class="grid gap-5 md:grid-cols-2 xl:grid-cols-3">
        <article v-for="(project, index) in projects" :key="project.id" class="surface group overflow-hidden transition hover:-translate-y-1">
          <div class="relative flex aspect-[16/8] items-end overflow-hidden border-b-2 border-[#171717] bg-[#e8e1d1] p-4" :class="index % 3 === 1 ? 'bg-[#c9d9d2]' : index % 3 === 2 ? 'bg-[#e4c5b6]' : ''">
            <div class="halftone absolute inset-0 opacity-50"></div><span class="comic-heading relative border-2 border-[#171717] bg-[#fffdf7] px-3 py-1 text-2xl font-bold">{{ String(index + 1).padStart(2, '0') }}</span><span class="status-pill absolute right-3 top-3">{{ project.status }}</span><span class="comic-label absolute bottom-4 right-4 text-[9px] uppercase tracking-widest">STORY BOARD</span>
          </div>
          <div class="p-5"><div class="flex items-start justify-between gap-3"><div class="min-w-0"><p class="eyebrow">PROJECT {{ String(index + 1).padStart(3, '0') }}</p><router-link :to="`/projects/${project.id}`" class="comic-heading mt-2 block truncate text-xl font-bold group-hover:text-[#f04435]">{{ project.title }}</router-link><p class="mt-1 text-xs text-[#777168]">Storyboard komik · ruang kerja</p></div><router-link :to="`/projects/${project.id}`" class="grid h-9 w-9 shrink-0 place-items-center border-2 border-[#171717] bg-[#f6c84a] text-lg font-bold">↗</router-link></div><router-link :to="`/projects/${project.id}`" class="comic-label mt-5 block border-t border-[#171717]/15 pt-3 text-[10px] uppercase tracking-widest text-[#777168]">Buka storyboard <span class="float-right">→</span></router-link></div>
        </article>
      </div>
    </div>
  </main>
</template>
