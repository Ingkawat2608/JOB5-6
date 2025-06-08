<template>
  <div class="home-page">
    <div class="welcome-section">
      <h1 class="fade-in">ยินดีต้อนรับสู่กิจกรรมสำหรับนักเรียน!</h1>
      <p class="fade-in delay">ค้นหากิจกรรมที่คุณสนใจและเข้าร่วมกับเพื่อน ๆ ได้เลย</p>
      <button class="join-btn bounce" @click="goToRegister">สมัครสมาชิก</button>
    </div>
    <HomeComponent />
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue';
import { useRouter } from 'vue-router';
import HomeComponent from '@/Components/HomeComponent.vue';

export default defineComponent({
  name: 'HomePage',
  components: {
    HomeComponent
  },
  setup() {
    const router = useRouter();
    const goToRegister = () => {
      router.push('/register');
    };
    return { goToRegister };
  }
});
</script>

<style scoped>
.home-page {
  padding: 20px;
  min-height: 80vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: linear-gradient(135deg, #e0c3fc 0%, #8ec5fc 100%);
}

.welcome-section {
  margin-bottom: 30px;
  text-align: center;
}

h1 {
  font-size: 2.5rem;
  color: #4b006e;
  margin-bottom: 10px;
}

p {
  font-size: 1.2rem;
  color: #333;
  margin-bottom: 20px;
}

.join-btn {
  background: #7f53ac;
  color: #fff;
  border: none;
  padding: 12px 32px;
  border-radius: 25px;
  font-size: 1.1rem;
  cursor: pointer;
  transition: background 0.3s, transform 0.2s;
  box-shadow: 0 4px 14px rgba(127,83,172,0.15);
}

.join-btn:hover {
  background: #5e338c;
  transform: scale(1.07);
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

.bounce {
  animation: bounce 1.2s infinite alternate;
}
@keyframes bounce {
  0% { transform: translateY(0);}
  100% { transform: translateY(-8px);}
}
</style>