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
        <div class="deck-container__moon-top">
          <span class="deck-container__moon-icon">☽</span>
        </div>

        <div class="deck-container__inner-ring" aria-hidden="true"></div>

        <div class="deck-container__gem deck-container__gem--l" aria-hidden="true">◆</div>
        <div class="deck-container__gem deck-container__gem--r" aria-hidden="true">◆</div>

        <TarotFan
          :cards="visibleCards"
          :state="animationState"
          :selectable="canPick"
          :selected-index="selectedIndex"
          @select="selectCard"
        />

        <div class="deck-container__bottom-orn" aria-hidden="true">
          <span class="deck-container__bottom-line"></span>
          <span class="deck-container__bottom-gem">◆</span>
          <span class="deck-container__bottom-line"></span>
        </div>
      </div>

      <!-- ── CTA Area ───────────────────────────────────── -->
      <div class="cta-area">
        <button
          v-if="selectedCard"
          class="gold-button"
          @click="goToReading"
        >
          <img class="gold-button__icon" src="/images/card-button-no-white-with-back.svg" alt="" aria-hidden="true" draggable="false">
          ดูคำทำนาย
        </button>
        <button
          v-else
          class="gold-button"
          :disabled="isAnimating"
          @click="shuffleCards"
        >
          <img class="gold-button__icon" src="/images/card-button-no-white-with-back.svg" alt="" aria-hidden="true" draggable="false">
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
  flex: 0 0 auto;
  margin: 0 12px;
  background:
    radial-gradient(ellipse 80% 60% at 50% 40%, rgba(40, 10, 80, 0.5) 0%, transparent 70%),
    rgba(6, 2, 14, 0.85);
  border: 1px solid rgba(216, 185, 95, 0.62);
  border-radius: 16px;
  box-shadow:
    inset 0 0 0 1px rgba(125, 40, 214, 0.28),
    0 0 36px $pur-glow,
    0 0 70px rgba(125, 40, 214, 0.2),
    0 12px 40px rgba(0, 0, 0, 0.7);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px 10px 12px;
  overflow: visible;
}

.deck-container__inner-ring {
  position: absolute;
  inset: 6px;
  border: 1px solid rgba(216, 185, 95, 0.18);
  border-radius: 11px;
  pointer-events: none;
}


.deck-container__moon-top {
  position: absolute;
  top: -16px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 2;
  display: grid;
  place-items: center;
  width: 32px;
  height: 32px;
  background: linear-gradient(180deg, #2b1050 0%, #120620 100%);
  border: 1px solid rgba(216, 185, 95, 0.62);
  border-radius: 50%;
  box-shadow:
    0 0 16px rgba(216, 185, 95, 0.4),
    0 0 32px rgba(125, 40, 214, 0.3),
    0 2px 8px rgba(0, 0, 0, 0.7);
}

.deck-container__moon-icon {
  color: $gold-2;
  font-size: 16px;
  line-height: 1;
}

.deck-container__gem {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  color: $gold-1;
  font-size: 9px;
  opacity: 0.7;
  z-index: 2;

  &--l { left: -5px; }
  &--r { right: -5px; }
}

.deck-container__bottom-orn {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-top: 8px;
}

.deck-container__bottom-line {
  display: block;
  width: 36px;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(216, 185, 95, 0.45));

  &:last-child {
    background: linear-gradient(90deg, rgba(216, 185, 95, 0.45), transparent);
  }
}

.deck-container__bottom-gem {
  color: $gold-1;
  font-size: 7px;
  opacity: 0.65;
}

// ── CTA Area ──────────────────────────────────────────────
.cta-area {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0 20px;
}

.gold-button {
  // Layout — auto-width pill, not full-width
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  min-width: 210px;
  max-width: min(300px, 100%);
  min-height: 52px;
  padding: 0 36px;
  overflow: hidden;

  // Shape
  border-radius: 999px;
  border: 1px solid rgba(255, 224, 130, 0.55);

  // Premium top-to-bottom gold gradient
  // Adjust stop colors here to tune warmth / depth
  background: linear-gradient(
    180deg,
    #F5DC80 0%,    // bright light-gold highlight at top
    #E8C252 28%,   // warm mid-gold
    #D4A630 60%,   // deeper rich gold
    #C29020 100%   // deep base gold
  );

  // Text
  color: #2b1204;        // dark warm brown — swap to #1e0e3a for deep-purple
  font-family: Kanit, sans-serif;
  font-size: 20px;
  font-weight: 400;
  letter-spacing: 0.04em;
  cursor: pointer;

  // Glow + shadow
  // Tune rgba alpha to increase / decrease glow intensity
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.28),   // inner-top highlight
    0 0 22px rgba(220, 168, 48, 0.6),            // warm ambient glow
    0 0 48px rgba(220, 168, 48, 0.22),           // soft outer bloom
    0 5px 16px rgba(0, 0, 0, 0.55);             // grounding shadow

  transition:
    transform 160ms cubic-bezier(0.22, 1, 0.36, 1),
    box-shadow 160ms ease,
    opacity 160ms ease;

  // Top-gloss sheen — creates dimensional shine without looking plastic
  // Remove this ::before block to flatten the surface
  &::before {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    background: linear-gradient(
      180deg,
      rgba(255, 255, 255, 0.22) 0%,
      rgba(255, 255, 255, 0.06) 50%,
      transparent 100%
    );
    pointer-events: none;
  }

  // ── Interaction states ──────────────────────────────────
  &:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow:
      inset 0 1px 0 rgba(255, 255, 255, 0.32),
      0 0 32px rgba(220, 168, 48, 0.75),
      0 0 64px rgba(220, 168, 48, 0.28),
      0 8px 22px rgba(0, 0, 0, 0.6);
  }

  &:active:not(:disabled) {
    transform: translateY(1px) scale(0.985);
    box-shadow:
      inset 0 1px 0 rgba(255, 255, 255, 0.18),
      0 0 14px rgba(220, 168, 48, 0.5),
      0 2px 8px rgba(0, 0, 0, 0.5);
  }

  &:focus-visible {
    outline: 2px solid rgba(242, 216, 138, 0.85);
    outline-offset: 4px;
  }

  &:disabled {
    opacity: 0.52;
    cursor: not-allowed;
  }
}

.gold-button__icon {
  flex-shrink: 0;
  width: 22px;
  height: 22px;
  display: block;
  object-fit: contain;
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
