<script setup lang="ts">
import { computed } from 'vue';

const props = defineProps<{
  clicks?: number;
}>();

const heroes = [
  {
    name: 'Webpack',
    title: 'Armored Builder',
    role: 'Bundler Veteran',
    roleTag: 'Heavy Assault',
    tagline: 'Deep control for complex pipelines',
    superMove: 'Modular Precision',
    metrics: [
      { label: 'Career Kills', value: '1406' },
      { label: 'KD Ratio', value: '2.82' },
      { label: 'Best Performance', value: '42 Kills' },
    ],
    bars: [
      { label: 'Damage', value: 88 },
      { label: 'Reload Speed', value: 62 },
      { label: 'Range', value: 70 },
      { label: 'Accuracy', value: 54 },
    ],
    stats: [
      { label: 'Speed', value: '25' },
      { label: 'Attack', value: '60' },
      { label: 'Shield', value: '90' },
    ],
    accent: '#f7b500',
    gradient: 'linear-gradient(135deg, rgba(247, 181, 0, 0.35), rgba(24, 29, 42, 0.9))',
    panel: 'linear-gradient(135deg, rgba(28, 36, 54, 0.94), rgba(10, 14, 24, 0.88))',
    icon: 'i-logos:webpack',
  },
  {
    name: 'Parcel',
    title: 'Speed Runner',
    role: 'Zero Config',
    roleTag: 'Rapid Support',
    tagline: 'Instant builds with minimal setup',
    superMove: 'Auto Resolve',
    metrics: [
      { label: 'Career Kills', value: '920' },
      { label: 'KD Ratio', value: '3.40' },
      { label: 'Best Performance', value: '38 Kills' },
    ],
    bars: [
      { label: 'Damage', value: 60 },
      { label: 'Reload Speed', value: 84 },
      { label: 'Range', value: 58 },
      { label: 'Accuracy', value: 76 },
    ],
    stats: [
      { label: 'Speed', value: '88' },
      { label: 'Attack', value: '40' },
      { label: 'Shield', value: '55' },
    ],
    accent: '#ff8a00',
    gradient: 'linear-gradient(135deg, rgba(255, 138, 0, 0.32), rgba(24, 29, 42, 0.9))',
    panel: 'linear-gradient(135deg, rgba(46, 24, 4, 0.92), rgba(16, 10, 6, 0.86))',
    icon: 'i-logos:parcel-icon',
  },
  {
    name: 'Vite',
    title: 'Lightning Duelist',
    role: 'Instant HMR',
    roleTag: 'Shock Specialist',
    tagline: 'Turbo dev, lean builds',
    superMove: 'ESM Surge',
    metrics: [
      { label: 'Career Kills', value: '1260' },
      { label: 'KD Ratio', value: '3.95' },
      { label: 'Best Performance', value: '48 Kills' },
    ],
    bars: [
      { label: 'Damage', value: 74 },
      { label: 'Reload Speed', value: 78 },
      { label: 'Range', value: 66 },
      { label: 'Accuracy', value: 82 },
    ],
    stats: [
      { label: 'Speed', value: '72' },
      { label: 'Attack', value: '85' },
      { label: 'Shield', value: '40' },
    ],
    accent: '#8b5cf6',
    gradient: 'linear-gradient(135deg, rgba(139, 92, 246, 0.35), rgba(24, 29, 42, 0.9))',
    panel: 'linear-gradient(135deg, rgba(23, 20, 50, 0.95), rgba(10, 16, 32, 0.88))',
    icon: 'i-logos:vitejs',
  },
];

const activeIndex = computed(() => Math.min(props.clicks ?? 0, heroes.length - 1));
const hero = computed(() => heroes[activeIndex.value]);
</script>

<template>
  <div class="build-heroes">
    <div class="hud-top">
      <div class="hud-left">
        <span class="hud-pill">L1</span>
        <span>MAIN MENU</span>
      </div>
      <div class="hud-center">
        <span class="hud-tab">CHARACTER</span>
        <span>Equipment</span>
        <span>Team</span>
        <span>Settings</span>
      </div>
      <div class="hud-right">
        <span class="hud-pill">R1</span>
      </div>
    </div>

    <div class="hero-main" :style="{ background: hero.gradient }">
      <div class="hero-image">
        <div class="hero-badge">Change Appearance</div>
        <div class="hero-icon" :class="hero.icon" />
      </div>
      <div class="hero-name">{{ hero.name }}</div>
      <div class="hero-stats">
        <div v-for="stat in hero.stats" :key="stat.label" class="stat">
          <div class="stat-value">{{ stat.value }}</div>
          <div class="stat-label">{{ stat.label }}</div>
        </div>
      </div>
      <div class="hero-footer">
        <span class="hint">Prev</span>
        <span class="hint">Next</span>
      </div>
    </div>

    <div class="hero-panel" :style="{ background: hero.panel }">
      <div class="panel-header">
        <span class="panel-chip">Build Hero</span>
        <span class="panel-chip">Level 26</span>
      </div>
      <h2>{{ hero.title }}</h2>
      <div class="panel-sub">Level 26 | {{ hero.roleTag }}</div>
      <div class="panel-divider" :style="{ background: hero.accent }" />
      <div class="panel-callout">
        <div class="callout-tag">Super Move</div>
        <div class="callout-value">{{ hero.superMove }}</div>
      </div>
      <div class="panel-metrics">
        <div class="metric" v-for="metric in hero.metrics" :key="metric.label">
          <div class="metric-value">{{ metric.value }}</div>
          <div class="metric-label">{{ metric.label }}</div>
        </div>
      </div>
      <div class="panel-bars">
        <div class="panel-bar-row" v-for="bar in hero.bars" :key="bar.label">
          <div class="panel-bar-label">{{ bar.label }}</div>
          <div class="panel-bar-track">
            <span :style="{ width: `${bar.value}%`, background: hero.accent }" />
          </div>
        </div>
      </div>
    </div>
    <div class="hero-strip">
      <div
        v-for="(entry, index) in heroes"
        :key="entry.name"
        class="hero-thumb"
        :class="{ active: index === activeIndex }"
      >
        <div class="thumb-icon" :class="entry.icon" />
        <div class="thumb-label">{{ entry.name }}</div>
      </div>
      <div class="hero-thumb lock">
        <div class="thumb-icon lock-icon" />
        <div class="thumb-label">Locked</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.build-heroes {
  display: grid;
  gap: 1.4rem;
  grid-template-columns: 1.05fr 1fr !important;
  grid-template-rows: auto 1fr auto;
  align-items: stretch;
  position: relative;
}

.build-heroes::before {
  content: '';
  position: absolute;
  inset: -40px -20px 80px -20px;
  background:
    radial-gradient(circle at 20% 20%, rgba(255, 255, 255, 0.08), transparent 45%),
    radial-gradient(circle at 75% 35%, rgba(255, 255, 255, 0.06), transparent 40%),
    linear-gradient(180deg, rgba(0, 0, 0, 0.4), transparent 40%);
  filter: blur(8px);
  z-index: 0;
}

.build-heroes > * {
  position: relative;
  z-index: 1;
}

.hud-top {
  grid-column: 1 / -1;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.65rem;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: rgba(226, 232, 240, 0.6);
}

.hud-center {
  display: flex;
  gap: 1.4rem;
  font-size: 0.6rem;
}

.hud-tab {
  color: #f8fafc;
}

.hud-pill {
  background: rgba(255, 255, 255, 0.15);
  border-radius: 8px;
  padding: 0.2rem 0.45rem;
  margin-right: 0.5rem;
}

.hero-main {
  grid-column: 1;
  grid-row: 2;
  border-radius: 24px;
  padding: 1.5rem;
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: 0 20px 70px rgba(0, 0, 0, 0.4);
  position: relative;
  overflow: hidden;
  min-height: 360px;
}

.hero-icon {
  width: 84px;
  height: 84px;
  border-radius: 22px;
  background: rgba(0, 0, 0, 0.28);
  display: grid;
  place-items: center;
  font-size: 48px;
}

.hero-name {
  margin-top: 1rem;
  font-size: 2.1rem;
  font-weight: 700;
  color: #f8fafc;
}

.hero-image {
  height: 180px;
  border-radius: 20px;
  background:
    radial-gradient(circle at 30% 35%, rgba(255, 255, 255, 0.16), transparent 50%),
    linear-gradient(140deg, rgba(15, 23, 42, 0.5), rgba(15, 23, 42, 0.85));
  border: 1px solid rgba(255, 255, 255, 0.1);
  position: relative;
  display: flex;
  align-items: flex-start;
  padding: 1rem;
  overflow: hidden;
}

.hero-image::after {
  content: '';
  position: absolute;
  inset: -40% -10% auto auto;
  width: 260px;
  height: 260px;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.12), transparent 60%);
  opacity: 0.7;
}

.hero-badge {
  background: rgba(0, 0, 0, 0.45);
  border-radius: 12px;
  padding: 0.35rem 0.6rem;
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.14em;
  color: rgba(226, 232, 240, 0.7);
  margin-right: auto;
}

.hero-icon {
  position: absolute;
  right: 1.2rem;
  top: 1.2rem;
}

.hero-stats {
  margin-top: 1.4rem;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}

.stat {
  background: rgba(15, 23, 42, 0.65);
  border-radius: 16px;
  padding: 0.75rem 0.9rem;
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.stat-value {
  font-size: 1.3rem;
  font-weight: 700;
  color: #f8fafc;
}

.stat-label {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: rgba(226, 232, 240, 0.7);
}

.hero-footer {
  position: absolute;
  bottom: 1rem;
  left: 1.5rem;
  right: 1.5rem;
  display: flex;
  justify-content: space-between;
  color: rgba(226, 232, 240, 0.6);
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.12em;
}

.hero-panel {
  grid-column: 2;
  grid-row: 2;
  border-radius: 24px;
  padding: 1.4rem;
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: 0 20px 70px rgba(0, 0, 0, 0.45);
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: rgba(226, 232, 240, 0.6);
}

.panel-chip {
  background: rgba(15, 23, 42, 0.55);
  padding: 0.35rem 0.65rem;
  border-radius: 999px;
}

.hero-panel h2 {
  font-size: 2rem;
  margin: 0;
  color: #f8fafc;
}

.panel-sub {
  font-size: 1rem;
  color: rgba(226, 232, 240, 0.7);
}

.panel-divider {
  height: 4px;
  border-radius: 999px;
}

.panel-callout {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  padding: 0.6rem 0.8rem;
  border-radius: 14px;
  background: rgba(15, 23, 42, 0.6);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.callout-tag {
  font-size: 0.65rem;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: rgba(226, 232, 240, 0.6);
}

.callout-value {
  font-size: 1rem;
  font-weight: 600;
  color: #f8fafc;
}

.panel-metrics {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.75rem 1rem;
  padding-top: 0.4rem;
}

.metric {
  display: grid;
  gap: 0.2rem;
}

.metric-value {
  font-size: 1.3rem;
  font-weight: 700;
  color: #f8fafc;
}

.metric-label {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: rgba(226, 232, 240, 0.6);
}

.panel-bars {
  margin-top: auto;
  display: grid;
  gap: 0.65rem;
}

.panel-bar-row {
  display: grid;
  gap: 0.25rem;
}

.panel-bar-label {
  font-size: 0.65rem;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: rgba(226, 232, 240, 0.55);
}

.panel-bar-track {
  height: 6px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.08);
  overflow: hidden;
}

.panel-bar-track span {
  display: block;
  height: 100%;
  border-radius: 999px;
}

.hero-strip {
  grid-column: 1 / -1;
  grid-row: 3;
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 0.7rem;
  margin-top: 0.2rem;
}

.hero-thumb {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.6rem 0.8rem;
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  background: rgba(15, 23, 42, 0.55);
  color: rgba(226, 232, 240, 0.65);
}

.hero-thumb.active {
  border-color: rgba(255, 255, 255, 0.25);
  color: #f8fafc;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
}

.hero-thumb.lock {
  opacity: 0.6;
  justify-content: center;
}

.lock-icon {
  width: 26px;
  height: 26px;
  border: 2px solid rgba(226, 232, 240, 0.6);
  border-radius: 999px;
  position: relative;
}

.lock-icon::before {
  content: '';
  position: absolute;
  top: -10px;
  left: 50%;
  width: 14px;
  height: 10px;
  border: 2px solid rgba(226, 232, 240, 0.6);
  border-bottom: 0;
  border-radius: 8px 8px 0 0;
  transform: translateX(-50%);
}

.thumb-icon {
  width: 30px;
  height: 30px;
}

.thumb-label {
  font-size: 0.95rem;
  font-weight: 600;
}

@media (max-width: 900px) {
  .build-heroes {
    grid-template-columns: 1fr;
  }

  .hero-panel {
    order: 2;
  }
}
</style>
