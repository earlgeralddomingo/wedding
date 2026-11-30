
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

function openEnvelope() {
  if (opened.value) return

  opened.value = true

  // Adjust the letter movement for smaller screens
  const isMobile = window.matchMedia('(max-width: 480px)').matches
  const letterLift = isMobile ? -92 : -112

  const animation = gsap.timeline({
    onComplete: () => {
      ready.value = true
    },
  })

  animation

    // 1. Gently fade away the introductory heading
    .to(
      [introOrnament.value, introCopy.value],
      {
        autoAlpha: 0,
        y: -20,
        duration: 0.8,
        ease: 'power2.inOut',
      },
      0
    )

    // 2. Slowly remove the wax seal
    .to(
      seal.value,
      {
        scale: 0,
        opacity: 0,
        rotation: 30,
        duration: 0.55,
        ease: 'power2.inOut',
      },
      0.1
    )

    // 3. Open the envelope flap
    .to(
      flap.value,
      {
        rotateX: 180,
        duration: 1.35,
        ease: 'power2.inOut',
      },
      '-=0.1'
    )

    // 4. Bring the invitation to the foreground
    .set(letter.value, {
      zIndex: 6,
    })

    // 5. Slowly reveal the invitation
    .to(letter.value, {
      y: letterLift,
      duration: 2,
      ease: 'power3.out',
    })

    // 6. Let the invitation settle gently
    .to(letter.value, {
      y: letterLift - 5,
      duration: 0.5,
      ease: 'power1.out',
    })
}

function continueToWebsite() {
  if (!ready.value) return

  emit('open')
}
</script>

<template>
  <section class="envelope-screen">

    <!-- Decorative ornament -->
    <div
      ref="introOrnament"
      class="intro-ornament"
    >
      <span></span>
      <i>✳</i>
      <span></span>
    </div>

    <!-- Introduction -->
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

    <!-- Envelope -->
    <button
      ref="envelope"
      class="envelope-button"
      type="button"
      :disabled="opened"
      aria-label="Open wedding invitation"
      @click="openEnvelope"
    >

      <span class="envelope-back"></span>

      <!-- Invitation card -->
      <span
        ref="letter"
        class="envelope-letter"
      >

        <span class="letter-overline">
          TOGETHER WITH THEIR FAMILIES
        </span>

        <h2 class="letter-names">
          Isabella <i>&</i><br />
          Alexander
        </h2>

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

      <!-- Envelope front -->
      <span class="envelope-front"></span>

      <!-- Envelope flap -->
      <span
        ref="flap"
        class="envelope-flap"
      ></span>

      <!-- Wax seal -->
      <span
        ref="seal"
        class="wax-seal"
      >
        <span>I</span>
        <i>&</i>
        <span>A</span>
      </span>

    </button>

    <!-- Opening instruction -->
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

    <!-- Continue button appears after the animation -->
    <button
      v-else
      class="continue-button"
      type="button"
      @click="continueToWebsite"
    >
      ENTER THE CELEBRATION
      <span>↗</span>
    </button>

    <p class="envelope-footer">
      WITH LOVE, ALWAYS
    </p>

  </section>
</template>
