<script setup>
import { ref, computed, onMounted, onUnmounted } from "vue";
import FriendLinkComment from "@/components/FriendLinkComment.vue";

const drawerVisible = ref(false);
const windowWidth = ref(window.innerWidth);

const handleResize = () => {
  windowWidth.value = window.innerWidth;
};

onMounted(() => {
  window.addEventListener("resize", handleResize);
});

onUnmounted(() => {
  window.removeEventListener("resize", handleResize);
});

// 图标跟随 Drawer 状态
const drawerIcon = computed(() => (drawerVisible.value ? "✖" : "☰"));

// 动态计算 Drawer 宽度
const drawerSize = computed(() => {
  if (windowWidth.value < 768) {
    return '100%';
  } else if (windowWidth.value < 1300) {
    return '90%';
  }
  return '1200px';
});

// 按钮位置动态计算（跟随 Drawer）
const buttonRight = computed(() => {
  if (!drawerVisible.value) return "20px";
  if (windowWidth.value < 768) {
    return "20px";
  }
  const calcWidth = Math.min(1200, windowWidth.value * 0.9);
  return `${calcWidth + 20}px`;
});
</script>

<template>
  <!-- 右侧悬浮按钮（随 Drawer 移动） -->
  <div
      class="float-button fancy-btn"
      :class="{ open: drawerVisible }"
      :style="{ right: buttonRight }"
      @click="drawerVisible = !drawerVisible"
  >
    <span>{{ drawerIcon }}</span>
  </div>
  <!-- Drawer 侧边栏 -->
  <el-drawer
      v-model="drawerVisible"
      title="侧边栏菜单"
      direction="rtl"
      :size="drawerSize"
      :lock-scroll="false"
  >
    <el-card class="drawer-card">
      <!-- 侧边栏组件 默认获取最新 -->
      <FriendLinkComment linkId=""></FriendLinkComment>
    </el-card>
  </el-drawer>
</template>

<style scoped>
.fancy-btn {
  position: fixed;
  top: 50%;
  transform: translateY(-50%);
  z-index: 9999;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: linear-gradient(135deg, #4a90e2, #7b61ff);
  color: #fff;
  font-size: 22px;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: pointer;

  transition:
      right 0.35s cubic-bezier(0.2, 0.8, 0.3, 1),
      transform 0.25s ease,
      box-shadow 0.3s ease,
      background 0.3s ease;

  box-shadow: 0 6px 16px rgba(0,0,0,0.25);
}

.fancy-btn:hover {
  transform: translateY(-50%) scale(1.07);
  box-shadow: 0 12px 26px rgba(0,0,0,0.3);
}

.fancy-btn:active {
  transform: translateY(-50%) scale(0.93);
}

.fancy-btn span {
  display: inline-block;
  transition: transform 0.3s ease;
}

.fancy-btn.open span {
  transform: rotate(90deg);
}

.fancy-btn.open {
  background: linear-gradient(135deg, #ff5f6d, #ffc371);
  box-shadow: 0 8px 22px rgba(255, 95, 109, 0.4);
}

.drawer-card {
  border-radius: 12px;
}

@media (max-width: 768px) {
  .fancy-btn {
    width: 42px;
    height: 42px;
    font-size: 18px;
  }
}
</style>
