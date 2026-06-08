<script setup>
import { ref, onMounted } from 'vue';
import { Notyf } from 'notyf';

const notyf = new Notyf();

const name = ref("");
const email = ref("");
const message = ref("");
const isLoading = ref(false);

// Reference link directly to the widget element
const recaptchaWidget = ref(null);
let widgetId = null;

const WEB3FORMS_ACCESS_KEY = "870922f6-5638-49ab-898e-e107b2a76106"; 
const RECAPTCHA_SITE_KEY = import.meta.env.VITE_RECAPTCHA_SITE_KEY;
const subject = "New message from Portfolio Contact Form";

// Safely render the checkbox once the component mounts
onMounted(() => {
  const checkGrecaptcha = setInterval(() => {
    if (window.grecaptcha && window.grecaptcha.render) {
      clearInterval(checkGrecaptcha);
      
      // Explicitly bind the client instance to our element
      widgetId = window.grecaptcha.render(recaptchaWidget.value, {
        sitekey: RECAPTCHA_SITE_KEY,
        theme: 'dark'
      });
    }
  }, 100); // Check every 100ms if script finished loading
});

const submitForm = async () => {
  isLoading.value = true;

  if (!window.grecaptcha || widgetId === null) {
    notyf.error("reCAPTCHA widget hasn't loaded completely. Please wait.");
    isLoading.value = false;
    return;
  }

  // 1. Target the specific explicit client instance we rendered
  const captchaResponse = window.grecaptcha.getResponse(widgetId);

  if (!captchaResponse) {
    notyf.error("Please verify that you are not a robot.");
    isLoading.value = false;
    return;
  }

  try {
    // 2. Submit payload over to Web3Forms
    const response = await fetch("https://api.web3forms.com/submit", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Accept: "application/json"
      },
      body: JSON.stringify({
        access_key: WEB3FORMS_ACCESS_KEY,
        subject: subject,
        name: name.value,
        email: email.value,
        message: message.value
      })
    });

    const result = await response.json();
    
    if (result.success) {
      notyf.success("Message Sent Successfully!");
      name.value = "";
      email.value = "";
      message.value = "";
      
      // Reset our exact widget instance
      window.grecaptcha.reset(widgetId);
    } else {
      notyf.error(result.message || "Failed to submit form.");
    }
  } catch (error) {
    console.error("Submission Error:", error);
    notyf.error("An error occurred while sending the message.");
  } finally {
    isLoading.value = false;
  }
};
</script>

<template>
  <section id="contact" class="py-5">
    <div class="container py-4">
      <h2 class="text-center mb-2 display-5 fw-bold text-white">
        Connect With <span class="text-accent">Me</span>
      </h2>
      <p class="text-center mb-5 text-white-50 fs-6 mx-auto max-width-600">
        Have a question or want to work together? Drop me a message and I'll get back to you as soon as possible.
      </p>
      
      <div class="row g-4 g-lg-5 align-items-stretch">
        <div class="col-lg-6 col-xl-5">
          <div class="glass-card p-4 p-md-5 h-100 d-flex flex-column justify-content-center">
            
            <form @submit.prevent="submitForm">
              <div class="mb-3">
                <label class="form-label small text-uppercase fw-bold text-white tracking-wider mb-2">Name</label>
                <input v-model="name" type="text" class="form-control glass-input fs-6 text-white" placeholder="Your Name" required>
              </div>
              
              <div class="mb-3">
                <label class="form-label small text-uppercase fw-bold text-white tracking-wider mb-2">Email Address</label>
                <input v-model="email" type="email" class="form-control glass-input fs-6 text-white" placeholder="email@example.com" required>
              </div>
              
              <div class="mb-4">
                <label class="form-label small text-uppercase fw-bold text-white tracking-wider mb-2">Message</label>
                <textarea v-model="message" class="form-control glass-input fs-6 text-white" rows="5" placeholder="How can I help you?" required></textarea>
              </div>

              <!-- Ref element targeted directly by grecaptcha.render -->
              <div class="mb-4 d-flex justify-content-center">
                <div ref="recaptchaWidget"></div>
              </div>

              <button type="submit" class="btn btn-primary w-100 py-3 fs-6 fw-semibold" :disabled="isLoading">
                {{ isLoading ? "Sending..." : "Send Message" }}
              </button>
            </form>

          </div>
        </div>
        
        <!-- Rest of your iframe map setup remains untouched -->
        <div class="col-lg-6 col-xl-7">
          <div class="d-flex flex-column h-100 gap-4">
            <div class="map-container flex-grow-1 shadow-lg border border-secondary rounded-24 overflow-hidden position-relative">
              <iframe 
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d61854.71217032174!2d121.06646199999999!3d14.281313!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3397d8482594454d%3A0x6b4458d3cb009088!2sSanta%20Rosa%2C%20Laguna!5e0!3m2!1sen!2sph!4v1717870000000!5m2!1sen!2sph" 
                class="w-100 h-100 border-0"
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
            </div>
            
            <div class="glass-card p-4 text-center">
              <h4 class="mb-3 small text-uppercase fw-bold tracking-widest text-white">Digital Presence</h4>
              <div class="d-flex justify-content-center gap-3">
                <a href="https://github.com/jovenjagapeiii" target="_blank" rel="noopener" class="social-link" title="GitHub Profile">
                  <i class="bi bi-github"></i>
                </a>
                <a href="https://www.linkedin.com/in/joven-iii-jagape/" target="_blank" rel="noopener" class="social-link" title="LinkedIn Profile">
                  <i class="bi bi-linkedin"></i>
                </a>
                <a href="https://www.facebook.com/jiji.xcl/" target="_blank" rel="noopener" class="social-link" title="Facebook Profile">
                  <i class="bi bi-facebook"></i>
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.tracking-wider { letter-spacing: 0.05em; }
.tracking-widest { letter-spacing: 0.1em; }
.map-container { min-height: 380px; }

.form-control.glass-input {
  background-color: rgba(255, 255, 255, 0.03) !important;
  border: 1px solid var(--glass-border, rgba(255, 255, 255, 0.06)) !important;
  color: #ffffff !important;
}
.form-control.glass-input::placeholder { color: rgba(255, 255, 255, 0.4) !important; }
.form-control.glass-input:focus {
  background-color: rgba(255, 255, 255, 0.07) !important;
  border-color: var(--accent-violet, #a855f7) !important;
  box-shadow: 0 0 15px rgba(168, 85, 247, 0.25) !important;
}

.glass-card, .glass-card:hover, .btn-primary, .btn-primary:hover, .social-link, .social-link:hover {
  transform: none !important;
  transition: none !important;
  box-shadow: none !important;
}
</style>