<template>
  <div>
    <h2>The Guitar Hub</h2>
    <input v-model="newGuitar" placeholder="Add guitar model" />
    <button @click="addGuitar">Add</button>

    <ul>
      <li v-for="(guitar, index) in guitars" :key="index">
        {{ guitar }}
        <button @click="removeGuitar(index)">Remove</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const newGuitar = ref('')
const guitars = ref([])

const saved = localStorage.getItem('guitars')
if (saved) guitars.value = JSON.parse(saved)

watch(guitars, (newVal) => {
  localStorage.setItem('guitars', JSON.stringify(newVal))
}, { deep: true })

function addGuitar() {
  if (newGuitar.value.trim() !== '') {
    guitars.value.push(newGuitar.value.trim())
    newGuitar.value = ''
  }
}

function removeGuitar(index) {
  guitars.value.splice(index, 1)
}
</script>

<style scoped>
button {
  margin-left: 10px;
  cursor: pointer;
}
</style>
