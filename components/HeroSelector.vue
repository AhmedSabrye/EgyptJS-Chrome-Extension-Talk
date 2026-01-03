<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue';
import { onSlideEnter, useIsSlideActive } from '@slidev/client';

type Hero = {
  name: string;
  tagline: string;
  accent: string;
  glow: string;
  gradient: string;
  icon: string;
};

const heroes: Hero[] = [
  {
    name: 'Webpack',
    tagline: 'Configurable powerhouse',
    accent: '#8dd6f9',
    glow: 'rgba(141, 214, 249, 0.45)',
    gradient: 'linear-gradient(140deg, rgba(18, 35, 66, 0.95), rgba(10, 12, 18, 0.95))',
    icon: 'i-logos:webpack',
  },
  {
    name: 'Parcel',
    tagline: 'Zero-config speed',
    accent: '#f4a261',
    glow: 'rgba(244, 162, 97, 0.4)',
    gradient: 'linear-gradient(140deg, rgba(62, 33, 16, 0.95), rgba(12, 12, 14, 0.95))',
    icon: 'i-logos:parcel-icon',
  },
  {
    name: 'Vite',
    tagline: 'Instant dev + HMR',
    accent: '#8b5cf6',
    glow: 'rgba(139, 92, 246, 0.45)',
    gradient: 'linear-gradient(140deg, rgba(34, 26, 74, 0.95), rgba(12, 12, 18, 0.95))',
    icon: 'i-logos:vitejs',
  },
];

const props = withDefaults(
  defineProps<{
    startIndex?: number;
    minIndex?: number;
    maxIndex?: number;
    direction?: 1 | -1;
  }>(),
  {
    startIndex: 0,
    minIndex: 0,
    direction: 1,
  },
);

const minIndex = computed(() => Math.max(0, props.minIndex));
const maxIndex = computed(() =>
  props.maxIndex === undefined
    ? heroes.length - 1
    : Math.min(props.maxIndex, heroes.length - 1),
);

const activeIndex = ref(props.startIndex);
const isActiveSlide = useIsSlideActive();
const canAdvance = computed(() =>
  props.direction === 1
    ? activeIndex.value < maxIndex.value
    : activeIndex.value > minIndex.value,
);

const selectHero = (index: number) => {
  if (index < minIndex.value || index > maxIndex.value) {
    return;
  }
  activeIndex.value = index;
};

const onKeyDown = (event: KeyboardEvent) => {
  if (!isActiveSlide.value) {
    return;
  }

  if (event.key === 'ArrowRight' && canAdvance.value) {
    event.preventDefault();
    event.stopImmediatePropagation();
    activeIndex.value += props.direction;
  }

  if (event.key === 'ArrowLeft') {
    const canReverse = props.direction === 1
      ? activeIndex.value > minIndex.value
      : activeIndex.value < maxIndex.value;
    if (!canReverse) {
      return;
    }
    event.preventDefault();
    event.stopImmediatePropagation();
    activeIndex.value -= props.direction;
  }
};

onSlideEnter(() => {
  activeIndex.value = Math.min(
    Math.max(props.startIndex, minIndex.value),
    maxIndex.value,
  );
});

onMounted(() => {
  window.addEventListener('keydown', onKeyDown, { capture: true });
});

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeyDown, { capture: true });
});
</script>

<template>
  <div class="hero-selector">
    <div class="hero-stage">
      <button
        v-for="(hero, index) in heroes"
        :key="hero.name"
        class="hero-card"
        :class="{ active: index === activeIndex }"
        type="button"
        :aria-pressed="index === activeIndex"
        :style="{ '--accent': hero.accent, '--glow': hero.glow, background: hero.gradient }"
        @click="selectHero(index)"
      >
        <div class="hero-top">
          <span class="hero-chip">Bundler</span>
          <span class="hero-rank" v-if="index === activeIndex">Selected</span>
        </div>
        <div class="hero-icon" :class="hero.icon" />
        <div class="hero-name">{{ hero.name }}</div>
        <div class="hero-tagline">{{ hero.tagline }}</div>
        <div class="hero-bottom">
          <span class="hero-dot" />
          <span class="hero-dot" />
          <span class="hero-dot" />
        </div>
      </button>
    </div>
    <div class="hero-hint">
      Press ←/→ to cycle, or click a hero.
    </div>
  </div>
</template>

<style scoped>
.hero-selector {
  position: relative;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 1.6rem;
  padding: 1.5rem 0.5rem 0.8rem;
  color: #f8fafc;
}

.hero-selector::before {
  content: '';
  position: absolute;
  inset: -30px -40px 40px -40px;
  background:
    radial-gradient(circle at 20% 30%, rgba(255, 255, 255, 0.1), transparent 50%),
    radial-gradient(circle at 80% 20%, rgba(255, 255, 255, 0.08), transparent 55%),
    linear-gradient(180deg, rgba(8, 10, 14, 0.8), transparent 50%);
  filter: blur(6px);
  opacity: 0.9;
  pointer-events: none;
}

.hero-stage {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: flex-end;
  justify-content: center;
  gap: 1.8rem;
}

.hero-card {
  width: clamp(170px, 18vw, 230px);
  height: clamp(260px, 30vw, 340px);
  border-radius: 28px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  padding: 1.4rem 1.3rem;
  background: #111827;
  color: inherit;
  text-align: left;
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  position: relative;
  overflow: hidden;
  cursor: pointer;
  transition:
    transform 260ms cubic-bezier(0.22, 1, 0.36, 1),
    opacity 260ms ease,
    box-shadow 260ms ease,
    filter 260ms ease;
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.45);
}

.hero-card::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(160deg, rgba(255, 255, 255, 0.08), transparent 45%);
  opacity: 0.8;
  pointer-events: none;
}

.hero-card.active {
  transform: translateY(-14px) scale(1.08);
  opacity: 1;
  filter: saturate(1.1);
  z-index: 2;
  box-shadow:
    0 28px 60px rgba(0, 0, 0, 0.6),
    0 0 40px var(--glow),
    0 0 0 1px rgba(255, 255, 255, 0.08);
}

.hero-card:not(.active) {
  transform: translateY(8px) scale(0.93);
  opacity: 0.55;
  filter: saturate(0.65) brightness(0.7);
}

.hero-card:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
}

.hero-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 1;
}

.hero-chip {
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  padding: 0.2rem 0.5rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.08);
}

.hero-rank {
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: var(--accent);
}

.hero-icon {
  font-size: 4.2rem;
  height: 4.2rem;
  width: 4.2rem;
  z-index: 1;
  filter: drop-shadow(0 10px 20px rgba(0, 0, 0, 0.5));
}

.hero-name {
  font-size: 1.3rem;
  font-weight: 700;
  z-index: 1;
}

.hero-tagline {
  font-size: 0.9rem;
  color: rgba(248, 250, 252, 0.7);
  z-index: 1;
}

.hero-bottom {
  display: flex;
  gap: 0.35rem;
  margin-top: auto;
  z-index: 1;
}

.hero-dot {
  height: 0.35rem;
  width: 0.35rem;
  border-radius: 999px;
  background: rgba(248, 250, 252, 0.35);
}

.hero-card.active .hero-dot {
  background: var(--accent);
}

.hero-hint {
  position: relative;
  z-index: 1;
  text-align: center;
  font-size: 0.85rem;
  color: rgba(248, 250, 252, 0.6);
}

@media (max-width: 720px) {
  .hero-stage {
    gap: 1rem;
  }

  .hero-card {
    width: clamp(130px, 26vw, 180px);
    height: clamp(210px, 38vw, 280px);
    padding: 1rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .hero-card {
    transition: none;
  }
}
</style>
