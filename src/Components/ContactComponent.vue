<template>
  <div class="contact">
    <h1>
      <span class="icon">📬</span> ติดต่อเรา
    </h1>
    <form @submit.prevent="submitForm">
      <div class="input-group">
        <label for="name">ชื่อ:</label>
        <input type="text" id="name" v-model="name" required placeholder="กรอกชื่อของคุณ" />
      </div>
      <div class="input-group">
        <label for="email">อีเมล:</label>
        <input type="email" id="email" v-model="email" required placeholder="your@email.com" />
      </div>
      <div class="input-group">
        <label for="message">ข้อความ:</label>
        <textarea id="message" v-model="message" required placeholder="พิมพ์ข้อความของคุณ..."></textarea>
      </div>
      <transition name="fade">
        <div v-if="success" class="success-msg">ขอบคุณที่ติดต่อเรา! 🎉</div>
      </transition>
      <button type="submit" :disabled="loading">
        <span v-if="loading" class="loader"></span>
        <span v-else>ส่งข้อความ</span>
      </button>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: '',
      email: '',
      message: '',
      loading: false,
      success: false
    };
  },
  methods: {
    submitForm() {
      this.loading = true;
      this.success = false;
      setTimeout(() => {
        this.loading = false;
        this.success = true;
        // Reset form fields after a short delay
        setTimeout(() => {
          this.name = '';
          this.email = '';
          this.message = '';
          this.success = false;
        }, 2000);
      }, 1200);
    }
  }
};
</script>

<style scoped>
.contact {
  max-width: 420px;
  margin: auto;
  padding: 28px 20px 20px 20px;
  border-radius: 18px;
  background: linear-gradient(120deg, #f9f9f9 80%, #f093fb22 100%);
  box-shadow: 0 6px 24px rgba(241, 91, 181, 0.13);
  animation: popIn 0.8s;
}

@keyframes popIn {
  0% { opacity: 0; transform: scale(0.9);}
  100% { opacity: 1; transform: scale(1);}
}

.contact h1 {
  text-align: center;
  font-size: 1.7rem;
  color: #b31217;
  margin-bottom: 18px;
  letter-spacing: 1px;
}

.icon {
  font-size: 1.5rem;
  vertical-align: middle;
  margin-right: 6px;
}

.input-group {
  margin-bottom: 18px;
  display: flex;
  flex-direction: column;
}

.contact label {
  margin-bottom: 6px;
  color: #b31217;
  font-weight: 500;
}

.contact input,
.contact textarea {
  padding: 10px 12px;
  border: 1.5px solid #f093fb;
  border-radius: 6px;
  font-size: 1rem;
  transition: border 0.2s;
  background: #fff;
  outline: none;
}

.contact input:focus,
.contact textarea:focus {
  border: 1.5px solid #b31217;
  background: #fff7fa;
}

.contact textarea {
  min-height: 70px;
  resize: vertical;
}

.contact button {
  padding: 12px 0;
  background: linear-gradient(90deg, #f093fb 0%, #f5576c 100%);
  color: white;
  border: none;
  border-radius: 25px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 2px 8px #f093fb33;
  transition: background 0.3s, transform 0.2s;
  margin-top: 6px;
  position: relative;
  overflow: hidden;
}

.contact button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.contact button:hover:not(:disabled) {
  background: linear-gradient(90deg, #f5576c 0%, #f093fb 100%);
  transform: scale(1.04);
}

.success-msg {
  color: #28a745;
  background: #eafaf1;
  border-radius: 8px;
  padding: 10px 0;
  margin-bottom: 10px;
  text-align: center;
  font-weight: 500;
  letter-spacing: 0.5px;
  animation: fadeInSuccess 0.7s;
}

@keyframes fadeInSuccess {
  from { opacity: 0; transform: translateY(-10px);}
  to { opacity: 1; transform: translateY(0);}
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

.loader {
  display: inline-block;
  width: 18px;
  height: 18px;
  border: 3px solid #fff;
  border-top: 3px solid #f5576c;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
  vertical-align: middle;
  margin-right: 6px;
}
@keyframes spin {
  to { transform: rotate(360deg);}
}
</style>