<script setup>
const onLeftEvent = () => {
  alert(234)
}
</script>

<template>
  <div style="color: white;">
    <span>我是RightA</span>
    <button @click="onLeftEvent">哇哈哈</button>
  </div>
</template>

<style scoped>

</style>