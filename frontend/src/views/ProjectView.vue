<script setup>
import { computed, onMounted, ref } from 'vue'
import { useRoute } from 'vue-router'
import { api } from '../api/client'
import { useAuthStore } from '../stores/auth'
import JobTracker from '../components/JobTracker.vue'
import UploadForm from '../components/UploadForm.vue'

const route = useRoute()
const auth = useAuthStore()
const projectId = route.params.id

const project = ref(null)
const panels = ref([])
const imageUrls = ref({})
const latestJobByPanel = ref(new Map())
const loading = ref(true)
const error = ref('')
const selected = ref(new Set())
const rendering = ref(false)
const bulkPrompt = ref('')
const applyingPrompt = ref(false)
const promptNotice = ref('')

const allSelected = computed(() => {
  return panels.value.length > 0 && panels.value.every((p) => selected.value.has(p.id))
})

function toggle(panelId) {
  const next = new Set(selected.value)
  if (next.has(panelId)) next.delete(panelId)
  else next.add(panelId)
  selected.value = next
}

function toggleAll() {
  if (allSelected.value) {
    selected.value = new Set()
  } else {
    selected.value = new Set(panels.value.map((p) => p.id))
  }
}

async function load() {
  loading.value = true
  error.value = ''
  try {
    const [proj, panelList, jobList] = await Promise.all([
      api(`/projects/${projectId}`),
      api(`/panels?project_id=${projectId}`),
      api(`/jobs?project_id=${projectId}`),
    ])
    project.value = proj
    panels.value = panelList
    resolveImageUrls(panelList)
    const latest = new Map()
    for (const job of jobList) {
      if (!latest.has(job.panel_id)) latest.set(job.panel_id, job)
    }
    latestJobByPanel.value = latest
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

function onUploaded() {
  load()
}

function imageSrc(panel) {
  return imageUrls.value[panel.id] || panel.image_url
}

async function resolveImageUrls(list) {
  const entries = await Promise.all(
    list.map(async (panel) => {
      const key = panel.image_url || ''
      if (/^https?:\/\//i.test(key) || /^blob:/i.test(key) || /^data:/i.test(key)) {
        return [panel.id, key]
      }
      try {
        const data = await api(`/uploads/download-url?key=${encodeURIComponent(key)}`)
        return [panel.id, data.url]
      } catch {
        return [panel.id, key]
      }
    }),
  )
  imageUrls.value = Object.fromEntries(entries)
}

async function applyPromptToAll() {
  if (!bulkPrompt.value || applyingPrompt.value || panels.value.length === 0) return
  applyingPrompt.value = true
  promptNotice.value = ''
  try {
    const results = await Promise.allSettled(
      panels.value.map((panel) =>
        api(`/panels/${panel.id}`, { method: 'PATCH', body: { motion_prompt: bulkPrompt.value } }),
      ),
    )
    let ok = 0
    results.forEach((res, i) => {
      if (res.status === 'fulfilled') {
        ok += 1
        panels.value[i].motion_prompt = res.value.motion_prompt
      }
    })
    const failed = results.length - ok
    promptNotice.value =
      failed === 0
        ? `Prompt diterapkan ke ${ok} panel`
        : `Berhasil ${ok} panel, gagal ${failed} panel â€” coba lagi untuk yang gagal`
  } catch (err) {
    promptNotice.value = err.message
  } finally {
    applyingPrompt.value = false
  }
}

async function renderSelected() {  const panelIds = panels.value.filter((p) => selected.value.has(p.id)).map((p) => p.id)
  if (panelIds.length === 0 || rendering.value) return
  rendering.value = true
  error.value = ''
  try {
    const data = await api('/generations/render', {
      method: 'POST',
      body: { panel_ids: panelIds },
    })
    if (data.credits_remaining != null && auth.user) {
      auth.user = { ...auth.user, credits: data.credits_remaining }
    }
    selected.value = new Set()
    await load()
  } catch (err) {
    error.value = err.message
  } finally {
    rendering.value = false
  }
}

onMounted(load)
</script>

<template>
  <main class="app-shell">
    <div v-if="loading" class="comic-label text-xs uppercase tracking-widest text-[#777168]">Membuka storyboard...</div>

    <div v-else-if="error" class="text-red-500">{{ error }}</div>

    <div v-else-if="project" class="mx-auto max-w-5xl">
      <div class="mb-7 flex flex-col gap-4 border-b-2 border-[#171717] pb-5 sm:flex-row sm:items-end sm:justify-between">
        <div>
          <router-link to="/" class="comic-label text-[10px] font-medium uppercase tracking-widest text-[#f04435]">â† Kembali ke rak cerita</router-link>
          <p class="eyebrow mt-4">STORYBOARD / ISSUE {{ String(panels.length || 1).padStart(3, '0') }}</p>
          <h1 class="comic-heading mt-1 text-4xl font-bold tracking-[-.04em]">{{ project.title }}</h1>
          <p class="mt-1 text-sm text-[#777168]">Atur urutan panel dan arahkan gerak untuk setiap adegan.</p>
        </div>
        <button
          class="btn-primary"
          :disabled="rendering || selected.size === 0"
          @click="renderSelected"
        >
          {{ rendering ? 'Merender...' : `â–¶ Render ${selected.size} panel` }}
        </button>
      </div>

      <div class="grid gap-6 lg:grid-cols-[.85fr_1.5fr]">
        <aside class="lg:order-2">
          <UploadForm
            :project-id="projectId"
            :next-order="panels.length"
            @uploaded="onUploaded"
          />
        </aside>

        <section class="lg:order-1">
          <div class="mb-3 flex items-center justify-between border-b-2 border-[#171717] pb-3">
            <div><p class="eyebrow">SEQUENCE</p><h2 class="comic-heading text-xl font-bold">Urutan panel <span class="text-[#777168]">({{ panels.length }})</span></h2></div>
            <button
              v-if="panels.length"
              class="comic-label text-[10px] font-medium uppercase tracking-wider text-[#f04435] hover:underline"
              @click="toggleAll"
            >
              {{ allSelected ? 'Deselect all' : 'Select all' }}
            </button>
          </div>

            <p v-if="panels.length === 0" class="surface p-5 text-sm text-[#777168]">
            Belum ada panel. Tambahkan gambar komik melalui meja impor di sebelah.
          </p>

          <div v-if="panels.length" class="surface mb-4 p-4">
            <label class="comic-heading block text-sm font-bold" for="bulk-prompt">Arah gerak untuk semua panel</label>
            <p class="mt-1 text-xs text-[#777168]">Tulis arahan kamera dan suasana, lalu terapkan ke {{ panels.length }} panel.</p>
            <div class="mt-2 flex gap-2">
              <input
                id="bulk-prompt"
                v-model="bulkPrompt"
                type="text"
                placeholder="e.g. camera slowly zooms in"
                class="field flex-1"
              />
              <button
                class="btn-secondary shrink-0 text-xs"
                :disabled="!bulkPrompt || applyingPrompt"
                @click="applyPromptToAll"
              >
                {{ applyingPrompt ? 'Menerapkan...' : 'Terapkan' }}
              </button>
            </div>
            <p v-if="promptNotice" class="mt-2 text-xs text-green-500">{{ promptNotice }}</p>
          </div>

          <div class="grid gap-4 sm:grid-cols-2">
            <div
              v-for="panel in panels"
              :key="panel.id"
              class="surface overflow-hidden p-0"
            >
              <div class="relative">
              <div class="absolute left-3 top-3 z-10 flex items-center gap-2 border-2 border-[#171717] bg-[#fffdf7] px-2 py-1 comic-label text-[10px] font-bold"><input
                  type="checkbox"
                  class="h-3.5 w-3.5 accent-[#f04435]"
                  :checked="selected.has(panel.id)"
                  @change="toggle(panel.id)"
                />{{ String(panel.panel_order + 1).padStart(2, '0') }}</div>
                <img
                  :src="imageSrc(panel)"
                  :alt="`Panel ${panel.panel_order + 1}`"
                  loading="lazy"
                  class="panel-frame aspect-[4/3] w-full border-x-0 border-t-0 object-cover shadow-none"
                />
                <div class="p-4">
                  <p class="comic-label text-[9px] uppercase tracking-widest text-[#f04435]">FRAME {{ String(panel.panel_order + 1).padStart(3, '0') }}</p>
                  <p v-if="panel.motion_prompt" class="mt-2 line-clamp-2 text-xs leading-5 text-[#777168]">{{ panel.motion_prompt }}</p>
                  <p v-else class="mt-2 text-xs italic text-[#aaa49a]">Belum ada arahan gerak</p>
                  <div v-if="latestJobByPanel.has(panel.id)" class="mt-4 border-t border-[#171717]/15 pt-3">
                    <JobTracker
                      :job-id="latestJobByPanel.get(panel.id).id"
                      :panel-image-url="imageSrc(panel)"
                    />
                  </div>
                </div>
                </div>
            </div>
          </div>
        </section>
      </div>
    </div>
  </main>
</template>

