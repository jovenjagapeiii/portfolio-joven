<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { Notyf } from 'notyf';

const notyf = new Notyf();

const name = ref("");
const email = ref("");
const message = ref("");
const isLoading = ref(false);

const WEB3FORMS_ACCESS_KEY = "870922f6-5638-49ab-898e-e107b2a76106"; 
const subject = "New message from Portfolio Contact Form";

const SITE_KEY = import.meta.env.VITE_RECAPTCHA_SITE_KEY;  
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
    if (!window.grecaptcha) return;
    recaptchaWidgetId.value = window.grecaptcha.render(recaptchaContainer.value, {
        sitekey: SITE_KEY,
        size: 'normal',
        callback: onRecaptchaSuccess,
        'expired-callback': onRecaptchaExpired,
    });
}

function resetRecaptcha() {
    if (recaptchaWidgetId.value !== null) {
        window.grecaptcha.reset(recaptchaWidgetId.value);
        recaptchaToken.value = '';
    }
}

const submitForm = async () => {
    if(!recaptchaToken.value) {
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
    interval = setInterval(() => {
        if (window.grecaptcha && window.grecaptcha.render) {
            renderRecaptcha();
            clearInterval(interval);
        }
    }, 100);
});  

onBeforeUnmount(() => {
    if (interval) clearInterval(interval);
});
</script>

<template>
  <section id="contact" class="py-5">
    <div class="container">
      <h2 class="text-center mb-5 display-5 fw-bold text-white">Connect With <span class="text-accent">Me</span></h2>
      <div class="row g-5">
        <div class="col-lg-6">
          <div class="glass-card p-5 h-100">
            <form @submit.prevent="submitForm">
              <div class="mb-3">
                <label class="form-label small text-uppercase fw-bold text-white">Name</label>
                <input v-model="name" type="text" class="form-control glass-input" placeholder="Your Name" required>
              </div>
              <div class="mb-3">
                <label class="form-label small text-uppercase fw-bold text-white">Email</label>
                <input v-model="email" type="email" class="form-control glass-input" placeholder="email@example.com" required>
              </div>
              <div class="mb-3">
                <label class="form-label small text-uppercase fw-bold text-white">Message</label>
                <textarea v-model="message" class="form-control glass-input" rows="5" placeholder="How can I help you?" required></textarea>
              </div>
              <button type="submit" class="btn btn-primary w-100 py-3 mt-3" :disabled="isLoading">
                {{ isLoading ? "Sending..." : "Send Message" }}
              </button>
              <div class="d-flex justify-content-center mt-3">
                <div ref="recaptchaContainer"></div>
              </div>
            </form>
          </div>
        </div>
        <div class="col-lg-6">
          <div class="d-flex flex-column h-100 gap-4">
            <div class="map-container flex-grow-1 shadow-lg border border-secondary rounded-24 overflow-hidden">
              <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d15061.231745244018!2d121.11375384999998!3d14.3123262!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3397d9bc94d0b28f%3A0x333d0bd40ce425a7!2sMarket%20Area%20Barangay%20Hall!5e1!3m2!1sen!2sph!4v1772549070831!5m2!1sen!2sph" width="600" height="450" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
            </div>
            <div class="glass-card p-4 text-center">
              <h4 class="mb-4 small text-uppercase fw-bold tracking-widest text-white">Digital Presence</h4>
              <div class="d-flex justify-content-center gap-4">
                <a href="https://github.com/jovenjagapeiii" target="_blank" class="social-link shadow">
                  <i class="bi bi-github fs-2"></i>
                </a>
                <a href="https://www.linkedin.com/in/joven-iii-jagape/" target="_blank" class="social-link shadow">
                  <i class="bi bi-linkedin fs-2"></i>
                </a>
                <a href="https://www.facebook.com/jiji.xcl/" class="social-link shadow">
                  <i class="bi bi-facebook fs-2"></i>
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>