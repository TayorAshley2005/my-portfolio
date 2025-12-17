<template>
  <section id="projects" class="projects-section">
    <h2>Featured Work</h2>
    <div class="project-grid">
      <div v-for="project in projects" :key="project.id" class="project-card">
        <h3>{{ project.title }}</h3>
        <p>{{ project.description }}</p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const projects = ref([
  { id: 1, title: 'E-commerce Platform', description: 'Full-stack application built with Vue and a custom API.' },
  { id: 2, title: 'my portfolio', description: 'Pure HTML/CSS/vue marketing page with animations.' },
  // Add more projects here
]);
</script>

<style scoped>
/* Define the variables (for local reference, or use global ones if set in main.css) */
:root {
  --orange: #FF6600;
  --black: #000000;
  --white: #FFFFFF;
  --dark-gray: #333333;
}

/* 1. SECTION STYLING (White Background) */
.projects-section {
  padding: 80px 50px;
  background-color: var(--white); /* Section Background: WHITE */
  color: var(--dark-gray); /* Default Section Text: Dark Gray/Black */
}

h2 {
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 40px;
  color: var(--black); /* H2 Title: BLACK */
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
  margin-top: 20px;

  
}

/* 2. PROJECT CARD STYLING (Orange Background) */
.project-card {
  background-color: var(--orange); /* Card Background: ORANGE */
  border: 1px solid var(--orange); /* Solid orange border */
  padding: 30px;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2); 
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  
  /* Text inside the Orange card should be WHITE or BLACK for contrast.
     Using BLACK here for a distinct look, but WHITE is also common on orange. 
     We will use BLACK text, but ensure the orange is bright enough for contrast. */
  color: var(--black); 
}

.project-card:hover {
  /* Subtle lift effect on hover */
  transform: translateY(-5px);
  /* Dark shadow to reinforce the black/orange contrast */
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.4); 
}

.project-card h3 {
  font-size: 1.5rem;
  margin-bottom: 10px;
  color: var(--black); /* Title Text: BLACK */
}

.project-card p {
  line-height: 1.6;
  color: var(--dark-gray); /* Description Text: Slightly softer dark gray */
}
</style>