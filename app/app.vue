<script setup>
const myWord = ref("ПРИВЕТ");
</script>

<template>
  <div>
    <h1>{{ myWord }}</h1>
    <ul>
      <li v-for="letter in myWord">
        {{ letter }}
      </li>
    </ul>
  </div>
</template>
