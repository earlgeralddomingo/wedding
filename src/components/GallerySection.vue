
<script setup>
const photos = [
  {
    src: 'https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=1300&q=90',
    alt: 'Elegant wedding celebration',
    className: 'gallery-large',
  },
  {
    src: 'https://images.unsplash.com/photo-1529636798458-92182e662485?auto=format&fit=crop&w=1000&q=90',
    alt: 'Romantic floral wedding details',
    className: 'gallery-small',
  },
  {
    src: 'https://images.unsplash.com/photo-1532712938310-34cb3982ef74?auto=format&fit=crop&w=1000&q=90',
    alt: 'Elegant reception styling',
    className: 'gallery-small',
  },
  {
    src: 'https://images.unsplash.com/photo-1511285560929-80b456fea0bc?auto=format&fit=crop&w=1300&q=90',
    alt: 'Beautiful wedding celebration',
    className: 'gallery-tall',
  },
]
</script>

<template>
  <section class="section gallery-section">

    <div class="section-inner">

      <div class="section-heading reveal">

        <p class="eyebrow">
          A collection of moments
        </p>

        <h2 class="section-title">
          The art of <em>us.</em>
        </h2>

        <p class="section-subtitle">
          A few beautiful details from our story.
        </p>

      </div>

      <div class="gallery-grid">

        <figure
          v-for="photo in photos"
          :key="photo.src"
          class="gallery-item reveal"
          :class="photo.className"
        >

          <img
            class="parallax-image"
            :src="photo.src"
            :alt="photo.alt"
            loading="lazy"
          />

        </figure>

      </div>

    </div>

  </section>
</template>
