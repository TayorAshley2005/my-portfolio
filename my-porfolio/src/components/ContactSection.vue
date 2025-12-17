<template>
  <section id="contact" class="contact-section">
    <h2>Get In Touch</h2>
    <p>
      Have a project idea or a question? I'm always open to discussing new opportunities.
    </p>
    <a :href="emailLink" class="contact-button">Send Me An Email</a>
    
    <div class="social-links">
      <a href="https://linkedin.com/in/yourprofile" target="_blank">LinkedIn</a>
      <span> | </span>
      <a href="https://github.com/yourprofile" target="_blank">GitHub</a>
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue';

// Use a computed property to safely generate the mailto link
const emailLink = computed(() => 'mailto:your.email@example.com');
</script>

<style scoped>
.contact-section {
  text-align: center;
  padding: 80px 50px;
  /* background-color: #2c3e50;  */
  background-color: black;
  color: white;
}

h2 {
  font-size: 2.5rem;
  margin-bottom: 15px;
}

p {
  font-size: 1.1rem;
  margin-bottom: 30px;
}

.contact-button {
  display: inline-block;
  padding: 15px 40px;
  background-color: #3498db;
  color: white;
  text-decoration: none;
  font-weight: bold;
  border-radius: 5px;
  transition: background-color 0.3s ease;
  margin-bottom: 30px;
}

.contact-button:hover {
  background-color: #2980b9;
}

.social-links a {
  color: #95a5a6; /* Light gray for subtle contrast */
  text-decoration: none;
  margin: 0 10px;
  transition: color 0.3s;
}

.social-links a:hover {
  color: #3498db;
}
</style>