<template>
  <div class="contact-page">
    <div class="contact-header">
      <h1 class="fade-in">Contact Us</h1>
      <p class="fade-in delay">
        If you have any questions or need further information,<br>
        please reach out to us using the form below:
      </p>
    </div>
    <div class="contact-form bounce-in">
      <ContactComponent />
    </div>
  </div>
</template>

<script lang="ts">
import ContactComponent from '@/Components/ContactComponent.vue';

export default {
  components: {
    ContactComponent
  }
};
</script>

<style scoped>
.contact-page {
  padding: 30px 10px;
  min-height: 80vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: linear-gradient(120deg, #f093fb 0%, #f5576c 100%);
}

.contact-header {
  text-align: center;
  margin-bottom: 30px;
}

h1 {
  font-size: 2.2rem;
  color: #b31217;
  margin-bottom: 10px;
}

p {
  font-size: 1.1rem;
  color: #444;
  margin-bottom: 10px;
}

.contact-form {
  background: #fff;
  border-radius: 18px;
  box-shadow: 0 6px 24px rgba(241, 91, 181, 0.13);
  padding: 32px 24px;
  min-width: 320px;
  max-width: 400px;
  width: 100%;
}

/* Animation */
.fade-in {
  opacity: 0;
  animation: fadeIn 1s forwards;
}
.fade-in.delay {
  animation-delay: 0.5s;
}
@keyframes fadeIn {
  to { opacity: 1; }
}

.bounce-in {
  animation: bounceIn 0.9s;
}
@keyframes bounceIn {
  0% {
    opacity: 0;
    transform: scale(0.7) translateY(40px);
  }
  60% {
    opacity: 1;
    transform: scale(1.05) translateY(-10px);
  }
  100% {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}
</style>