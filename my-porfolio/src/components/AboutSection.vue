<template>
  <section id="about" class="about-section">
    <div class="about-grid">
      <div class="bio-text">
        <h2>About Me</h2>
        <p>
          I am a passionate developer wbuilding responsive and scalable web applications. My journey started with pure HTML and CSS, leading me to master modern frameworks like Vue.js to create dynamic interfaces.
        </p>
        <p>
          I thrive in environments where continuous learning is encouraged. Outside of coding, I am also a partionate hairstylist. I believe in writing clean, modular, and maintainable code.
        </p>
      </div>

      <div class="skills-list">
        <h3>My Core Skills</h3>
        <ul>
          <li v-for="skill in skills" :key="skill">{{ skill }}</li>
        </ul>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

// Define the array of skills using Vue's reactive 'ref'
const skills = ref([
  'Vue.js (Composition API)',
  'HTML5 & Semantic Markup',
  'CSS3 (Flexbox & Grid)',
  'JavaScript (ES6+)',
  'REST APIs',
  'Git & GitHub'
]);
</script>

<style scoped>
.about-section {
  padding: 80px 50px;
  /* background-color: rgb(133, 130, 161); */
  background-color: rgb(175, 175, 255);
}

.about-grid {
  display: grid;
  /* Two columns: 60% for text, 40% for skills */
  grid-template-columns: 3fr 2fr;
  gap: 50px;
  align-items: start;
  
  
}

h2 {
  font-size: 2.5rem;
  /* color: #010c16; */
  margin-bottom: 20px;
  
}

.bio-text p {
  line-height: 1.8;
  margin-bottom: 15px;
}

.skills-list {
  /* background-color: rgb(133, 130, 161); */
  padding: 25px;
  border-radius: 8px;

}

.skills-list h3 {
  font-size: 50px;
  color: #34495e;
  margin-bottom: 15px;
}

.skills-list ul {
  list-style-type: none;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.skills-list li {
  background-color: #161718;
  color: white;
  padding: 8px 15px;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 500;
}

/* Media Query for Mobile Responsiveness */
@media (max-width: 768px) {
  .about-grid {
    /* Stack columns vertically on small screens */
    grid-template-columns: 1fr;
    gap: 30px;
  }
}
</style>