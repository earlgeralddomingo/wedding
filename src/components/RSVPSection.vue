
<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const attendance = ref('accept')
const guests = ref('1')

const submitted = ref(false)

function submitRsvp() {
  if (!name.value.trim() || !email.value.trim()) {
    return
  }

  submitted.value = true
}
</script>

<template>
  <section id="rsvp" class="section rsvp-section">

    <div class="section-inner rsvp-layout">

      <div class="rsvp-copy reveal">

        <p class="eyebrow">
          A little note back
        </p>

        <h2 class="section-title">
          Will you<br />
          <em>be there?</em>
        </h2>

        <p>
          Our celebration wouldn't be complete
          without you.

          Kindly let us know whether you'll be
          joining us for this special day.
        </p>

        <div class="rsvp-deadline">
          KINDLY REPLY BY NOVEMBER 19, 2027
        </div>

      </div>

      <form
        class="rsvp-form reveal"
        @submit.prevent="submitRsvp"
      >

        <template v-if="!submitted">

          <div class="form-heading">
            <span>01 — YOUR DETAILS</span>
            <h3>Kindly respond</h3>
          </div>

          <label>
            Full name

            <input
              v-model="name"
              type="text"
              placeholder="Your full name"
              required
            />
          </label>

          <label>
            Email address

            <input
              v-model="email"
              type="email"
              placeholder="Your email"
              required
            />
          </label>

          <label>
            Your response

            <select v-model="attendance">
              <option value="accept">
                Joyfully accepts
              </option>

              <option value="decline">
                Regretfully declines
              </option>
            </select>
          </label>

          <label>
            Number of guests

            <select v-model="guests">
              <option value="1">1 guest</option>
              <option value="2">2 guests</option>
              <option value="3">3 guests</option>
              <option value="4">4 guests</option>
            </select>
          </label>

          <button
            type="submit"
            class="button button-dark"
          >
            SEND YOUR RSVP
            <span>↗</span>
          </button>

          <p class="form-note">
            We look forward to celebrating with you.
          </p>

        </template>

        <div v-else class="rsvp-success">

          <span class="success-symbol">♡</span>

          <p class="eyebrow">
            Response received
          </p>

          <h3>
            Thank you, {{ name }}.
          </h3>

          <p>
            Your response has been noted in this preview.
            We can't wait to celebrate with you.
          </p>

        </div>

      </form>

    </div>

  </section>
</template>
