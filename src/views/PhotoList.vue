<template>
  <ion-page>
    <ion-header translucent>
      <ion-toolbar>
        <ion-title>คลังรูปภาพ</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content fullscreen>
      <!-- ใช้ ion-grid ให้ภาพเรียง 2 คอลัมน์บนมือถือ -->
      <ion-grid>
        <ion-row>
          <ion-col size="6" sizeMd="4" v-for="photo in photos" :key="photo.id">
            <!-- ion-img จะทำ lazy-load / placeholder ให้อัตโนมัติ -->
            <ion-img :src="photo.url" :alt="`Photo ${photo.id}`" style="border-radius: 8px;" />
          </ion-col>
        </ion-row>
      </ion-grid>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref } from 'vue';

interface Photo {
  id: number;
  url: string;
}

// picsum.photos ใช้ทดสอบ รูปจริงค่อยเปลี่ยน URL
const photos = ref<Photo[]>(
  Array.from({ length: 12 }, (_, i) => ({
    id: i + 1,
    url: `https://picsum.photos/seed/${i + 1}/600/800`
  }))
);
</script>