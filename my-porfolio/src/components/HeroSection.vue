<template>
  <section id="hero" class="hero-section">
    <div class="hero-content">
      <h1>Hello, I'm {{ name }}</h1>
      <h2>A dedicated {{ title }}</h2>
      <p class="tagline">
        Turning complex challenges into beautiful, functional, and user-friendly web experiences.
      </p>
      <a href="#projects" class="cta-button">View My Work</a>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

// Define the reactive data for your name and title
const name = ref('TAYOR ASHLEY');
const title = ref('Frontend Developer & UI/UX Enthusiast');
</script>

<style scoped>
/* Define the colors based on your palette */
:root {
  --orange: #736881;
  --black: #000000;
  --white: #FFFFFF;
  --dark-gray: #333333; /* Used for dark text contrast */
}

.hero-section {
  min-height: 80vh; 
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  /* Background: Use White as the main background for contrast */
  background: var(--white); 
  /* Text Color: Use Black/Dark Gray */
  color: var(--dark-gray); 
  padding: 50px 20px;
}

.hero-content {
  max-width: 800px;
}

h1 {
  font-size: 3.5rem;
  margin-bottom: 0.5rem;
  font-weight: 700;
}

h2 {
  font-size: 1.8rem;
  /* Accent Color: Orange */
  color: var(--orange); 
  margin-bottom: 1.5rem;
}

.tagline {
  font-size: 1.2rem;
  line-height: 1.6;
  margin-bottom: 2.5rem;
}

.cta-button {
  display: inline-block;
  padding: 12px 30px;
  /* Button Background: Orange */
  background-color: var(--orange); 
  /* Button Text: White */
  color: var(--white); 
  text-decoration: none;
  font-weight: bold;
  border-radius: 5px;
  transition: background-color 0.3s ease;
  /* Shadow is still dark for depth */
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.2); 
}

.cta-button:hover {
  /* Hover: Slightly darker Orange */
  background-color: #3f3e3d; 
}
</style>