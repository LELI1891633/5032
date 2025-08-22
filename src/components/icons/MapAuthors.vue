<template>
  <div>
    <h2>Mapping Arrays</h2>
    <p>Famous works:</p>
    <div v-for="work in allWorks" :key="work.title" class="work">
      {{ work.title }}
    </div>
  </div>
</template>

<script setup>
import authors from '../assets/json/authors.json'

const allWorks = authors.flatMap(author => author.famousWorks)
</script>

<style scoped>
.work {
  background: #eee;
  margin: 0.5rem;
  padding: 1rem;
  border-radius: 5px;
}
</style>

