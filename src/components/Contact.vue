<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { Notyf } from 'notyf';

const notyf = new Notyf();

const name = ref("");
const email = ref("");
const message = ref("");
const isLoading = ref(false);

const WEB3FORMS_ACCESS_KEY = import.meta.env.VITE_WEB3FORMS_ACCESS_KEY || "870922f6-5638-49ab-898e-e107b2a76106"; 
const SITE_KEY = import.meta.env.VITE_RECAPTCHA_SITE_KEY;  
const subject = "New message from Portfolio Contact Form";

const recaptchaContainer = ref(null);
const recaptchaWidgetId = ref(null);
const recaptchaToken = ref('');

function onRecaptchaSuccess(token) {
    recaptchaToken.value = token;
}

function onRecaptchaExpired() {
    recaptchaToken.value = '';
}

function renderRecaptcha() {
    if (!window.grecaptcha || !recaptchaContainer.value) return;
    
    try {
        recaptchaWidgetId.value = window.grecaptcha.render(recaptchaContainer.value, {
            sitekey: SITE_KEY,
            theme: 'dark', 
            size: 'normal',
            callback: onRecaptchaSuccess,
            'expired-callback': onRecaptchaExpired,
        });
    } catch (err) {
        console.error("reCAPTCHA rendering failed:", err);
    }
}

function resetRecaptcha() {
    if (recaptchaWidgetId.value !== null && window.grecaptcha) {
        window.grecaptcha.reset(recaptchaWidgetId.value);
        recaptchaToken.value = '';
    }
}

const submitForm = async () => {
    if (!recaptchaToken.value) {
        notyf.error('Please verify that you are not a robot');
        return;
    }

    isLoading.value = true;

    try {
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
                message: message.value,
                "g-recaptcha-response": recaptchaToken.value 
            })
        });

        const result = await response.json();
        if (result.success) {
            notyf.success("Message Sent!");
            name.value = "";
            email.value = "";
            message.value = "";
        } else {
            notyf.error(result.message || "Failed to submit form.");
        }
    } catch (error) {
        notyf.error("Failed to send message.");
    } finally {
        isLoading.value = false;
        resetRecaptcha();
    }
};

let interval = null;
onMounted(() => {
    if (!SITE_KEY) {
        console.error("reCAPTCHA Site Key is missing. Check your local .env configuration.");
        return;
    }
    
    interval = setInterval(() => {
        if (window.grecaptcha && window.grecaptcha.render) {
            renderRecaptcha();
            clearInterval(interval);
            interval = null;
        }
    }, 100);
});  

onBeforeUnmount(() => {
    if (interval) {
        clearInterval(interval);
        interval = null;
    }
});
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
              
              <div class="d-flex justify-content-center mb-4">
                <div ref="recaptchaContainer" class="recaptcha-holder"></div>
              </div>

              <button type="submit" class="btn btn-primary w-100 py-3 fs-6 fw-semibold" :disabled="isLoading">
                {{ isLoading ? "Sending..." : "Send Message" }}
              </button>
            </form>
          </div>
        </div>
        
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
.tracking-wider {
  letter-spacing: 0.05em;
}
.tracking-widest {
  letter-spacing: 0.1em;
}
.recaptcha-holder {
  min-height: 78px;
  max-width: 100%;
  overflow-x: auto;
}
.map-container {
  min-height: 380px;
}

/* Force disable any remaining inherited transitions or hover shifts 
  locally for the contact view elements 
*/
.glass-card,
.glass-card:hover,
.btn-primary,
.btn-primary:hover,
.social-link,
.social-link:hover {
  transform: none !important;
  transition: none !important;
  box-shadow: none !important;
}
</style>