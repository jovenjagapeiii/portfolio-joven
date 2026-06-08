<script setup>
import { ref } from 'vue';

const projects = ref([
  {
    id: 1,
    title: 'E-commerce API Documentation',
    description: 'Dynamic E-Commerce Workflow Management. The system features dynamic routes for order processing, real-time inventory updates, and secure user authentication. Documented Backend API published publicly using Postman.',
    image: 'https://images.unsplash.com/photo-1557821552-17105176677c?auto=format&fit=crop&w=400&h=250&q=80'
  },
  {
    id: 2,
    title: 'Course Booking API Documentation',
    description: 'RESTful API for managing course enrollments, featuring user registration, authentication, and retrieval of user details. Supports course creation, updates, and student enrollment. Publicly documented using Postman.',
    image: 'https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=400&h=250&q=80'
  },
  {
    id: 3,
    title: 'Course Booking App',
    description: 'A MERN-stack course enrollment system featuring user registration, authentication, and profile management. Authenticated users can create, update, archive, and activate courses seamlessly.',
    image: 'https://images.unsplash.com/photo-1501504905252-473c47e087f8?auto=format&fit=crop&w=400&h=250&q=80'
  },
  {
    id: 4,
    title: 'E-commerce App',
    description: 'MERN E-Commerce Platform featuring dynamic product catalog with filtering and sorting, real-time search, seamless cart updates, secure checkout, and a comprehensive admin dashboard.',
    image: 'https://images.unsplash.com/photo-1472851294608-062f824d29cc?auto=format&fit=crop&w=400&h=250&q=80'
  },
  {
    id: 5,
    title: 'Airline Booking System Mockup',
    description: 'Side Project: Conceptual design showcasing an intuitive UI for flight search, seat selection, and booking confirmation, focusing on user experience and workflow efficiency.',
    image: 'https://images.unsplash.com/photo-1542296332-2e4473faf563?q=80&w=400&h=250&auto=format&fit=crop'
  },
  {
    id: 6,
    title: 'Airline Booking System Prototype',
    description: 'Side Project: Interactive prototype simulating end-to-end airline booking functionalities, including flight search, reservation, payment processing, and real-time ticket management.',
    image: 'https://images.unsplash.com/photo-1544620347-c4fd4a3d5957?auto=format&fit=crop&w=400&h=250&q=80'
  }
]);
</script>

<template>
  <section id="projects" class="py-5">
    <div class="container py-4">
      
      <h2 class="text-center mb-5 display-5 fw-bold text-white">
        My <span class="text-accent">Projects</span>
      </h2>
      
      <div class="row g-4">
        <div v-for="project in projects" :key="project.id" class="col-md-6 col-lg-4">
          <div class="project-card glass-card h-100 overflow-hidden">
            
            <div class="image-wrapper">
              <img :src="project.image" :alt="project.title" class="project-img">
            </div>
            
            <div class="p-4">
              <h3 class="fs-4 fw-bold text-white mb-2">{{ project.title }}</h3>
              <p class="fs-6 text-muted-glass mb-0">{{ project.description }}</p>
            </div>

          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
/* Scoped Style Overrides targeting zero-lag execution paths */
.text-muted-glass {
  color: var(--text-muted) !important;
}

.project-card {
  display: flex;
  flex-direction: column;
  /* Eliminates global hover elevations, scale shifts, or dynamic shadow updates completely */
  transform: none !important;
  transition: none !important;
  box-shadow: none !important;
}

/* Ensure borders match your premium glass configuration exactly */
.rounded-top-24 {
  border-top-left-radius: 23px;
  border-top-right-radius: 23px;
}

.image-wrapper {
  width: 100%;
  height: 220px;
  overflow: hidden;
  background-color: rgba(0, 0, 0, 0.2);
}

.project-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  /* Disable transition hooks on images */
  transition: none !important;
  transform: none !important;
}
</style>