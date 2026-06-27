<script setup>
import { ref } from 'vue'

const isOpen = ref(false)

const branches = ref([
  {
    id: 1,
    name: 'satu',
    huruf: 'A',
  },
  {
    id: 2,
    name: 'dua',
    huruf: 'B',
  },
  {
    id: 3,
    name: 'tiga',
    huruf: 'C',
  }
]);
const selectedBranch = ref(branches.value[0])

const selectBranch = (branch) => {
  selectedBranch.value = branch
  isOpen.value = false
}


</script>

<template>
  <div
  @click="isOpen = !isOpen"
  class="bg-wbg rounded-xl">
  <div class=">

  </div>
  </div>
</template>