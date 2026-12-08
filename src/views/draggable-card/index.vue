<script setup lang="ts">
import DraggableCard from "@/components/draggableCard/draggableCard.vue";
</script>

<template>
  <div class="draggable-card-container">
    <draggableCard></draggableCard>
  </div>
</template>

<style scoped>
.draggable-card-container {
  width: 100%;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 80px 12px 20px 12px;
  box-sizing: border-box;
}

@media (max-width: 768px) {
  .draggable-card-container {
    padding: 70px 8px 15px 8px;
  }
}
</style>