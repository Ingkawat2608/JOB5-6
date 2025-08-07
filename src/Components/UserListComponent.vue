<template>
  <ion-page>
    <ion-header translucent>
      <ion-toolbar color="success">
        <ion-title class="center-title">รายชื่อผู้ใช้</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content fullscreen class="center-content">
      <div class="user-list-wrapper">
        <ion-list>
          <ion-item
            v-for="user in users"
            :key="user.id"
            lines="none"
            class="user-item"
            @click="showDetail(user)"
          >
            <div class="avatar-square" slot="start">
              <img :src="user.avatar" :alt="`Avatar ${user.name}`" />
            </div>
            <ion-label>
              <div class="user-name black-font">{{ user.name }}</div>
              <div class="email black-font">{{ user.email }}</div>
            </ion-label>
          </ion-item>
        </ion-list>
      </div>
      <ion-modal :is-open="modalOpen" @didDismiss="modalOpen = false" class="user-modal">
        <ion-content class="ion-padding modal-content">
        </ion-content>
      </ion-modal>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface User {
  id: number
  name: string
  email: string
  avatar: string
}

// เปลี่ยนรูปใหม่ (ตัวอย่าง)
const users = ref<User[]>([
  { id: 1, name: 'สมชาย',   email: 'somchai@example.com',   avatar: 'https://randomuser.me/api/portraits/men/32.jpg' },
  { id: 2, name: 'สมหญิง',  email: 'somying@example.com',  avatar: 'https://randomuser.me/api/portraits/women/44.jpg' },
  { id: 3, name: 'อนันต์',   email: 'anan@example.com',     avatar: 'https://randomuser.me/api/portraits/men/65.jpg' }
])

const modalOpen = ref(false)
const selectedUser = ref<User | null>(null)

function showDetail(user: User) {
  selectedUser.value = user
  modalOpen.value = true
}
</script>

<style scoped>
.center-title {
  width: 100%;
  text-align: center;
  font-weight: bold;
  letter-spacing: 1px;
}
.center-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  min-height: 100%;
  padding-top: 32px;
}
.user-list-wrapper {
  width: 100%;
  max-width: 250px;
  margin: 0 auto;
}
.user-item {
  display: flex;
  align-items: center;
  margin-bottom: 24px;
  background: none;
  box-shadow: none;
  border-radius: 0;
  padding: 0;
}
.avatar-square {
  width: 80px;
  height: 80px;
  border-radius: 12px;
  overflow: hidden;
  background: #222;
  box-shadow: 0 2px 8px #0002;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 0;
  margin-bottom: 8px;
}
.avatar-square img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  display: block;
}
.user-name {
  font-size: 1.6rem;
  font-weight: bold;
  margin-bottom: 4px;
  margin-top: 8px;
}
.email {
  font-size: 1.1rem;
  margin-bottom: 0;
  word-break: break-all;
}
.black-font {
  color: #222 !important;
}
.user-modal::part(backdrop) {
  background: rgba(34, 34, 34, 0.7);
  backdrop-filter: blur(2px);
}
.modal-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100%;
  background: #222;
}
.modal-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 1.5rem;
}
.modal-avatar-square {
  width: 100px;
  height: 100px;
  border-radius: 14px;
  overflow: hidden;
  margin-bottom: 1rem;
  box-shadow: 0 4px 16px #4ec94833;
  background: #222;
  display: flex;
  align-items: center;
  justify-content: center;
}
.modal-avatar-square img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  display: block;
}
.close-btn {
  margin-top: 1.5rem;
  font-weight: bold;
  letter-spacing: 1px;
}
</style>