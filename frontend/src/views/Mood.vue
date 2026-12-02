<script setup lang="ts">
// ============================================================
// 15b 心绪时间线（phase9-plan §5 D43）：
//   · 当前 = GET /api/person/state 的 mind（mood 数值轴 + 心绪文本 +
//     preoccupations 挂心事）；数值可视化用 --warm（§1 唯一暖色豁免位）
//   · 历史 = GET /api/person/cards 的 mood 字段按日期倒序（卡片即每天的
//     巩固产物，mood 是她当天的心绪一句话）
// ============================================================
import { computed, onMounted, ref } from 'vue'
import { fetchCards, fetchPersonState } from '../lib/api'
import { fmtTime } from '../lib/format'
import type { MemoryCard, MindState } from '../lib/types'

const mind = ref<MindState | null>(null)
const cards = ref<MemoryCard[]>([])
const loading = ref(false)
const loadError = ref('')

async function load(): Promise<void> {
  loading.value = true
  loadError.value = ''
  try {
    const [state, cardData] = await Promise.all([fetchPersonState(), fetchCards()])
    mind.value = state.mind ?? null
    cards.value = cardData.cards   // /api/person/cards 已按日期倒序（routes.js）
  } catch (e) {
    loadError.value = e instanceof Error ? e.message : String(e)
  } finally {
    loading.value = false
  }
}

// ---- （2026-11-21 数值清理）valence/arousal/energy 数值条已移除——
// 数值轴不进提示词即丢弃（所有者裁定），本页只呈现文字：心绪一句话、挂心事、历史时间线。

const moodText = computed(() => mind.value?.mood?.text?.trim() || '')

const preoccupations = computed(() => {
  const list = Array.isArray(mind.value?.preoccupations) ? [...mind.value!.preoccupations!] : []
  list.sort((a, b) => (a.at ?? 0) - (b.at ?? 0))
  return list
})

/** 心事还剩多久过期（72h TTL）；<1h 显示分钟 */
function remaining(expiresAt?: number): string {
  if (!Number.isFinite(Number(expiresAt))) return ''
  const ms = Number(expiresAt) - Date.now()
  if (ms <= 0) return '即将淡去'
  const h = ms / 3600_000
  return h >= 1 ? `还有 ${Math.floor(h)} 小时` : `还有 ${Math.max(1, Math.floor(ms / 60_000))} 分钟`
}

/** 历史时间线：有 mood 文本的卡（日期倒序已由后端保证，这里防御性再排一次） */
const moodTimeline = computed(() => {
  const list = cards.value.filter((c) => typeof c.mood === 'string' && c.mood.trim())
  list.sort((a, b) => String(b.date ?? '').localeCompare(String(a.date ?? '')))
  return list
})

onMounted(() => { void load() })
</script>

<template>
  <div class="mood-page">
    <div class="page-head">
      <p class="head-note" :class="{ err: loadError }">
        <template v-if="loadError">加载失败：{{ loadError }}</template>
        <template v-else-if="loading">读取中…</template>
        <template v-else>此刻 · 更新于 {{ fmtTime(mind?.mood?.updatedAt) }}</template>
      </p>
      <button class="btn" :disabled="loading" @click="load">刷新</button>
    </div>

    <!-- 此刻：编辑式引言主卡 -->
    <section class="card hero-card">
      <div class="hero-meta">
        <span class="hero-eyebrow"><i class="hero-dot" aria-hidden="true"></i> 此刻心境</span>
        <span class="hero-time">{{ fmtTime(mind?.mood?.updatedAt) }}</span>
      </div>
      <blockquote class="mood-quote">
        <span class="quote-mark open" aria-hidden="true">“</span>
        <p class="mood-now">
          <template v-if="moodText">{{ moodText }}</template>
          <span v-else class="empty">还没有心绪一句话</span>
        </p>
        <span class="quote-mark close" aria-hidden="true">”</span>
      </blockquote>
    </section>

    <!-- 挂心事：双列柔和便笺卡片 -->
    <section class="section-wrap">
      <div class="section-head">
        <h2 class="section-title-clean">挂心事 · {{ preoccupations.length }} 项惦念</h2>
        <span class="section-sub">随时间轻淡消散</span>
      </div>
      <ul v-if="preoccupations.length" class="worries-grid">
        <li v-for="p in preoccupations" :key="p.id ?? p.text" class="card worry-card">
          <div class="worry-top">
            <span class="badge">{{ p.source || 'mind' }}</span>
            <span class="worry-ttl">{{ remaining(p.expiresAt) }}</span>
          </div>
          <p class="worry-text">{{ p.text }}</p>
        </li>
      </ul>
      <div v-else class="card empty-card">
        <p class="empty">此刻心间清朗，没有挂着的事</p>
      </div>
    </section>

    <!-- 历史：卡片 mood 按日期倒序的纵向时间线 -->
    <section class="section-wrap">
      <div class="section-head">
        <h2 class="section-title-clean">心绪时间线 · 记忆卡里的每一天</h2>
        <span class="section-sub">按日期倒序</span>
      </div>
      <ul v-if="moodTimeline.length" class="timeline">
        <li v-for="c in moodTimeline" :key="c.date" class="tl-item">
          <span class="tl-node" aria-hidden="true"></span>
          <div class="card tl-card">
            <div class="tl-top">
              <span class="tl-date">{{ c.date }}</span>
              <span v-if="c.salience != null" class="badge">显著度 {{ c.salience }}</span>
            </div>
            <p class="tl-mood">“{{ c.mood }}”</p>
          </div>
        </li>
      </ul>
      <div v-else class="card empty-card">
        <p class="empty">还没有带心绪记录的记忆卡</p>
      </div>
    </section>
  </div>
</template>

<style scoped>
.mood-page {
  max-width: 1040px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}

.page-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-2);
}

.head-note {
  margin: 0;
  color: var(--ink-2);
  font-size: 12.5px;
}

.head-note.err {
  color: var(--accent);
}

/* 此刻主卡 */
.hero-card {
  position: relative;
  overflow: hidden;
  padding: 26px 28px 28px;
}

.hero-card::before {
  content: "";
  position: absolute;
  inset: 0;
  background: var(--lamp);
  pointer-events: none;
}

.hero-card > * {
  position: relative;
}

.hero-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 14px;
}

.hero-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  font-size: 12px;
  color: var(--warm);
  font-weight: 500;
}

.hero-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--warm);
}

.hero-time {
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--mist-3);
}

.mood-quote {
  position: relative;
  margin: 0;
  padding: 6px 18px;
}

.quote-mark {
  font-family: var(--font-serif);
  font-size: 36px;
  line-height: 1;
  color: color-mix(in srgb, var(--warm) 35%, transparent);
  user-select: none;
}

.quote-mark.open {
  position: absolute;
  left: -4px;
  top: -4px;
}

.quote-mark.close {
  display: block;
  text-align: right;
  margin-top: -6px;
}

.mood-now {
  margin: 0;
  font-family: var(--font-serif);
  font-size: 21px;
  line-height: 1.85;
  color: var(--ink-strong);
}

.section-wrap {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.section-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  padding: 0 2px;
}

.section-title-clean {
  margin: 0;
  font-family: var(--font-serif);
  font-size: 17px;
  font-weight: 600;
  color: var(--ink-strong);
  letter-spacing: 0.04em;
}

.section-sub {
  font-size: 11.5px;
  color: var(--mist-3);
}

/* 挂心事双列便笺 */
.worries-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 12px;
}

.worry-card {
  padding: 16px 18px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.worry-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.worry-ttl {
  padding: 2px 9px;
  border-radius: 999px;
  background: var(--card-soft);
  border: 1px solid var(--line);
  color: var(--ink-2);
  font-size: 11px;
  font-family: var(--font-mono);
}

.worry-text {
  margin: 0;
  font-family: var(--font-serif);
  font-size: 15px;
  line-height: 1.75;
  color: var(--ink);
}

/* 纵向时间线 */
.timeline {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding-left: 22px;
}

.timeline::before {
  content: "";
  position: absolute;
  left: 6px;
  top: 14px;
  bottom: 14px;
  width: 1px;
  background: var(--line-strong);
}

.tl-item {
  position: relative;
}

.tl-node {
  position: absolute;
  left: -20px;
  top: 18px;
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: var(--accent);
  border: 2px solid var(--paper);
}

.tl-card {
  padding: 15px 18px;
}

.tl-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin-bottom: 6px;
}

.tl-date {
  color: var(--warm);
  font-family: var(--font-mono);
  font-size: 12px;
  font-weight: 500;
}

.tl-mood {
  margin: 0;
  font-family: var(--font-serif);
  font-size: 15px;
  line-height: 1.8;
  color: var(--ink);
}

.empty-card {
  padding: 18px 20px;
}

.empty {
  margin: 0;
  color: var(--mist-3);
  font-size: 13px;
}
</style>
