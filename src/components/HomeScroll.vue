<script setup>
import { onMounted, onUnmounted, ref } from 'vue';

const showTop = ref(false);
let observer;
let frame;
const interrupts = ['wheel', 'touchstart', 'pointerdown', 'keydown'];

function cancelScroll() {
  cancelAnimationFrame(frame);
  interrupts.forEach((event) => window.removeEventListener(event, cancelScroll));
}

function goTo(id) {
  cancelScroll();
  const target = document.getElementById(id);
  const start = window.scrollY;
  const distance = target.getBoundingClientRect().top;
  const started = performance.now();
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  function step() {
    const t = reduced ? 1 : Math.min(1, (performance.now() - started) / 600);
    const eased = t < 0.5 ? 4 * t ** 3 : 1 - 4 * (1 - t) ** 3;
    window.scrollTo({ top: start + distance * eased, behavior: 'instant' });
    if (t < 1) {
      frame = requestAnimationFrame(step);
    } else {
      cancelScroll();
      target.focus({ preventScroll: true });
    }
  }

  interrupts.forEach((event) => window.addEventListener(event, cancelScroll, { passive: true }));
  step();
}

onMounted(() => {
  observer = new IntersectionObserver(
    ([entry]) => {
      showTop.value = !entry.isIntersecting;
    },
    { rootMargin: '-1px 0px 0px' }
  );
  observer.observe(document.getElementById('hero'));
});
onUnmounted(() => {
  observer.disconnect();
  cancelScroll();
});
</script>

<template>
  <span class="trc-scroll-line" aria-hidden="true"></span>
  <a
    class="trc-scroll"
    href="#kit"
    aria-label="Mergi la Kit Participare"
    @click.prevent="goTo('kit')"
  ></a>
  <button
    v-if="showTop"
    type="button"
    class="trc-back-top"
    aria-label="Înapoi sus"
    @click="goTo('hero')"
  >
    <img src="/design/back-to-top.svg" width="16" height="16" alt="" />
  </button>
</template>

<style scoped>
.trc-scroll {
  position: absolute;
  z-index: 2;
  right: var(--hero-inset);
  bottom: 48px;
  width: 24px;
  height: 40px;
  border-radius: 100px;
  background: url('/design/scroll-outline.svg') center no-repeat;
}
.trc-scroll-line,
.trc-scroll::after {
  content: '';
  position: absolute;
  width: 1px;
  border-radius: 100px;
}
.trc-scroll-line {
  right: calc(var(--hero-inset) + 11.5px);
  top: 196px;
  height: 320px;
  background: var(--trc-paper);
  pointer-events: none;
}
.trc-scroll::after {
  left: 11.5px;
  top: 12px;
  height: 2px;
  background: white;
  animation: wheel 2.4s cubic-bezier(0.65, 0, 0.35, 1) infinite;
}

/* Three Figma states, each held for 400 ms and animated for 400 ms. */
@keyframes wheel {
  0%,
  16.6667%,
  100% {
    top: 12px;
    height: 2px;
  }
  33.3333%,
  50% {
    top: 12px;
    height: 16px;
  }
  66.6667%,
  83.3333% {
    top: 26px;
    height: 2px;
  }
}

.trc-back-top {
  position: fixed;
  z-index: 30;
  right: 40px;
  bottom: 40px;
  display: grid;
  place-items: center;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: rgb(29 23 20 / 64%);
  backdrop-filter: blur(16px);
  box-shadow: 0 4px 16px rgb(29 23 20 / 20%);
  transition: background-color 150ms cubic-bezier(0.33, 1, 0.68, 1);
}
.trc-back-top:hover {
  background: rgb(29 23 20 / 80%);
}
.trc-back-top:active {
  background: rgb(29 23 20 / 88%);
}
@media (max-width: 800px) {
  .trc-scroll,
  .trc-scroll-line {
    display: none;
  }
  .trc-back-top {
    right: 20px;
    bottom: 20px;
  }
}
</style>
