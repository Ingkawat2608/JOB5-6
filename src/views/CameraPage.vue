<template>
  <div style="text-align:center; margin-top:2rem;">
    <h1>Camera Page</h1>
    <video ref="video" autoplay playsinline width="320" height="240" style="border-radius:12px; border:2px solid #4ec948;"></video>
    <br>
    <button @click="takePhoto" style="margin:1rem 0; padding:0.7rem 1.5rem; font-size:1.1rem; border-radius:8px; background:#4ec948; color:#fff; border:none; cursor:pointer;">
      ถ่ายรูป
    </button>
    <br>
    <img v-if="photo" :src="photo" alt="ถ่ายรูปแล้ว" width="320" height="240" style="border-radius:12px; border:2px solid #3880ff;" />
    <br v-if="photo">
    <button v-if="photo" @click="deletePhoto" style="margin-bottom:1rem; padding:0.5rem 1.2rem; border-radius:8px; background:#ff4e4e; color:#fff; border:none; cursor:pointer;">
      ลบรูปภาพ
    </button>
    <hr style="margin:2rem 0;">
    <div>
      <h2>ตำแหน่งปัจจุบัน</h2>
      <div v-if="lat !== null && lng !== null">
        <b>Latitude:</b> {{ lat }}<br>
        <b>Longitude:</b> {{ lng }}
      </div>
      <div v-else>
        <i>ไม่สามารถดึงพิกัดได้</i>
      </div>
      <button @click="getLocation" style="margin-top:1rem; padding:0.5rem 1.2rem; border-radius:8px; background:#3880ff; color:#fff; border:none; cursor:pointer;">
        รีเฟรชพิกัด
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';

const video = ref<HTMLVideoElement | null>(null);
const photo = ref<string | null>(localStorage.getItem('camera-photo'));

const lat = ref<number | null>(null);
const lng = ref<number | null>(null);

function getLocation() {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(
      (pos) => {
        lat.value = pos.coords.latitude;
        lng.value = pos.coords.longitude;
      },
      () => {
        lat.value = null;
        lng.value = null;
      }
    );
  } else {
    lat.value = null;
    lng.value = null;
  }
}

onMounted(async () => {
  // Camera
  if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
    const stream = await navigator.mediaDevices.getUserMedia({ video: true });
    if (video.value) {
      video.value.srcObject = stream;
    }
  }
  // Get location on load
  getLocation();
});

function takePhoto() {
  if (!video.value) return;
  const canvas = document.createElement('canvas');
  canvas.width = 320;
  canvas.height = 240;
  const ctx = canvas.getContext('2d');
  if (ctx) {
    ctx.drawImage(video.value, 0, 0, 320, 240);
    const dataUrl = canvas.toDataURL('image/png');
    photo.value = dataUrl;
    localStorage.setItem('camera-photo', dataUrl);
  }
}

function deletePhoto() {
  photo.value = null;
  localStorage.removeItem('camera-photo');
}
</script>