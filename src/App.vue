<script setup>
import { RouterView, useRoute } from 'vue-router'
import { ref, nextTick, onMounted, onUnmounted, watch } from "vue";
import LoginComment from "@/components/login/loginComment.vue";
import router from "@/router/index.js";
import { getUserLoginStore } from "@/stores/counter.js";
import { ElNotification, ElMessage } from "element-plus";

const route = useRoute();

// 在 Vue 实例挂载后隐藏 loading
nextTick (() => {
  const loadingElement = document.getElementById('loading')
  if (loadingElement) {
    loadingElement.style.opacity = '0'
    loadingElement.style.visibility = 'hidden'
  }
})

// 移动端菜单控制
const mobileMenuOpen = ref(false);
const isMobile = ref(window.innerWidth < 768);

const handleResize = () => {
  isMobile.value = window.innerWidth < 768;
  if (!isMobile.value) {
    mobileMenuOpen.value = false;
  }
};

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value;
};

const closeMobileMenu = () => {
  mobileMenuOpen.value = false;
};

watch(route, () => {
  closeMobileMenu();
});

const visible = ref(false);
const menuStyle = ref({});

const menuWidth = 210;
const menuHeight = 200;

const openMenu = (e) => {
  e.preventDefault();

  let x = e.clientX;
  let y = e.clientY;

  const winWidth = window.innerWidth;
  const winHeight = window.innerHeight;

  if (x + menuWidth > winWidth) {
    x = winWidth - menuWidth - 10;
  }

  if (y + menuHeight > winHeight) {
    y = winHeight - menuHeight - 10;
  }

  menuStyle.value = {
    top: y + "px",
    left: x + "px",
  };

  visible.value = true;
};

function closeMenu() {
  visible.value = false;
}

function openDevTools() {
  ElNotification({
    title: "提示",
    message: "无法直接打开 DevTools，请按 F12 或 Ctrl + Shift + I",
    type: "info"
  });
  closeMenu();
}

function refreshPage() {
  location.reload();
}

function goBack() {
  history.back();
}

function goForward() {
  history.forward();
}

function copyURL() {
  navigator.clipboard.writeText(location.href);
  ElMessage.success("已复制当前 URL ✨");
}

function openNewTab() {
  window.open(location.href, "_blank");
}

function viewSource() {
  window.open("view-source:" + location.href, "_blank");
}

onMounted(() => {
  getUserLogin();
  window.addEventListener("resize", handleResize);
});

onUnmounted(() => {
  window.removeEventListener("resize", handleResize);
});

const goUserInfo = () => {
  closeMobileMenu();
  router.push({ path: "/userInfo/index" });
}

const loginCommentRef = ref({})

const userLogin = () => {
  closeMobileMenu();
  loginCommentRef?.value?.init();
}

const userLoginStatus = ref(false)
const userInfo = ref({})

const getUserLogin = () => {
  userInfo.value = $getStore({
    name: "userInfo",
  });
  if (userInfo.value?.id) {
    getUserLoginStore().setUserInfo(userInfo.value);
  }
  userLoginStatus.value = getUserLoginStore().getUserLoginStatus()
}
</script>

<template>
  <div class="background-main">
    <!-- 顶部导航 -->
    <div class="topHeader">
      <div class="header-content">
        <!-- 左边 LOGO -->
        <router-link to="/" class="logo" @click="closeMobileMenu">
          🍓 我的站点
        </router-link>

        <!-- 桌面端导航 -->
        <div class="nav desktop-nav">
          <router-link to="/">
            <span>🏠</span> 首页
          </router-link>
          <router-link to="/downloadCenter/index">
            <span>💾</span> 软件工具下载
          </router-link>
          <router-link to="/code-template/index">
            <span>💻</span> 代码模板库
          </router-link>
          <router-link to="/message/index">
            <span>💬</span> 留言
          </router-link>
          <router-link to="/link/index">
            <span>🔗</span> 友情链接
          </router-link>
          <router-link to="/draggableCard/index">
            <span>🧱</span> 背景墙
          </router-link>

          <div class="user-action" @click="goUserInfo" v-if="userLoginStatus">
            <div class="avatar-box">
              <el-image :src="userInfo.avatar || 'https://i.imgs.ovh/2025/07/29/2AO1n.png'" style="height: 100%; width: 100%; object-fit: cover;" />
            </div>
            <span class="user-name">{{ userInfo.userAccount }}</span>
          </div>
          <div class="user-action" v-else>
            <el-button type="primary" size="small" @click="userLogin">登录/注册</el-button>
          </div>
        </div>

        <!-- 移动端汉堡菜单按钮 -->
        <div class="mobile-toggle" @click="toggleMobileMenu">
          <span class="hamburger-icon" :class="{ 'is-active': mobileMenuOpen }">
            <span></span>
            <span></span>
            <span></span>
          </span>
        </div>
      </div>

      <!-- 移动端下拉菜单 -->
      <transition name="slide-down">
        <div class="mobile-menu" v-show="mobileMenuOpen">
          <router-link to="/" @click="closeMobileMenu">
            <span>🏠</span> 首页
          </router-link>
          <router-link to="/downloadCenter/index" @click="closeMobileMenu">
            <span>💾</span> 软件工具下载
          </router-link>
          <router-link to="/code-template/index" @click="closeMobileMenu">
            <span>💻</span> 代码模板库
          </router-link>
          <router-link to="/message/index" @click="closeMobileMenu">
            <span>💬</span> 留言
          </router-link>
          <router-link to="/link/index" @click="closeMobileMenu">
            <span>🔗</span> 友情链接
          </router-link>
          <router-link to="/draggableCard/index" @click="closeMobileMenu">
            <span>🧱</span> 背景墙
          </router-link>

          <div class="mobile-user-box">
            <div class="user-action-mobile" @click="goUserInfo" v-if="userLoginStatus">
              <div class="avatar-box">
                <el-image :src="userInfo.avatar || 'https://i.imgs.ovh/2025/07/29/2AO1n.png'" style="height: 100%; width: 100%; object-fit: cover;" />
              </div>
              <span class="user-name">{{ userInfo.userAccount }} (个人中心)</span>
            </div>
            <div class="user-action-mobile" v-else>
              <el-button type="primary" size="default" style="width: 100%;" @click="userLogin">登录 / 注册</el-button>
            </div>
          </div>
        </div>
      </transition>
    </div>

    <!-- 路由视图切换 -->
    <transition name="fade-slide" mode="out-in">
      <RouterView />
    </transition>

    <!-- 全局右键菜单 -->
    <transition name="menu-ani">
      <div
          v-show="visible"
          class="cute-menu"
          :style="menuStyle"
      >
        <div class="cute-title">🌸 常用操作</div>

        <div class="cute-item" @click="openDevTools">🛠 打开开发者工具</div>
        <div class="cute-item" @click="refreshPage">🔄 刷新页面</div>

        <div class="cute-item" @click="goBack">⬅ 返回</div>
        <div class="cute-item" @click="goForward">➡ 前进</div>

        <div class="cute-divider"></div>

        <div class="cute-item" @click="copyURL">🔗 复制当前链接</div>
        <div class="cute-item" @click="openNewTab">🆕 在新标签页打开</div>
        <div class="cute-item" @click="viewSource">📄 查看网页源代码</div>
      </div>
    </transition>

    <!-- 登录组件 -->
    <loginComment ref="loginCommentRef"></loginComment>
  </div>
</template>

<style scoped>
.topHeader {
  height: 60px;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background-color: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(10px);
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
  z-index: 1000;
  box-sizing: border-box;
}

.header-content {
  max-width: 1400px;
  height: 100%;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

/* LOGO 部分 */
.logo {
  font-size: 18px;
  font-weight: bold;
  color: #000000;
  text-decoration: none;
  white-space: nowrap;
}

/* 桌面端导航 */
.desktop-nav {
  display: flex;
  align-items: center;
  gap: 16px;
}

.desktop-nav a {
  color: #333;
  text-decoration: none;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 4px;
  white-space: nowrap;
  transition: color 0.3s, transform 0.2s;
}

.desktop-nav a:hover {
  color: #ff6b6b;
  transform: translateY(-2px);
}

.user-action {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-left: 10px;
  cursor: pointer;
}

.avatar-box {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  overflow: hidden;
  border: #ff9400 1px solid;
}

.user-name {
  color: #117000;
  font-size: 14px;
  font-weight: 500;
}

/* 移动端汉堡按钮 */
.mobile-toggle {
  display: none;
  cursor: pointer;
  padding: 8px;
}

.hamburger-icon {
  width: 24px;
  height: 18px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  position: relative;
}

.hamburger-icon span {
  display: block;
  height: 3px;
  width: 100%;
  background-color: #333;
  border-radius: 3px;
  transition: all 0.3s ease;
}

.hamburger-icon.is-active span:nth-child(1) {
  transform: translateY(7.5px) rotate(45deg);
}

.hamburger-icon.is-active span:nth-child(2) {
  opacity: 0;
}

.hamburger-icon.is-active span:nth-child(3) {
  transform: translateY(-7.5px) rotate(-45deg);
}

/* 移动端菜单 */
.mobile-menu {
  display: none;
  flex-direction: column;
  background: rgba(255, 255, 255, 0.96);
  backdrop-filter: blur(12px);
  padding: 12px 20px 20px;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
  border-bottom-left-radius: 16px;
  border-bottom-right-radius: 16px;
}

.mobile-menu a {
  padding: 12px 10px;
  color: #333;
  text-decoration: none;
  font-size: 15px;
  font-weight: 500;
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
  display: flex;
  align-items: center;
  gap: 8px;
}

.mobile-menu a:last-of-type {
  border-bottom: none;
}

.mobile-user-box {
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px solid #eee;
}

.user-action-mobile {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 0;
  cursor: pointer;
}

/* 动画效果 */
.slide-down-enter-active,
.slide-down-leave-active {
  transition: all 0.3s ease;
}

.slide-down-enter-from,
.slide-down-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: all 0.3s ease;
}

.fade-slide-enter-from {
  opacity: 0;
  transform: translateX(15px);
}

.fade-slide-leave-to {
  opacity: 0;
  transform: translateX(-15px);
}

.background-main {
  width: 100%;
  min-height: 100vh;
  overflow-x: hidden;
  background-image: url(@/static/img/bg.jpg);
  background-size: cover;
  background-repeat: no-repeat;
  background-attachment: fixed;
}

.cute-menu {
  position: fixed;
  width: 210px;
  padding: 10px 0;
  border-radius: 16px;
  background: rgba(255, 245, 250, 0.85);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 180, 220, 0.45);
  box-shadow: 0 6px 18px rgba(255, 150, 200, 0.25);
  z-index: 999999;
}

.cute-title {
  padding: 6px 16px 10px;
  font-size: 13px;
  font-weight: bold;
  color: #d14fa2;
}

.cute-item {
  padding: 10px 16px;
  cursor: pointer;
  font-size: 14px;
  color: #c93a8a;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.15s ease;
}

.cute-item:hover {
  background: rgba(255, 220, 235, 0.85);
  padding-left: 22px;
  border-radius: 10px;
}

.cute-divider {
  height: 1px;
  margin: 8px 0;
  background: rgba(255, 160, 220, 0.4);
}

.menu-ani-enter-from {
  opacity: 0;
  transform: scale(0.87);
}
.menu-ani-enter-active {
  transition: all 0.15s ease-out;
}
.menu-ani-enter-to {
  opacity: 1;
  transform: scale(1);
}

.menu-ani-leave-from {
  opacity: 1;
  transform: scale(1);
}
.menu-ani-leave-active {
  transition: all 0.13s ease-in;
}
.menu-ani-leave-to {
  opacity: 0;
  transform: scale(0.9);
}

/* 媒体查询：移动端适配 */
@media (max-width: 900px) {
  .desktop-nav a span {
    display: none;
  }
}

@media (max-width: 768px) {
  .desktop-nav {
    display: none;
  }

  .mobile-toggle {
    display: block;
  }

  .mobile-menu {
    display: flex;
  }
}
</style>

