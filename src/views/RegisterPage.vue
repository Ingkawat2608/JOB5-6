<template>
  <div class="register-page">
    <div class="register-header">
      <h1 class="fade-in">สมัครเข้าร่วมกิจกรรม</h1>
      <p class="fade-in delay">กรอกข้อมูลเพื่อเป็นส่วนหนึ่งของกิจกรรมดี ๆ สำหรับนักเรียน</p>
    </div>
    <div class="register-form bounce-in">
      <RegisterComponent />
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue';
import RegisterComponent from '../Components/RegisterComponent.vue';

export default defineComponent({
  name: 'RegisterPage',
  components: {
    RegisterComponent
  }
});
</script>

<style scoped>
.register-page {
  padding: 30px 10px;
  min-height: 80vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: linear-gradient(120deg, #f6d365 0%, #fda085 100%);
}

.register-header {
  text-align: center;
  margin-bottom: 30px;
}

h1 {
  font-size: 2.2rem;
  color: #d35400;
  margin-bottom: 10px;
}

p {
  font-size: 1.1rem;
  color: #555;
  margin-bottom: 10px;
}

.register-form {
  background: #fff;
  border-radius: 18px;
  box-shadow: 0 6px 24px rgba(243, 156, 18, 0.13);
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