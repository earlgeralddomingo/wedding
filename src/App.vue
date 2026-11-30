
<script setup>
import { ref, nextTick, onBeforeUnmount } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

import EnvelopeIntro from './components/EnvelopeIntro.vue'
import HeroSection from './components/HeroSection.vue'
import InvitationSection from './components/InvitationSection.vue'
import CountdownSection from './components/CountdownSection.vue'
import OurStorySection from './components/OurStorySection.vue'
import WeddingDetailsSection from './components/WeddingDetailsSection.vue'
import TimelineSection from './components/TimelineSection.vue'
import DressCodeSection from './components/DressCodeSection.vue'
import GallerySection from './components/GallerySection.vue'
import RSVPSection from './components/RSVPSection.vue'
import FooterSection from './components/FooterSection.vue'

gsap.registerPlugin(ScrollTrigger)

const invitationOpened = ref(false)

async function revealInvitation() {
  invitationOpened.value = true

  await nextTick()

  gsap.fromTo(
    '.page-shell',
    {
      autoAlpha: 0,
      y: 30,
    },
    {
      autoAlpha: 1,
      y: 0,
      duration: 1.5,
      ease: 'power3.out',
    }
  )

  gsap.fromTo(
    '.hero-photo',
    {
      scale: 1.15,
    },
    {
      scale: 1,
      duration: 3,
      ease: 'power2.out',
    }
  )

  gsap.utils.toArray('.reveal').forEach((element) => {
    gsap.fromTo(
      element,
      {
        autoAlpha: 0,
        y: 45,
      },
      {
        autoAlpha: 1,
        y: 0,
        duration: 1.1,
        ease: 'power3.out',
        scrollTrigger: {
          trigger: element,
          start: 'top 88%',
          once: true,
        },
      }
    )
  })

  gsap.utils.toArray('.parallax-image').forEach((image) => {
    gsap.fromTo(
      image,
      {
        yPercent: -4,
      },
      {
        yPercent: 4,
        ease: 'none',
        scrollTrigger: {
          trigger: image.parentElement,
          start: 'top bottom',
          end: 'bottom top',
          scrub: true,
        },
      }
    )
  })

  ScrollTrigger.refresh()
}

onBeforeUnmount(() => {
  ScrollTrigger.getAll().forEach((trigger) => trigger.kill())
  gsap.killTweensOf('*')
})
</script>

<template>
  <EnvelopeIntro
    v-if="!invitationOpened"
    @open="revealInvitation"
  />

  <main v-else class="page-shell">
    <HeroSection />
    <InvitationSection />
    <CountdownSection />
    <OurStorySection />
    <WeddingDetailsSection />
    <TimelineSection />
    <DressCodeSection />
    <GallerySection />
    <RSVPSection />
    <FooterSection />
  </main>
</template>
