<template>
  <div class="toggle-message-lab">
    <h1>v-if & v-else</h1>
    <p>Toggle visibility based on a condition.</p>

    <button @click="showMessage = !showMessage">Toggle Message</button>

    <p v-if="showMessage" class="message success">
      ✨ You're a Vue superstar! ✨
    </p>

    <p v-else class="message">
      Click the button to see a message.
    </p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const showMessage = ref(false)
</script>

<style scoped>
.toggle-message-lab {
  padding: 1rem;
}

.message {
  margin-top: 1rem;
  padding: 0.5rem;
  border-radius: 5px;
  font-size: 1.1rem;
}

.success {
  background-color: #e0ffe0;
  border: 1px solid #8bc34a;
  color: #2e7d32;
}
</style>
