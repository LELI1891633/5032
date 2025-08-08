<template>
  <div>
    <h2>Filtering Arrays</h2>
    <p>Authors born after 1850:</p>
    <div v-for="author in filteredAuthors" :key="author.id" class="author">
      {{ author.name }} ({{ author.birthYear }})
    </div>
  </div>
</template>

<script setup>
import authors from '../assets/json/authors.json'

const filteredAuthors = authors.filter(author => author.birthYear > 1850)
</script>

<style scoped>
.author {
  background: #eee;
  margin: 0.5rem;
  padding: 1rem;
  border-radius: 5px;
}
</style>

