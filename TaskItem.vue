<template>
  <div class="task-card">
    <h3>{{ task.title }}</h3>
    <p>{{ task.text }}</p>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  task: {
    title: string
    text: string
  }
}>()
</script>

<style scoped>
.task-card {
  border: 1px solid #ccc;
  padding: 15px;
  margin: 10px 0;
  border-radius: 5px;
}

h3 {
  margin: 0 0 10px 0;
  color: #333;
}

p {
  margin: 0;
  color: #666;
}
</style>