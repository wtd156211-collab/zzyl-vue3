<template>
  <div>
    <h1>Parent Component</h1>
    <child :message="parentMessage" @message-sent="handleMessage"></child>
  </div>
</template>

<script setup>
import child from './child.vue';

const parentMessage = '来自父组件的消息';
function handleMessage(msg) {
   console.log('接收到了子组件的消息:', msg);
}
</script>