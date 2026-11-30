
<script setup>
const schedule = [
  {
    time: '02:30 PM',
    title: 'Guest arrival',
    description: 'Welcome drinks and a warm welcome.',
  },
  {
    time: '03:00 PM',
    title: 'The ceremony',
    description: 'A promise of forever.',
  },
  {
    time: '04:00 PM',
    title: 'Golden hour portraits',
    description: 'A little time for photographs and memories.',
  },
  {
    time: '05:00 PM',
    title: 'Dinner reception',
    description: 'An evening of wonderful food and company.',
  },
  {
    time: '07:00 PM',
    title: 'An evening to remember',
    description: 'Music, dancing, and a celebration of love.',
  },
]
</script>

<template>
  <section class="section timeline-section">

    <div class="section-inner timeline-layout">

      <div class="timeline-intro reveal">

        <p class="eyebrow">
          The wedding day
        </p>

        <h2 class="section-title">
          A day filled<br />
          with <em>magic.</em>
        </h2>

        <p>
          Every little moment has been thoughtfully
          planned. Here's what the day will look like.
        </p>

      </div>

      <div class="timeline-list">

        <article
          v-for="(item, index) in schedule"
          :key="item.time"
          class="timeline-item reveal"
        >

          <span class="timeline-number">
            {{ String(index + 1).padStart(2, '0') }}
          </span>

          <div class="timeline-information">

            <time>{{ item.time }}</time>

            <h3>{{ item.title }}</h3>

            <p>{{ item.description }}</p>

          </div>

        </article>

      </div>

    </div>

  </section>
</template>
