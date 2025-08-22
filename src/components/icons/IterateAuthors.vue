<template>
  <div>
    <h2>Iterating through Arrays</h2>
    <div v-for="author in authors" :key="author.id" class="author">
      {{ author.name }} ({{ author.birthYear }})
    </div>
  </div>
</template>

<script setup>
import authors from '../assets/json/authors.json'
</script>

<style scoped>
.author {
  background: #eee;
  margin: 0.5rem;
  padding: 1rem;
  border-radius: 5px;
}
</style>
