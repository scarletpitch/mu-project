<template>
  <MobileAppShell>
    <div class="daily-tarot">

      <!-- ── Brand Header ──────────────────────────────── -->
      <header class="brand-header">
        <div class="brand-header__top-ornament">
          <span class="brand-header__orn-line"></span>
          <span class="brand-header__orn-diamond">✦</span>
          <span class="brand-header__orn-line"></span>
        </div>
        <p class="brand-header__name">MADAME MŪ</p>
        <div class="brand-header__divider">
          <span class="brand-header__divider-line"></span>
          <span class="brand-header__divider-text">Daily Tarot Reading</span>
          <span class="brand-header__divider-line"></span>
        </div>
      </header>

      <!-- ── Title Section ─────────────────────────────── -->
      <section class="title-section">
        <h1 class="title-section__main">ดูไพ่แบบรายวัน</h1>
        <p class="title-section__sub">เปิดพลังงานและคำแนะนำสำหรับวันนี้</p>
      </section>

      <!-- ── Credit Balance Pill ───────────────────────── -->
      <div class="credit-pill">
        <span class="credit-pill__icon">✦</span>
        <span class="credit-pill__label">เครดิตคงเหลือ</span>
        <span class="credit-pill__sep"></span>
        <span class="credit-pill__value">{{ creditBalance }}</span>
        <NuxtLink to="/topup" class="credit-pill__add" aria-label="เติมเครดิต">+</NuxtLink>
      </div>

      <!-- ── Tarot Deck Container ──────────────────────── -->
      <div class="deck-container">
        <div class="deck-container__moon-top">☽</div>

        <TarotFan
          :cards="visibleCards"
          :state="animationState"
          :selectable="canPick"
          :selected-index="selectedIndex"
          @select="selectCard"
        />

        <div class="deck-container__corner deck-container__corner--tl">✦</div>
        <div class="deck-container__corner deck-container__corner--tr">✦</div>
      </div>

      <!-- ── CTA Area ───────────────────────────────────── -->
      <div class="cta-area">
        <button
          v-if="selectedCard"
          class="gold-button"
          @click="goToReading"
        >
          <span class="gold-button__icon">⊟</span>
          ดูคำทำนาย
        </button>
        <button
          v-else
          class="gold-button"
          :disabled="isAnimating"
          @click="shuffleCards"
        >
          <span class="gold-button__icon">⊟</span>
          {{ isAnimating ? 'กำลังสับไพ่...' : 'เริ่มสับไพ่' }}
        </button>
        <p class="cta-area__helper">✦ แตะเพื่อรับคำทำนายประจำวัน ✦</p>
      </div>

      <!-- ── Bottom Navigation ──────────────────────────── -->
      <nav class="bottom-nav" aria-label="Madame Mu menu">
        <NuxtLink to="/credits" class="bottom-nav__item bottom-nav__item--active">
          <span class="bottom-nav__icon">✦</span>
          <span class="bottom-nav__label">เครดิต</span>
        </NuxtLink>
        <span class="bottom-nav__divider" aria-hidden="true"></span>
        <NuxtLink to="/history" class="bottom-nav__item">
          <span class="bottom-nav__icon bottom-nav__icon--grid">⊞</span>
          <span class="bottom-nav__label">ประวัติ</span>
        </NuxtLink>
      </nav>

    </div>
  </MobileAppShell>
</template>

<script setup lang="ts">
import { tarotDeck, type TarotCardData } from '~/data/tarotDeck'
import { shuffleArray } from '~/utils/shuffle'
import { createId } from '~/utils/ids'
import type { TarotAnimationState } from '~/components/TarotFan.vue'

useHead({ title: 'ดูไพ่แบบรายวัน | Madame Mu' })

const visibleCount = 78
const { data: creditData } = useFetch<{ creditBalance: number }>('/api/credits/balance')
const animationState = ref<TarotAnimationState>('idleFan')
const visibleCards = ref<TarotCardData[]>(tarotDeck.slice(0, visibleCount))
const selectedIndex = ref<number | null>(null)
const sessionId = ref(createId('daily_tarot'))
const timers: number[] = []

const isAnimating = computed(() => ['gathering', 'shuffling', 'dealing', 'zooming'].includes(animationState.value))
const canPick = computed(() => animationState.value === 'readyToPick' && !isAnimating.value)
const selectedCard = computed(() => (
  selectedIndex.value === null || animationState.value !== 'revealed' ? null : visibleCards.value[selectedIndex.value]
))
const creditBalance = computed(() => creditData.value?.creditBalance ?? 0)

function setStateAfter(state: TarotAnimationState, delay: number) {
  timers.push(window.setTimeout(() => {
    animationState.value = state
  }, delay))
}

function shuffleCards() {
  timers.forEach((timer) => window.clearTimeout(timer))
  timers.length = 0

  sessionId.value = createId('daily_tarot')
  selectedIndex.value = null
  visibleCards.value = shuffleArray(tarotDeck).slice(0, visibleCount)

  animationState.value = 'gathering'
  setStateAfter('shuffling', 720)
  setStateAfter('dealing', 1700)
  setStateAfter('readyToPick', 5800)
}

function selectCard(index: number) {
  if (!canPick.value || selectedIndex.value !== null) {
    return
  }

  selectedIndex.value = index
  animationState.value = 'zooming'
  setStateAfter('revealed', 720)
}

function goToReading() {
  if (!selectedCard.value) {
    return
  }

  navigateTo({
    path: '/daily-tarot-reading',
    query: {
      cardId: selectedCard.value.id,
      sessionId: sessionId.value
    }
  })
}

onBeforeUnmount(() => {
  timers.forEach((timer) => window.clearTimeout(timer))
})
</script>

<style lang="scss" scoped>
@use '~/assets/scss/abstracts/variables' as *;

// Local tokens (adjustable)
$gold-1:     #D8B95F;
$gold-2:     #EACB74;
$gold-3:     #F2D88A;
$text-pri:   #F8F2FF;
$text-sec:   #BDAED3;
$glass-dark: rgba(12, 6, 20, 0.76);
$gold-brd:   rgba(216, 185, 95, 0.5);
$pur-glow:   rgba(125, 40, 214, 0.4);

// ── Page Shell ───────────────────────────────────────────
.daily-tarot {
  min-height: 100dvh;
  display: flex;
  flex-direction: column;
  align-items: stretch;
  gap: 10px;
  padding-top: calc(env(safe-area-inset-top) + 18px);
  padding-bottom: calc(env(safe-area-inset-bottom) + 88px);
}

// ── Brand Header ─────────────────────────────────────────
.brand-header {
  text-align: center;
  padding: 0 16px;
}

.brand-header__top-ornament {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  margin-bottom: 4px;
}

.brand-header__orn-line {
  display: block;
  width: 28px;
  height: 1px;
  background: linear-gradient(90deg, transparent, $gold-1);
  opacity: 0.6;

  &:last-child {
    background: linear-gradient(90deg, $gold-1, transparent);
  }
}

.brand-header__orn-diamond {
  color: $gold-2;
  font-size: 10px;
  opacity: 0.85;
}

.brand-header__name {
  margin: 0;
  color: $gold-2;
  font-family: Kanit, sans-serif;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.52em;
  text-transform: uppercase;
}

.brand-header__divider {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 3px;
}

.brand-header__divider-line {
  display: block;
  flex: 1;
  max-width: 36px;
  height: 1px;
  background: $gold-brd;
}

.brand-header__divider-text {
  color: $text-sec;
  font-size: 10px;
  letter-spacing: 0.14em;
  white-space: nowrap;
}

// ── Title Section ─────────────────────────────────────────
.title-section {
  text-align: center;
  padding: 0 16px;
}

.title-section__main {
  margin: 0;
  color: $text-pri;
  font-family: Kanit, sans-serif;
  font-size: clamp(24px, 7.2vw, 30px);
  font-weight: 600;
  line-height: 1.15;
  letter-spacing: 0.01em;
}

.title-section__sub {
  margin: 3px 0 0;
  color: $text-sec;
  font-size: 12.5px;
  line-height: 1.5;
}

// ── Credit Pill ───────────────────────────────────────────
.credit-pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  align-self: center;
  background: $glass-dark;
  border: 1px solid $gold-brd;
  border-radius: 999px;
  padding: 7px 8px 7px 12px;
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  box-shadow:
    0 4px 20px rgba(0, 0, 0, 0.45),
    inset 0 0 0 1px rgba(216, 185, 95, 0.1);
}

.credit-pill__icon {
  display: grid;
  place-items: center;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: radial-gradient(circle at 40% 35%, #7c3abf, #3b1460);
  color: $gold-2;
  font-size: 11px;
  flex-shrink: 0;
  box-shadow: 0 0 10px rgba(124, 58, 191, 0.6);
}

.credit-pill__label {
  color: $text-sec;
  font-size: 13px;
  white-space: nowrap;
}

.credit-pill__sep {
  width: 1px;
  height: 18px;
  background: $gold-brd;
  flex-shrink: 0;
}

.credit-pill__value {
  min-width: 24px;
  color: $text-pri;
  font-size: 18px;
  font-weight: 600;
  text-align: center;
}

.credit-pill__add {
  display: grid;
  place-items: center;
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: linear-gradient(145deg, $gold-3, $gold-1 60%);
  color: #1a0830;
  font-size: 22px;
  font-weight: 700;
  line-height: 1;
  text-decoration: none;
  flex-shrink: 0;
  box-shadow: 0 2px 14px rgba(216, 185, 95, 0.45);
  transition: transform 160ms ease, box-shadow 160ms ease;

  &:hover {
    transform: scale(1.08);
    box-shadow: 0 4px 20px rgba(216, 185, 95, 0.65);
  }

  &:active {
    transform: scale(0.96);
  }
}

// ── Deck Container ────────────────────────────────────────
.deck-container {
  position: relative;
  flex: 1;
  min-height: 260px;
  max-height: 430px;
  margin: 0 14px;
  background:
    radial-gradient(ellipse 80% 60% at 50% 40%, rgba(40, 10, 80, 0.5) 0%, transparent 70%),
    rgba(6, 2, 14, 0.85);
  border: 1px solid $gold-brd;
  border-radius: 24px;
  box-shadow:
    0 0 0 1px rgba(125, 40, 214, 0.18) inset,
    0 0 50px $pur-glow,
    0 12px 40px rgba(0, 0, 0, 0.65);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 28px 6px 14px;
  overflow: visible;
}

.deck-container__moon-top {
  position: absolute;
  top: -15px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 2;
  display: grid;
  place-items: center;
  width: 30px;
  height: 30px;
  background: linear-gradient(180deg, #2b1050 0%, #160824 100%);
  border: 1px solid $gold-brd;
  border-radius: 50%;
  color: $gold-2;
  font-size: 15px;
  box-shadow:
    0 0 14px rgba(216, 185, 95, 0.35),
    0 2px 8px rgba(0, 0, 0, 0.6);
}

.deck-container__corner {
  position: absolute;
  color: $gold-1;
  font-size: 8px;
  opacity: 0.55;

  &--tl { top: 10px; left: 14px; }
  &--tr { top: 10px; right: 14px; }
}

// ── CTA Area ──────────────────────────────────────────────
.cta-area {
  padding: 0 20px;
}

.gold-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  width: 100%;
  min-height: 54px;
  border: none;
  border-radius: 999px;
  background: linear-gradient(
    135deg,
    #b8902e 0%,
    $gold-2 35%,
    $gold-3 60%,
    $gold-2 80%,
    #c9a03a 100%
  );
  color: #180a2e;
  font-family: Kanit, sans-serif;
  font-size: 17px;
  font-weight: 700;
  letter-spacing: 0.02em;
  cursor: pointer;
  box-shadow:
    0 0 28px rgba(216, 185, 95, 0.5),
    0 4px 16px rgba(0, 0, 0, 0.45);
  transition: transform 160ms ease, box-shadow 160ms ease, opacity 160ms ease;

  &:hover:not(:disabled) {
    transform: translateY(-1px);
    box-shadow:
      0 0 38px rgba(216, 185, 95, 0.65),
      0 6px 22px rgba(0, 0, 0, 0.55);
  }

  &:active:not(:disabled) {
    transform: translateY(1px) scale(0.99);
    box-shadow:
      0 0 18px rgba(216, 185, 95, 0.4),
      0 2px 8px rgba(0, 0, 0, 0.4);
  }

  &:disabled {
    opacity: 0.62;
    cursor: not-allowed;
  }
}

.gold-button__icon {
  font-size: 18px;
  line-height: 1;
}

.cta-area__helper {
  margin: 7px 0 0;
  color: $text-sec;
  font-size: 11.5px;
  letter-spacing: 0.04em;
  text-align: center;
  opacity: 0.85;
}

// ── Bottom Navigation ─────────────────────────────────────
.bottom-nav {
  position: fixed;
  bottom: calc(env(safe-area-inset-bottom) + 14px);
  left: 50%;
  z-index: 200;
  transform: translateX(-50%);
  display: flex;
  align-items: center;
  width: min(calc(100% - 40px), 390px);
  background: rgba(10, 4, 22, 0.82);
  border: 1px solid rgba(216, 185, 95, 0.28);
  border-radius: 999px;
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
  box-shadow:
    0 0 28px rgba(125, 40, 214, 0.32),
    0 8px 32px rgba(0, 0, 0, 0.55);
}

.bottom-nav__item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 3px;
  padding: 11px 0 12px;
  color: rgba(189, 174, 211, 0.65);
  text-decoration: none;
  transition: color 160ms ease;

  &--active {
    color: $gold-2;
  }

  &:active { opacity: 0.75; }
}

.bottom-nav__icon {
  font-size: 15px;
  line-height: 1;

  &--grid { font-size: 14px; }
}

.bottom-nav__label {
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.03em;
}

.bottom-nav__divider {
  width: 1px;
  height: 30px;
  background: rgba(216, 185, 95, 0.28);
  flex-shrink: 0;
}
</style>
