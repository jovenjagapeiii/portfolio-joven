<script setup>
import { ref } from 'vue';

const techStack = ref([
  {
    category: 'Frontend',
    icon: 'bi-window-sidebar',
    items: [
      { name: 'HTML5', logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg' },
      { name: 'CSS3', logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg' },
      { name: 'JavaScript', logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg' },
      { name: 'Bootstrap', logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bootstrap/bootstrap-original.svg' }
    ]
  },
  {
    category: 'MERN Stack',
    icon: 'bi-layers-half',
    isHighlighted: true,
    items: [
      { name: 'MongoDB', logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg' },
      { name: 'Express.js', logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/express/express-original.svg', class: 'filter-white' },
      { name: 'React.js', logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg' },
      { name: 'Node.js', logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg' }
    ]
  },
  {
    category: 'Other Tools',
    icon: 'bi-gear-wide-connected',
    items: [
      { name: 'Git', logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg' },
      { name: 'GitHub', logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg', class: 'filter-white' },
      { name: 'Postman', logo: 'https://www.vectorlogo.zone/logos/getpostman/getpostman-icon.svg' }
    ]
  }
]);
</script>

<template>
  <section id="tools" class="py-5">
    <div class="container py-4">
      
      <!-- Section Header -->
      <h2 class="text-center mb-5 display-5 fw-bold text-white">
        Core <span class="text-accent">Tech Stack</span>
      </h2>
      
      <!-- Tech Grid Layout Elements -->
      <div class="row g-4 justify-content-center">
        <div v-for="(stack, index) in techStack" :key="index" class="col-md-4">
          <div 
            class="glass-card p-4 h-100 text-center" 
            :class="{ 'border-highlight': stack.isHighlighted }"
          >
            <!-- Core Stack Icon Element -->
            <i class="bi fs-1 text-accent d-block mb-3" :class="stack.icon"></i>
            <h3 class="h4 fw-bold text-white mb-4">{{ stack.category }}</h3>
            
            <!-- Tool Item Grid Grid Wrapper -->
            <div class="d-flex flex-wrap justify-content-center gap-4">
              <div v-for="(tool, tIndex) in stack.items" :key="tIndex" class="tool-item">
                <img :src="tool.logo" :alt="tool.name" class="tech-logo" :class="tool.class">
                <small class="d-block mt-2 text-muted-glass fw-medium">{{ tool.name }}</small>
              </div>
            </div>
            
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
/* Theme and High-Contrast Typography Mapping Rules */
.text-muted-glass {
  color: var(--text-muted) !important;
}

.glass-card {
  display: flex;
  flex-direction: column;
  /* Hard removes all scale properties, shifts, or dynamic hover computations locally */
  transform: none !important;
  transition: none !important;
  box-shadow: none !important;
}

/* Sharp, clean highlighting execution route for MERN card profile matching global theme */
.border-highlight {
  border-color: rgba(168, 85, 247, 0.4) !important;
  background: rgba(168, 85, 247, 0.02) !important;
}

/* Technical Icon Layout Restrictions */
.tool-item {
  width: 70px;
  text-align: center;
}

.tech-logo {
  width: 40px;
  height: 40px;
  object-fit: contain;
  /* Disable transition logic layers entirely on graphic image assets */
  transition: none !important;
  transform: none !important;
}

/* SVGs filter utility overrides for pure contrast on dark canvas environments */
.filter-white {
  filter: invert(1) brightness(2);
}
</style>