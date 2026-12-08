<template>
  <div class="top-spacer"></div>
  <div class="container">
    <FriendLinkComment linkId="10003"></FriendLinkComment>
  </div>
</template>

<script setup>
import FriendLinkComment from "@/components/FriendLinkComment.vue";
</script>

<style scoped>
.top-spacer { height: 80px; }
.container { width: 95%; margin: 0 auto; max-width: 1400px; }

@media (max-width: 768px) {
  .top-spacer { height: 70px; }
  .container { width: 96%; }
}
</style>
