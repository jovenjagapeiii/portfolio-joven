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
      <a class="navbar-brand" href="#landing" @click="closeNavbar">JJIII</a>
      <button 
        class="navbar-toggler border-0 shadow-none" 
        type="button" 
        @click="isNavCollapsed = !isNavCollapsed"
      >
        <span class="bi bi-list text-white fs-1"></span>
      </button>
      
      <div class="collapse navbar-collapse" :class="{ 'show': !isNavCollapsed }" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="#landing" @click="closeNavbar">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="#projects" @click="closeNavbar">Projects</a></li>
          <li class="nav-item"><a class="nav-link" href="#tools" @click="closeNavbar">Tools</a></li>
          <li class="nav-item"><a class="nav-link" href="#contact" @click="closeNavbar">Contact</a></li>
        </ul>
      </div>
    </div>
  </nav>
</template>