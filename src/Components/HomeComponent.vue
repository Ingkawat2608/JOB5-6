<template>
  <div class="home">
    <h1 class="fade-in">ยินดีต้อนรับสู่กิจกรรมนักเรียน</h1>
    <p class="fade-in delay">สำรวจหลากหลายกิจกรรมและค้นหาสิ่งที่คุณชอบ!</p>
    <div class="links bounce-in">
      <router-link to="/info" class="nav-btn info">
        <span>📚</span> ดูข้อมูลกิจกรรม
      </router-link>
      <router-link to="/register" class="nav-btn register">
        <span>📝</span> สมัครเข้าร่วมกิจกรรม
      </router-link>
      <router-link to="/contact" class="nav-btn contact">
        <span>✉️</span> ติดต่อเรา
      </router-link>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue';

export default defineComponent({
  name: 'HomeComponent',
});
</script>

<style scoped>
.home {
  text-align: center;
  margin-top: 50px;
  animation: popIn 0.8s;
}

@keyframes popIn {
  0% { opacity: 0; transform: scale(0.95);}
  100% { opacity: 1; transform: scale(1);}
}

h1 {
  font-size: 2.5em;
  color: #4b006e;
  margin-bottom: 12px;
  letter-spacing: 1px;
}

p {
  font-size: 1.2em;
  color: #666;
  margin-bottom: 30px;
}

.links {
  display: flex;
  justify-content: center;
  gap: 18px;
  margin-top: 10px;
}

.nav-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 12px 26px;
  border-radius: 22px;
  font-size: 1.08em;
  font-weight: 500;
  text-decoration: none;
  background: linear-gradient(90deg, #e0c3fc 0%, #8ec5fc 100%);
  color: #4b006e;
  box-shadow: 0 2px 10px #e0c3fc44;
  transition: background 0.3s, transform 0.2s, color 0.2s;
  border: none;
  cursor: pointer;
  position: relative;
  overflow: hidden;
}

.nav-btn span {
  font-size: 1.2em;
}

.nav-btn.info:hover {
  background: linear-gradient(90deg, #a8edea 0%, #fed6e3 100%);
  color: #1a2980;
  transform: translateY(-3px) scale(1.04);
}

.nav-btn.register:hover {
  background: linear-gradient(90deg, #f6d365 0%, #fda085 100%);
  color: #d35400;
  transform: translateY(-3px) scale(1.04);
}

.nav-btn.contact:hover {
  background: linear-gradient(90deg, #f093fb 0%, #f5576c 100%);
  color: #b31217;
  transform: translateY(-3px) scale(1.04);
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