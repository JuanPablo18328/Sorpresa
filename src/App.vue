<!-- src/App.vue (minimalista, romántica, sin mover el "No") -->
<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, nextTick, computed } from 'vue'
import { gsap } from 'gsap'

const prefersReducedMotion =
  window.matchMedia?.('(prefers-reduced-motion: reduce)').matches ?? false

const wrapRef = ref<HTMLElement | null>(null)
const cardRef = ref<HTMLElement | null>(null)
const titleRef = ref<HTMLElement | null>(null)
const copyRef = ref<HTMLElement | null>(null)
const actionsRef = ref<HTMLElement | null>(null)

const yesBtnRef = ref<HTMLButtonElement | null>(null)
const noBtnRef = ref<HTMLButtonElement | null>(null)

const overlayRef = ref<HTMLElement | null>(null)

const accepted = ref(false)
const noCount = ref(0)

const noHint = computed(() => {
  if (noCount.value === 0) return ''
  if (noCount.value === 1) return '¿Segura? 🥺'
  if (noCount.value === 2) return 'Te amo mucho… piénsalo bonito 💗'
  return 'Ok… pero sigo muy enamorado de ti 😌'
})

type FloatItem = { id: number; x: string; y: string; s: number; o: number; r: number }
const floaties = ref<FloatItem[]>(
  Array.from({ length: 9 }).map((_, i) => ({
    id: i,
    x: `${8 + Math.random() * 84}%`,
    y: `${10 + Math.random() * 80}%`,
    s: 10 + Math.random() * 18,
    o: 0.08 + Math.random() * 0.14,
    r: -18 + Math.random() * 36,
  }))
)

let ctx: gsap.Context | null = null

function wiggleNo() {
  const btn = noBtnRef.value
  if (!btn || prefersReducedMotion) return
  gsap.fromTo(btn, { x: 0 }, { x: -6, duration: 0.08, yoyo: true, repeat: 5, ease: 'power1.inOut' })
}

async function onYes() {
  accepted.value = true
  await nextTick()

  const overlay = overlayRef.value
  if (!overlay || prefersReducedMotion) return

  gsap.fromTo(overlay, { opacity: 0 }, { opacity: 1, duration: 0.22, ease: 'power2.out' })
  gsap.fromTo(
    overlay.querySelectorAll('[data-pop]'),
    { y: 10, opacity: 0, scale: 0.98 },
    { y: 0, opacity: 1, scale: 1, duration: 0.35, stagger: 0.05, ease: 'power3.out' }
  )

  const conf = overlay.querySelectorAll('[data-conf]')
  gsap.fromTo(conf, { y: 18, opacity: 0 }, { y: -18, opacity: 1, duration: 0.9, stagger: 0.03 })
  gsap.to(conf, { opacity: 0, duration: 0.35, delay: 0.65 })
}

function onNo() {
  noCount.value++
  wiggleNo()
}

onMounted(() => {
  ctx = gsap.context(() => {
    if (prefersReducedMotion) return

    gsap.fromTo(wrapRef.value, { opacity: 0 }, { opacity: 1, duration: 0.35, ease: 'power2.out' })

    const tl = gsap.timeline({ defaults: { ease: 'power3.out' } })
    tl.fromTo(cardRef.value, { y: 12, opacity: 0, scale: 0.99 }, { y: 0, opacity: 1, scale: 1, duration: 0.45 })
      .fromTo(titleRef.value, { y: 10, opacity: 0 }, { y: 0, opacity: 1, duration: 0.35 }, '-=0.15')
      .fromTo(copyRef.value, { y: 10, opacity: 0 }, { y: 0, opacity: 1, duration: 0.35 }, '-=0.2')
      .fromTo(actionsRef.value, { y: 10, opacity: 0 }, { y: 0, opacity: 1, duration: 0.35 }, '-=0.2')

    gsap.utils.toArray<HTMLElement>('[data-float]').forEach((el, i) => {
      gsap.to(el, {
        y: -18 - Math.random() * 18,
        x: -8 + Math.random() * 16,
        rotation: (Math.random() > 0.5 ? 1 : -1) * (8 + Math.random() * 12),
        duration: 5 + Math.random() * 4,
        repeat: -1,
        yoyo: true,
        ease: 'sine.inOut',
        delay: i * 0.1,
      })
    })

    // hover suave en el "Sí"
    if (yesBtnRef.value) {
      const b = yesBtnRef.value
      b.addEventListener('mouseenter', () => gsap.to(b, { scale: 1.03, duration: 0.15, ease: 'power2.out' }))
      b.addEventListener('mouseleave', () => gsap.to(b, { scale: 1, duration: 0.15, ease: 'power2.out' }))
    }
  })
})

onBeforeUnmount(() => {
  ctx?.revert()
})
</script>

<template>
  <main ref="wrapRef" class="relative min-h-screen overflow-hidden bg-zinc-50 text-zinc-900">
    <!-- fondo suave (rosadito pero minimal) -->
    <div class="pointer-events-none absolute inset-0">
      <div class="absolute -top-40 left-1/2 h-80 w-80 -translate-x-1/2 rounded-full bg-pink-300/35 blur-3xl"></div>
      <div class="absolute -bottom-44 right-6 h-96 w-96 rounded-full bg-fuchsia-300/25 blur-3xl"></div>

      <!-- corazoncitos flotando -->
      <div
        v-for="f in floaties"
        :key="f.id"
        data-float
        class="absolute select-none text-pink-600"
        :style="{
          left: f.x,
          top: f.y,
          fontSize: `${f.s}px`,
          opacity: f.o,
          transform: `rotate(${f.r}deg)`,
        }"
      >
        ♥
      </div>
    </div>

    <div class="relative mx-auto flex min-h-screen max-w-xl items-center px-6 py-10">
      <section
        ref="cardRef"
        class="w-full rounded-3xl border border-zinc-200/70 bg-white/75 p-7 shadow-sm backdrop-blur"
      >
        <p class="text-xs font-semibold tracking-wide text-zinc-500">Mi amor…</p>

        <h1 ref="titleRef" class="mt-2 text-3xl font-black tracking-tight sm:text-4xl">
          ¿Quieres ser mi Valentín?
        </h1>

        <div ref="copyRef" class="mt-3 space-y-2 text-sm leading-relaxed text-zinc-600 sm:text-base">
          <p>Te amo muchísimo.</p>
          <p>Contigo me siento feliz de verdad… y sí, estoy perdidamente enamorado de ti.</p>
<p>Quiero celebrarlo contigo sin afán y con mucho cariño: solo tú, yo y un plan bonito 💗</p>
        </div>

        <div ref="actionsRef" class="mt-6 flex flex-wrap items-center gap-3">
          <button
            ref="yesBtnRef"
            type="button"
            @click="onYes"
            class="rounded-2xl bg-pink-600 px-6 py-3 text-sm font-extrabold text-white shadow-sm transition hover:bg-pink-500 active:scale-[0.99]"
          >
            Sí 💘
          </button>

          <button
            ref="noBtnRef"
            type="button"
            @click="onNo"
            class="rounded-2xl border border-zinc-200 bg-white px-6 py-3 text-sm font-extrabold text-zinc-900 transition hover:bg-zinc-50 active:scale-[0.99]"
          >
            No
          </button>

          <span v-if="noHint" class="text-xs font-semibold text-zinc-500">
            {{ noHint }}
          </span>
        </div>

        <p class="mt-6 text-xs font-semibold text-zinc-400">
          Siempre contigo. ♥
        </p>
      </section>
    </div>

    <!-- overlay -->
    <div v-if="accepted" ref="overlayRef" class="fixed inset-0 z-50 grid place-items-center bg-black/40 px-6">
      <div class="relative w-full max-w-md rounded-3xl bg-white p-6 shadow-2xl">
        <div class="pointer-events-none absolute inset-0 overflow-hidden rounded-3xl">
          <div
            v-for="i in 18"
            :key="i"
            data-conf
            class="absolute text-pink-500/45"
            :style="{
              left: `${Math.random() * 100}%`,
              top: `${70 + Math.random() * 25}%`,
              fontSize: `${10 + Math.random() * 16}px`,
              transform: `rotate(${(-25 + Math.random() * 50)}deg)`,
              opacity: 0,
            }"
          >
            ♥
          </div>
        </div>

        <p data-pop class="text-xs font-black uppercase tracking-widest text-pink-600">Sí 💗</p>
        <h2 data-pop class="mt-2 text-3xl font-black">Te amo</h2>
        <p data-pop class="mt-2 text-sm leading-relaxed text-zinc-600">
          Gracias por decir que sí. Me haces inmensamente feliz.
          Estoy muy enamorado de ti.
        </p>

        <div data-pop class="mt-6 flex gap-3">
          <button
            type="button"
            class="rounded-2xl bg-pink-600 px-5 py-3 text-sm font-extrabold text-white transition hover:bg-pink-500 active:scale-[0.99]"
            @click="accepted = false"
          >
            Volver
          </button>
          <button
            type="button"
            class="rounded-2xl border border-zinc-200 bg-white px-5 py-3 text-sm font-extrabold text-zinc-900 transition hover:bg-zinc-50 active:scale-[0.99]"
            @click="accepted = false"
          >
            Listo ✨
          </button>
        </div>
      </div>
    </div>
  </main>
</template>
