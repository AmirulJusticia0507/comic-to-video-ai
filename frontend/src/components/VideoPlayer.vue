<script setup>
defineProps({
  src: { type: String, required: true },
  poster: { type: String, default: '' },
})
</script>

<template>
  <video
    :src="src"
    :poster="poster || undefined"
    controls
    playsinline
    class="w-full border-2 border-[#171717] bg-black shadow-[3px_3px_0_#171717]"
  ></video>
</template>
