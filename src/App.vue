<script lang="ts" setup>
import { ref, watch, watchEffect } from 'vue'

const todoId = ref(1)
const data = ref(null)

watchEffect(async () => {
  const response = await fetch(`https://jsonplaceholder.typicode.com/todos/${todoId.value}`)
  data.value = await response.json()
  console.log(data.value)
})

</script>

<template>
</template>

<style scoped>

</style>