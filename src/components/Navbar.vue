<script setup>
import { ref } from 'vue';

const isNavCollapsed = ref(true);
const closeNavbar = () => {
  isNavCollapsed.value = true;
};
</script>

<template>
  <nav class="navbar navbar-expand-lg sticky-top custom-nav">
    <div class="container">
      <a class="navbar-brand fw-bold text-white fs-4" href="#landing" @click="closeNavbar">JJIII</a>
      <button 
        class="navbar-toggler border-0 shadow-none p-0" 
        type="button" 
        @click="isNavCollapsed = !isNavCollapsed"
        aria-label="Toggle navigation"
      >
        <span class="bi bi-list text-white fs-1"></span>
      </button>
      
      <div class="collapse navbar-collapse" :class="{ 'show': !isNavCollapsed }" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link text-uppercase fw-semibold" href="#landing" @click="closeNavbar">Home</a></li>
          <li class="nav-item"><a class="nav-link text-uppercase fw-semibold" href="#projects" @click="closeNavbar">Projects</a></li>
          <li class="nav-item"><a class="nav-link text-uppercase fw-semibold" href="#tools" @click="closeNavbar">Tools</a></li>
          <li class="nav-item"><a class="nav-link text-uppercase fw-semibold" href="#contact" @click="closeNavbar">Contact</a></li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<style scoped>
.custom-nav {
  /* Retains the slick dark transparent background set globally */
  padding-top: 15px;
  padding-bottom: 15px;
  transform: none !important;
  transition: none !important;
}

/* Precise link typography sizing and zero-lag coloring defaults */
.nav-link {
  color: var(--text-muted) !important;
  font-size: 0.85rem;
  letter-spacing: 0.08em;
  padding: 8px 16px !important;
  /* Transitions explicitly disabled to prevent main thread rendering ticks */
  transition: none !important; 
}

/* Instant color switch without any animating opacity layers or scaling stutters */
.nav-link:hover,
.nav-link:focus {
  color: var(--accent-violet-hover) !important;
  transform: none !important;
}

.navbar-brand {
  letter-spacing: 0.05em;
  transition: none !important;
}

.navbar-brand:hover {
  color: var(--accent-violet-hover) !important;
  transform: none !important;
}

/* Mobile dropdown structural resets */
@media (max-width: 991.98px) {
  .navbar-nav {
    padding-top: 15px;
    padding-bottom: 10px;
  }
  .nav-link {
    padding: 10px 0 !important;
  }
}
</style>