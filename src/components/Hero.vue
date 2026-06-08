<script setup>
import avatarImg from '../assets/avatar.jpg';
</script>

<template>
  <section id="landing" class="d-flex align-items-center">
    <div class="container text-center py-5">
      
      <div class="profile-wrapper mb-4">
        <img 
          :src="avatarImg" 
          alt="Joven Jagape III" 
          class="profile-img"
        >
      </div>
      
      <h1 class="responsive-heading fw-bold text-white mb-2">Joven Jagape III</h1>
      <p class="lead fs-2 text-accent mb-4 fw-semibold tracking-wide">Full Stack Web Developer</p>
      
      <p class="lead mx-auto max-width-600 fs-5 lh-base text-muted-glass">
        I am a Full-Stack Developer and Zuitt Coding Bootcamp graduate with a focus on the MERN stack. 
        As an AI-augmented developer, I leverage generative AI tools to accelerate the software development life cycle, 
        delivering high-performance web systems and elegant user interfaces.
      </p>
      
      <div class="mt-5">
        <a href="#projects" class="btn btn-primary btn-lg px-5 py-3 fs-6 fw-semibold">View My Work</a>
      </div>

    </div>
  </section>
</template>

<style scoped>
#landing {
  min-height: 100vh;
  padding-top: 80px;
}

.text-muted-glass {
  color: var(--text-muted) !important;
}

.tracking-wide {
  letter-spacing: 0.02em;
}

.responsive-heading {
  font-size: clamp(2.5rem, 6vw, 4.5rem);
  line-height: 1.1;
}

/* Static Profile Picture Layout Rules (No-Animation Engine) */
.profile-img {
  width: 180px;
  height: 180px;
  max-width: 100%;
  
  object-fit: cover;
  border-radius: 50% !important;
  border: 4px solid var(--accent-violet);
  box-shadow: 0 0 30px var(--accent-glow);
  
  /* All hover scaling transitions and will-change optimization hints removed to eliminate thread bottlenecks */
  transform: none !important;
  transition: none !important;
}

/* Mobile responsive constraints */
@media (max-width: 767.98px) {
  .profile-img {
    width: 140px;
    height: 140px;
    border-width: 3px;
  }
  .lead.fs-2 {
    font-size: 1.5rem !important;
  }
}
</style>