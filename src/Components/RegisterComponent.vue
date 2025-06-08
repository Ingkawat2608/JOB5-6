<template>
  <div class="register pop-in">
    <h1>📝 สมัครเข้าร่วมกิจกรรม</h1>
    <form @submit.prevent="handleSubmit">
      <div class="input-group">
        <label for="name">ชื่อ:</label>
        <input type="text" id="name" v-model="formData.name" required placeholder="กรอกชื่อของคุณ" />
      </div>
      <div class="input-group">
        <label for="email">อีเมล:</label>
        <input type="email" id="email" v-model="formData.email" required placeholder="your@email.com" />
      </div>
      <div class="input-group">
        <label for="activity">เลือกกิจกรรม:</label>
        <select id="activity" v-model="formData.activity" required>
          <option value="" disabled>เลือกกิจกรรม</option>
          <option value="sports">🏆 กีฬา</option>
          <option value="music">🎵 ดนตรี</option>
          <option value="art">🎨 ศิลปะ</option>
          <option value="science">🔬 วิทยาศาสตร์</option>
        </select>
      </div>
      <button type="submit" class="register-btn">สมัครสมาชิก</button>
    </form>
    <transition name="fade">
      <div v-if="successMessage" class="success-message bounce-in">{{ successMessage }}</div>
    </transition>
  </div>
</template>

<script lang="ts">
import { defineComponent, ref } from 'vue';

export default defineComponent({
  name: 'RegisterComponent',
  setup() {
    const formData = ref({
      name: '',
      email: '',
      activity: ''
    });
    const successMessage = ref('');

    const handleSubmit = () => {
      let activityLabel = '';
      switch (formData.value.activity) {
        case 'sports': activityLabel = 'กีฬา'; break;
        case 'music': activityLabel = 'ดนตรี'; break;
        case 'art': activityLabel = 'ศิลปะ'; break;
        case 'science': activityLabel = 'วิทยาศาสตร์'; break;
        default: activityLabel = '';
      }
      successMessage.value = `🎉 สมัคร ${activityLabel} สำเร็จแล้ว ขอบคุณคุณ ${formData.value.name}!`;
      formData.value = { name: '', email: '', activity: '' };
      setTimeout(() => {
        successMessage.value = '';
      }, 2200);
    };

    return {
      formData,
      successMessage,
      handleSubmit
    };
  }
});
</script>

<style scoped>
.register {
  max-width: 400px;
  margin: auto;
  padding: 28px 20px 20px 20px;
  border-radius: 18px;
  background: linear-gradient(120deg, #f9f9f9 80%, #f6d36522 100%);
  box-shadow: 0 6px 24px rgba(243, 156, 18, 0.13);
  animation: popIn 0.8s;
}

@keyframes popIn {
  0% { opacity: 0; transform: scale(0.95);}
  100% { opacity: 1; transform: scale(1);}
}

h1 {
  text-align: center;
  font-size: 1.7rem;
  color: #d35400;
  margin-bottom: 18px;
  letter-spacing: 1px;
}

.input-group {
  margin-bottom: 18px;
  display: flex;
  flex-direction: column;
}

label {
  margin-bottom: 6px;
  color: #d35400;
  font-weight: 500;
}

input,
select {
  padding: 10px 12px;
  border: 1.5px solid #f6d365;
  border-radius: 6px;
  font-size: 1rem;
  transition: border 0.2s;
  background: #fff;
  outline: none;
}

input:focus,
select:focus {
  border: 1.5px solid #d35400;
  background: #fff7ea;
}

.register-btn {
  padding: 12px 0;
  background: linear-gradient(90deg, #f6d365 0%, #fda085 100%);
  color: white;
  border: none;
  border-radius: 25px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 2px 8px #f6d36533;
  transition: background 0.3s, transform 0.2s;
  margin-top: 6px;
  position: relative;
  overflow: hidden;
}

.register-btn:hover {
  background: linear-gradient(90deg, #fda085 0%, #f6d365 100%);
  transform: scale(1.04);
}

.success-message {
  margin-top: 20px;
  color: #28a745;
  background: #eafaf1;
  border-radius: 8px;
  padding: 10px 0;
  text-align: center;
  font-weight: 500;
  letter-spacing: 0.5px;
  animation: bounceIn 1s;
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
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