<template>
  <div id="portfolio-container">
    <PortfolioHeader /> 

    <HeroSection />
    <AboutSection />
    <ProjectsSection />
    <ContactSection />
  </div>
</template>

<script setup>
// We will import your components here next
import PortfolioHeader from './components/PortfolioHeader.vue';
import HeroSection from './components/HeroSection.vue';
import AboutSection from './components/AboutSection.vue';
import ProjectsSection from './components/ProjectsSection.vue';
import ContactSection from './components/ContactSection.vue';
</script>

<style scoped>
/* Global styles for the portfolio layout */
#portfolio-container {
  max-width: 1400px;
  margin: 0 auto;
  font-family: Arial, sans-serif;
}
</style>