<script setup lang="ts">
import { ref } from 'vue'

const target = ref(null);
const text = ref('');
const color = ref();
const backgroundColor = ref();

</script>

<template>
  <div ref="target" class="grid">
    <img src="@/assets/hash-img.svg" />
    <input type="text" v-model="text" />
    <input type="color" v-model="color" class="w-5 h-5 border-none rounded-1/2 outline-none cursor-pointer" />
    <input type="color" v-model="backgroundColor">
    <div :style="{ backgroundColor, color }">
      <span>#</span>
      <span>{{ text }}</span>
    </div>
  </div>
</template>

<style scoped>
.container {
  /* Custom styles for the color picker popup */
  .color-picker::-webkit-color-swatch-wrapper {
    padding: 0;
  }

}
</style>
