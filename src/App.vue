<template>
  <div>{{ amount }}</div>
  <button style="padding: 13px; background-color: lightgreen;"
  @click="handleClick">
  Zähl hoch
  </button>
</template>

<script setup>
let amount =0;
function handleClick() {
  amount = amount +1;
  console.log(amount)
}
</script>
