
<script setup>
import {
  ref,
  computed,
  onMounted,
  onUnmounted,
} from 'vue'

const weddingDate = new Date(
  '2027-12-19T15:00:00+08:00'
).getTime()

const currentTime = ref(Date.now())

let timer

const countdown = computed(() => {
  const difference = Math.max(
    0,
    weddingDate - currentTime.value
  )

  return {
    days: Math.floor(difference / 86400000),

    hours: Math.floor(
      (difference % 86400000) / 3600000
    ),

    minutes: Math.floor(
      (difference % 3600000) / 60000
    ),

    seconds: Math.floor(
      (difference % 60000) / 1000
    ),
  }
})

onMounted(() => {
  timer = window.setInterval(() => {
    currentTime.value = Date.now()
  }, 1000)
})

onUnmounted(() => {
  window.clearInterval(timer)
})
</script>

<template>
  <section class="countdown-section">

    <div class="countdown-inner reveal">

      <p class="eyebrow">
        The countdown to forever
      </p>

      <h2>
        Until we say <em>I do.</em>
      </h2>

      <div class="countdown-grid">

        <div>
          <strong>{{ countdown.days }}</strong>
          <span>DAYS</span>
        </div>

        <div class="countdown-separator"></div>

        <div>
          <strong>
            {{ String(countdown.hours).padStart(2, '0') }}
          </strong>
          <span>HOURS</span>
        </div>

        <div class="countdown-separator"></div>

        <div>
          <strong>
            {{ String(countdown.minutes).padStart(2, '0') }}
          </strong>
          <span>MINUTES</span>
        </div>

        <div class="countdown-separator"></div>

        <div>
          <strong>
            {{ String(countdown.seconds).padStart(2, '0') }}
          </strong>
          <span>SECONDS</span>
        </div>

      </div>

      <p class="countdown-date">
        19 DECEMBER 2027 · 3:00 PM
      </p>

    </div>

  </section>
</template>
