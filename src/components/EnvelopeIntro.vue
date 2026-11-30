
<script setup>
import { ref } from 'vue'
import { gsap } from 'gsap'

const emit = defineEmits(['open'])

const opened = ref(false)
const ready = ref(false)

const envelope = ref(null)
const flap = ref(null)
const letter = ref(null)
const seal = ref(null)
const introOrnament = ref(null)
const introCopy = ref(null)

/* =========================================
   OPEN ENVELOPE ANIMATION
========================================= */

function openEnvelope() {
  if (opened.value) return

  opened.value = true

  // Calculate the movement using the actual card dimensions.
  // This allows the animation to adapt to different screens.
  const cardHeight = letter.value.offsetHeight

  const cardTop =
    Number.parseFloat(
      window.getComputedStyle(letter.value).top
    ) || 0

  const extractionGap = 16

  // Move the complete card above the envelope.
  const letterLift = -(
    cardHeight + cardTop + extractionGap
  )

  // Create the animation timeline.
  const animation = gsap.timeline({
    onComplete: () => {
      ready.value = true
    },
  })

  animation

    // 1. Fade away the introductory heading.
    .to(
      [introOrnament.value, introCopy.value],
      {
        autoAlpha: 0,
        y: -25,
        duration: 0.9,
        ease: 'power2.inOut',
      },
      0
    )

    // 2. Slowly remove the wax seal.
    .to(
      seal.value,
      {
        scale: 0,
        opacity: 0,
        rotation: 35,
        duration: 0.6,
        ease: 'back.in(1.5)',
      },
      0.15
    )

    // 3. Open the envelope flap.
    .to(
      flap.value,
      {
        rotateX: 180,
        duration: 1.5,
        ease: 'power2.inOut',
      },
      '-=0.1'
    )

    // 4. Bring the invitation above the envelope.
    .set(letter.value, {
      zIndex: 6,
    })

    // 5. Slowly reveal the complete invitation.
    .to(
      letter.value,
      {
        y: letterLift,
        duration: 2.6,
        ease: 'power3.out',
        boxShadow:
          '0 18px 45px rgba(65, 49, 31, 0.14)',
      },
      '+=0.3'
    )

    // 6. Allow the invitation to settle gently.
    .to(
      letter.value,
      {
        y: letterLift - 4,
        duration: 0.65,
        ease: 'power1.out',
      }
    )

    // 7. The invitation stays visible.
    // The Enter button appears after this timeline completes.
}

/* =========================================
   ENTER WEDDING WEBSITE
========================================= */

function continueToWebsite() {
  if (!ready.value) return

  emit('open')
}
</script>

<template>
  <section class="envelope-screen">

    <!-- Decorative Ornament -->
    <div
      ref="introOrnament"
      class="intro-ornament"
    >
      <span></span>
      <i>✳</i>
      <span></span>
    </div>

    <!-- Introduction Heading -->
    <div
      ref="introCopy"
      class="envelope-intro-copy"
    >

      <p class="eyebrow">
        A celebration of love
      </p>

      <h1>
        A moment<br />
        <em>to remember.</em>
      </h1>

      <p class="intro-description">
        Something beautiful is about to begin.
        We saved a little invitation just for you.
      </p>

    </div>

    <!-- Wedding Envelope -->
    <button
      ref="envelope"
      class="envelope-button"
      type="button"
      :disabled="opened"
      aria-label="Open wedding invitation"
      @click="openEnvelope"
    >

      <!-- Envelope Back -->
      <span class="envelope-back"></span>

      <!-- Invitation Paper -->
      <span
        ref="letter"
        class="envelope-letter"
      >

        <span class="letter-overline">
          TOGETHER WITH THEIR FAMILIES
        </span>

        <span class="letter-names">
          Isabella <i>&</i><br />
          Alexander
        </span>

        <span class="letter-divider"></span>

        <span class="letter-caption">
          REQUEST THE PLEASURE OF YOUR COMPANY
        </span>

        <span class="letter-date">
          19 DECEMBER 2027
        </span>

        <span class="letter-time">
          THREE O'CLOCK IN THE AFTERNOON
        </span>

        <span class="letter-location">
          TAGAYTAY CITY · PHILIPPINES
        </span>

      </span>

      <!-- Envelope Front -->
      <span class="envelope-front"></span>

      <!-- Envelope Flap -->
      <span
        ref="flap"
        class="envelope-flap"
      ></span>

      <!-- Wax Seal -->
      <span
        ref="seal"
        class="wax-seal"
      >
        <span>I</span>
        <i>&</i>
        <span>A</span>
      </span>

    </button>

    <!-- Opening Instruction -->
    <button
      v-if="!ready"
      class="open-prompt"
      type="button"
      :disabled="opened"
      @click="openEnvelope"
    >

      <span></span>

      {{ opened
        ? 'OPENING YOUR INVITATION'
        : 'OPEN YOUR INVITATION'
      }}

      <span></span>

    </button>

    <!-- Enter Wedding Website -->
    <button
      v-else
      class="continue-button"
      type="button"
      @click="continueToWebsite"
    >

      ENTER THE CELEBRATION

      <span>↗</span>

    </button>

    <!-- Footer -->
    <p class="envelope-footer">
      WITH LOVE, ALWAYS
    </p>

  </section>
</template>
