<script setup>
import Navbar from './components/Navbar.vue';
import Hero from './components/Hero.vue';
import Projects from './components/Projects.vue';
import TechStack from './components/TechStack.vue';
import Contact from './components/Contact.vue';
</script>

<template>
  <Navbar />
  <main>
    <Hero />
    <Projects />
    <TechStack />
    <Contact />
  </main>

  <footer class="py-5 text-center text-white-50 border-top border-secondary mt-5">
    <p class="mb-1 text-white fw-bold">Joven Jagape III</p>
    <p class="mb-1">Full Stack Developer</p>
    <p class="small">© 2026 All rights reserved.</p>
  </footer>
</template>