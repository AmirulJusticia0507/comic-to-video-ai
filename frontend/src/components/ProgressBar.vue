<script setup>
import { computed } from 'vue'

const props = defineProps({
  progress: { type: Number, default: 0 },
  status: { type: String, default: 'PENDING' },
})

const clamped = computed(() => Math.min(100, Math.max(0, props.progress)))

const barColor = computed(() => {
  if (props.status === 'FAILED') return 'bg-[#f04435]'
  if (props.status === 'COMPLETED') return 'bg-[#4e8061]'
  return 'bg-[#f6c84a]'
})

const label = computed(() => {
  if (props.status === 'FAILED') return 'Failed'
  if (props.status === 'COMPLETED') return 'Completed'
  if (props.status === 'PROCESSING') return `${clamped.value}%`
  return 'Pending'
})
</script>

<template>
  <div class="w-full">
    <div class="mb-1 flex items-center justify-between text-xs">
      <span class="comic-label text-[9px] font-medium uppercase tracking-widest text-[#777168]">{{ status }}</span>
      <span class="comic-label text-[9px] text-[#777168]">{{ label }}</span>
    </div>
    <div class="h-2 w-full overflow-hidden border border-[#171717] bg-[#e3ded2]">
      <div
        class="h-full rounded-full transition-all duration-300"
        :class="barColor"
        :style="{ width: `${clamped}%` }"
      ></div>
    </div>
  </div>
</template>
