<template>
  <header class="portfolio-header">
    <div class="logo">TAYOR ASHLEY TSOBENYI</div>
    <nav>
      <a href="#about">About</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>
</template>

<style scoped>
/* Define the variables within the header for consistency, 
   or ensure they are defined globally in main.css */
:root {
  --orange: #FF6600;
  --black: #000000;
  --white: #FFFFFF;
}

.portfolio-header {
  
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 50px;
  /* Background: Black */
  /* background-color: var(--black); */
  background-color: rgb(175, 175, 255);

  /* Text: White */
  color: var(--white);
  /* Use a subtle box-shadow for depth */
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.5);
}

.logo {
  font-size: 1.4rem;
  font-weight: 700;
}

nav a {
  /* Link Text: White (matches header color) */
  color: var(--white);
  margin-left: 25px;
  text-decoration: none;
  position: sticky;
  font-weight: 500;
  transition: color 0.2s ease-in-out; /* Smooth transition for hover */
}

nav a:hover {
  /* Hover effect: Orange accent color */
  color: var(--orange); 
}
</style>