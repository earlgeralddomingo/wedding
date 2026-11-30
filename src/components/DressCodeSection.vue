
<script setup>
const palette = [
  { name: 'Champagne', color: '#D6C2A5' },
  { name: 'Warm Taupe', color: '#AD9A87' },
  { name: 'Dusty Sage', color: '#A2A58E' },
  { name: 'Soft Mocha', color: '#786456' },
  { name: 'Olive', color: '#73755D' },
]
</script>

<template>
  <section class="section dress-section">

    <div class="section-inner dress-inner reveal">

      <p class="eyebrow">
        The dress code
      </p>

      <h2 class="section-title">
        Elegance in<br />
        <em>every detail.</em>
      </h2>

      <p class="dress-description">
        Garden formal attire
      </p>

      <p class="dress-text">
        We'd love for our guests to complement the
        natural beauty of our celebration with soft,
        earthy, and timeless tones.
      </p>

      <div class="color-palette">

        <div
          v-for="shade in palette"
          :key="shade.name"
          class="palette-item"
        >

          <span
            class="palette-swatch"
            :style="{ backgroundColor: shade.color }"
          ></span>

          <small>{{ shade.name }}</small>

        </div>

      </div>

      <p class="dress-note">
        We kindly reserve ivory and white shades for the bride.
      </p>

    </div>

  </section>
</template>
