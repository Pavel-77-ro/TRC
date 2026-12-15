<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
const video = ref(null);
const playing = ref(false);
const muted = ref(true);
const preference = window.matchMedia('(prefers-reduced-motion: reduce)');
function syncPreference() {
  if (preference.matches) video.value?.pause();
  else video.value?.play().catch(() => {});
}
function toggle() {
  if (video.value.paused) video.value.play().catch(() => {});
  else video.value.pause();
}
onMounted(() => {
  preference.addEventListener('change', syncPreference);
  syncPreference();
});
onUnmounted(() => preference?.removeEventListener('change', syncPreference));
</script>
<template>
  <video
    ref="video"
    class="trc-hero-video"
    :muted="muted"
    :autoplay="!preference.matches"
    loop
    playsinline
    :preload="preference.matches ? 'none' : 'auto'"
    poster="/design/hero-poster.webp"
    aria-hidden="true"
    @play="playing = true"
    @pause="playing = false"
    @volumechange="muted = $event.target.muted"
  >
    <source src="/design/hero.mp4?v=trc2026" type="video/mp4" />
  </video>
  <div class="trc-hero-shade" aria-hidden="true"></div>
  <div class="trc-video-controls" role="group" aria-label="Controale video și navigare">
    <button
      class="trc-video-control"
      type="button"
      @click="toggle"
      :aria-label="playing ? 'Pauză video' : 'Redă video'"
    >
      <i :class="playing ? 'fas fa-pause' : 'fas fa-play'" aria-hidden="true"></i>
    </button>
    <button
      class="trc-video-control"
      type="button"
      @click="muted = !muted"
      :aria-label="muted ? 'Activează sunetul' : 'Oprește sunetul'"
      :title="muted ? 'Activează sunetul' : 'Oprește sunetul'"
    >
      <i :class="muted ? 'fas fa-volume-xmark' : 'fas fa-volume-high'" aria-hidden="true"></i>
    </button>
    <a class="trc-scroll" href="#kit" aria-label="Descoperă competiția">
      <img src="/design/scroll.svg" alt="" />
    </a>
  </div>
</template>
