<template>
  <div class="info-container pop-in">
    <h1>🎉 กิจกรรมที่น่าสนใจสำหรับนักเรียน</h1>
    <p class="desc">ยินดีต้อนรับสู่หน้าข้อมูลกิจกรรมนักเรียน! ที่นี่มีกิจกรรมหลากหลายให้คุณได้เลือกตามความสนใจ</p>
    <h2>กิจกรรมที่เปิดรับสมัคร:</h2>
    <ul>
      <li class="activity"><span>🎨</span> ชมรมศิลปะ</li>
      <li class="activity"><span>🔬</span> งานวิทยาศาสตร์</li>
      <li class="activity"><span>🏆</span> ทีมกีฬา</li>
      <li class="activity"><span>🎵</span> วงดนตรี</li>
      <li class="activity"><span>🎭</span> ชมรมการแสดง</li>
       <li><router-link to="/users">รายชื่อผู้ใช้</router-link></li>
        <li><router-link to="/photos">คลังรูปภาพ</router-link></li>
        <li><router-link to="/camera">ถ่ายรูป</router-link></li>
    </ul>
    <p class="join-msg bounce-in">✨ มาร่วมค้นหาความสนใจและพบเพื่อนใหม่กับเรา! ✨</p>
    <VisitorCounter />
  </div>
</template>

<script setup lang="ts">
import VisitorCounter from '@/Components/VisitorCounter.vue';
</script>

<style scoped>
.info-container {
  padding: 28px 20px;
  background: linear-gradient(120deg, #f9f9f9 80%, #a8edea22 100%);
  border-radius: 16px;
  box-shadow: 0 6px 24px rgba(26,41,128,0.10);
  max-width: 480px;
  margin: auto;
  text-align: center;
  animation: popIn 0.8s;
}

@keyframes popIn {
  0% { opacity: 0; transform: scale(0.95);}
  100% { opacity: 1; transform: scale(1);}
}

h1 {
  color: #1a2980;
  font-size: 2rem;
  margin-bottom: 10px;
  letter-spacing: 1px;
}

.desc {
  color: #555;
  margin-bottom: 18px;
  font-size: 1.08em;
}

h2 {
  color: #4b006e;
  margin-bottom: 10px;
  font-size: 1.2em;
}

ul {
  list-style-type: none;
  padding: 0;
  margin-bottom: 18px;
}

.activity {
  margin: 8px 0;
  font-size: 1.08em;
  background: #e0c3fc33;
  border-radius: 8px;
  padding: 8px 0;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  transition: background 0.3s, transform 0.2s;
  cursor: pointer;
  animation: fadeInUp 0.7s;
}

.activity:hover {
  background: #fed6e3cc;
  transform: scale(1.04);
}

.activity span {
  font-size: 1.3em;
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(16px);}
  to { opacity: 1; transform: translateY(0);}
}

.join-msg {
  color: #28a745;
  background: #eafaf1;
  border-radius: 8px;
  padding: 10px 0;
  margin-top: 10px;
  font-weight: 500;
  letter-spacing: 0.5px;
  animation: bounceIn 1s;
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