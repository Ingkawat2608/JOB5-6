<template>
  <div class="info-page">
    <div class="info-header">
      <h1 class="fade-in">ข้อมูลกิจกรรมที่น่าสนใจสำหรับนักเรียน</h1>
      <p class="fade-in delay">กิจกรรมหลากหลายที่ช่วยเสริมสร้างทักษะและประสบการณ์ใหม่ ๆ</p>
    </div>
    <div class="info-content bounce-in">
      <InfoComponent />
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue';
import InfoComponent from '../Components/InfoComponent.vue';

export default defineComponent({
  components: {
    InfoComponent
  }
});
</script>

<style scoped>
.info-page {
  padding: 30px 10px;
  min-height: 80vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
}

.info-header {
  text-align: center;
  margin-bottom: 30px;
}

h1 {
  font-size: 2.1rem;
  color: #1a2980;
  margin-bottom: 10px;
}

p {
  font-size: 1.1rem;
  color: #444;
  margin-bottom: 10px;
}

.info-content {
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 6px 24px rgba(26,41,128,0.10);
  padding: 28px 20px;
  min-width: 320px;
  max-width: 500px;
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