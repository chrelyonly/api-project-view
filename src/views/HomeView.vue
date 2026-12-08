<template>
  <!-- 顶部预留空间 -->
  <div class="top-spacer"></div>
  <div class="container">
    <!-- 功能导航 -->
    <el-card class="wrapper animate__animated animate__fadeInUp">
      <h2 class="title">🔧 功能导航</h2>
      <el-row :gutter="16">
        <el-col
            v-for="(item, index) in option.featureList"
            :key="index"
            :xs="24"
            :sm="12"
            :md="8"
            :lg="6"
            style="margin-top: 10px"
        >
          <div class="card animate__animated animate__fadeIn" @click="goPath(item)">
            <div class="card-header">
              <h3>{{ item.name }}</h3>
            </div>
            <div class="card-body">
              <p>{{ item.content }}</p>
            </div>
            <div class="card-footer">
              <span class="status">{{ item.status === 1 ? '🟢 正常' : '🔴 异常' }}</span>
              <span class="date">⏳ {{ item.updateTime }}</span>
            </div>
          </div>
        </el-col>
      </el-row>
    </el-card>

    <!-- API 列表 -->
    <el-card class="wrapper animate__animated animate__fadeInUp">
      <h2 class="title">🚀 API 接口</h2>

      <p align="center">
        <a href="https://api.chrelyonly.cn" target="_blank">
          <img alt="chrelyonly!" src="https://api.chrelyonly.cn/moe-counter-api/@api.chrelyonly.cn?name=api.chrelyonly.cn&theme=rule34" style="max-width: 100%; height: auto;">
        </a>
      </p>

      <div class="search-box">
        <el-input style="text-align: center" placeholder="输入搜索关键词" show-word-limit v-model="option.searchKey" @keyup.enter.native="handleEnter"></el-input>
      </div>

      <el-row :gutter="16" v-loading="option.tableLoading">
        <el-col
            v-for="(item, index) in option.apiData"
            :key="index"
            :xs="24"
            :sm="12"
            :md="8"
            :lg="6"
            style="margin-top: 10px"
        >
          <div class="card animate__animated animate__fadeIn" @click="goDetail(item)">
            <div class="card-header">
              <h3>{{ item.name }}</h3>
            </div>
            <div class="card-body">
              <p>{{ item.content }}</p>
            </div>
            <div class="card-footer">
              <span v-if="item?.apiConfig?.countNumber">调用次数: {{ item?.apiConfig?.countNumber }}</span>
              <span v-else>调用次数: 0</span>
              <span class="date">⏳ {{ item?.apiConfig?.updateTime ?? item.updateTime }}</span>
            </div>
          </div>
        </el-col>
        <!-- 🔽 没有数据时显示 -->
        <el-col v-if="!option.tableLoading && option.apiData.length === 0" :span="24">
          <div style="text-align: center; padding: 40px; color: #999;">
            <el-empty description="暂无数据"></el-empty>
          </div>
        </el-col>
      </el-row>
      <el-row :gutter="20">
        <el-col style="margin-top: 15px; text-align: center;">
          <el-pagination
              background
              layout="prev, pager, next"
              :total="option.pages.total"
              :page-size="option.pages.pageSize"
              v-model:current-page="option.pages.currentPage"
              style="margin-bottom: 15px; display: inline-flex; flex-wrap: wrap; justify-content: center;"
              @change="pagesChange"
          />
        </el-col>
      </el-row>
    </el-card>

    <!-- 赞助者列表 -->
    <el-card class="wrapper animate__animated animate__fadeInUp">
      <h2 class="title">💖 特别赞助</h2>
      <el-row :gutter="16">
        <el-col
            v-for="(item, index) in option.sponsorData"
            :key="index"
            :xs="12"
            :sm="8"
            :md="6"
            :lg="4"
            style="margin-top: 10px"
        >
          <div class="sponsor-card animate__animated animate__zoomIn">
            <h3 class="sponsor-name">{{ item.name }}</h3>
            <el-image
                :src="item.avatar"
                class="sponsor-avatar animate__animated animate__pulse"
            ></el-image>
            <h3 class="sponsor-money">💰 {{ item.money }}</h3>
          </div>
        </el-col>
      </el-row>
    </el-card>

    <el-card class="wrapper animate__animated animate__fadeInUp">
      <h2 class="title">🌟 底部导航</h2>
    </el-card>

    <!-- 侧边栏 -->
    <homeSidebar></homeSidebar>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import {ElNotification} from "element-plus";
import {usePageStore} from "@/stores/counter.js";
import HomeSidebar from "@/components/sidebar/homeSidebar.vue";
const router = useRouter();
const option = ref({
  searchKey: undefined,
  tableLoading: false,
  apiData: [],
  pages:{
    pageSize:20,
    currentPage: usePageStore().currentPage,
    total:0,
  },
  sponsorData: [],
  featureList: [
    {
      name: '创意头像表情包制作',
      content: '头像表情包制作',
      path: '/emoji-app',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: '都来给我听音乐',
      content: '你听不听啊',
      path: 'https://music-app.chrelyonly.cn',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: '自签ssl证书',
      content: '草莓也在用的ssl签名工具',
      path: 'https://sign-ssl.chrelyonly.cn',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: '安卓签名证书',
      content: '草莓也在用的安卓签名工具',
      path: 'https://sign-android.chrelyonly.cn',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: '论坛',
      content: '你来评论看看',
      path: 'https://bbs.chrelyonly.cn',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: '自用图床',
      content: '通过minio搭建,定时7天删除',
      path: 'https://image-hosting.chrelyonly.cn',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: 'oauth2授权中心',
      content: 'oauth2授权中心通用',
      path: 'https://oauth2.chrelyonly.cn',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: '浏览器自动化API',
      content: '带用户配置文件',
      path: 'https://docs.apipost.net/docs/detail/6e4132d7a872000?target_id=a84e22db640e1',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: '文字转语音',
      content: '语音合成器',
      path: 'https://docs.apipost.net/docs/detail/6d449f2cd470000?locale=zh-cn&target_id=140a868932c004',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: '莓莓修仙',
      content: '入我莓灵宗,修一场自在仙途',
      path: 'https://cultivation.chrelyonly.cn',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: 'docker镜像库',
      content: 'docker镜像库,',
      path: 'https://docker.chrelyonly.cn',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: '自搭建临时邮箱',
      content: '自搭建临时邮箱,',
      path: '#',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },
    {
      name: '更多功能',
      content: 'AI,镜像站,进群问吧,有些就一个接口',
      path: '#',
      // 1vue路由跳转,  2路径跳转
      jumpType:2,
      status: 1,
    },

  ]
});
const goPath = (item) => {
  // 1vue路由跳转,  2路径跳转
  if (item.jumpType === 1) {
    router.push({ path: item.path });
  }else if (item.jumpType === 2) {
    window.location.href = item.path;
  }
};

onMounted(() => {
  getApiList();
  getSponsorList();


// // 弹出公告
//   ElNotification({
//     title: '⚡ API 重生计划启动！',
//     message: `
//     <div>
//       <hr style="margin: 8px 0;" />
//       <p><strong>😼 本次复仇计划更新：</strong></p>
//       <ul style="margin: 6px 0; padding-left: 18px;">
//         <li>🔥 上一世任人调戏的接口，这一世加上了更严格的校验！</li>
//         <li>⚔️ 限流器已出鞘：想狂刷？除非你能打赢 429！</li>
//         <li>🛡️ JSON 强制规范：格式乱给？这一世我不会再原谅你！</li>
//       </ul>
//       <hr style="margin: 8px 0;" />
//       <p><strong>📜 API 复仇宣言：</strong></p>
//       <p style="line-height: 1.6;">
//         上一世我默默无闻，如 404 寒风中瑟瑟发抖；<br />
//         这一世我重启人生，誓做全网最稳定的 200！<br />
//         凡调用我者，皆需尊重；凡冒犯我者，日志永久留档！🔥
//       </p>
//       <hr style="margin: 8px 0;" />
//       <p><strong>📬 联系我们：</strong></p>
//       <p>如遇问题，加我进群 <el-tag>wx: whoAmI1172576293</el-tag> 聆听我的复仇计划。我们会温柔处理，不会 429 你 🙂</p>
//       <p style="margin-top: 8px;">感谢你的使用与陪伴，复仇之路因你更精彩！🎉</p>
//     </div>
//   `,
//     dangerouslyUseHTMLString: true,
//     type: 'success',
//     duration: 9000,
//     position: 'top-right',
//     offset: 80,
//     showClose: true,
//     customClass: 'custom-notify-box'
//   })

});
// 输入框回车事件
const handleEnter = ()=>{
  getApiList();
}
// 分页改变
const pagesChange = () => {
  getApiList();
  usePageStore().setCurrentPage(option.value.pages.currentPage)
}
// 加载数据方法
const getApiList = () => {
  option.value.tableLoading = true;
  let params = {
    current: option.value.pages.currentPage,
    size: option.value.pages.pageSize,
    name: option.value.searchKey === ""?undefined:option.value.searchKey,
  }
  $https("/view-api/api-list", "get", params, 1, {}).then(res => {
    option.value.pages.total = res.data.data.total;
    option.value.pages.currentPage = res.data.data.current;
    option.value.apiData = res.data.data.records;

  }).finally(() => {
    option.value.tableLoading = false;
  });
};

const getSponsorList = () => {
  $https("/view-api/sponsor-list", "get", {}, 1, {}).then(res => {
    option.value.sponsorData = res.data.data.records;
  });
};

const goDetail = (item) => {
  router.push({ path: "/doc/api-detail", query: { id: item.id } });
};

const goMonitor = () => {
  router.push({ path: "/server/view" });
};
</script>

<style scoped>
.top-spacer {
  height: 80px;
}

.container {
  width: 95%;
  max-width: 1400px;
  margin: 0 auto;
  opacity: 0.95;
}

.wrapper {
  margin-bottom: 20px;
  border-radius: 15px;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
  padding: 20px;
  backdrop-filter: blur(10px);
}

.title {
  text-align: center;
  margin: 20px auto;
  color: #ff6b6b;
  font-size: 26px;
  font-weight: bold;
}

.search-box {
  width: 90%;
  max-width: 500px;
  margin: 20px auto;
  text-align: center;
}

.card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 16px;
  background: linear-gradient(135deg, #ffffff, #f9f9f9);
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease-in-out;
  position: relative;
  overflow: hidden;
  cursor: pointer;
  border: 2px solid #e0e0e0;
  height: 100%;
  box-sizing: border-box;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  border-color: #ff6b6b;
}

.card-header h3 {
  font-size: 16px;
  font-weight: bold;
  text-align: center;
  margin-bottom: 10px;
  color: #ff6b6b;
}

.card-body {
  flex-grow: 1;
  font-size: 13px;
  color: #333;
  line-height: 1.6;
  text-align: left;
  padding: 8px 0;
  margin-bottom: 8px;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: #666;
  border-top: 1px solid #eee;
  padding-top: 8px;
  flex-wrap: wrap;
  gap: 4px;
}

.sponsor-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-around;
  padding: 12px;
  border-radius: 15px;
  background: linear-gradient(135deg, #ffffff, #f9f9f9);
  transition: all 0.3s ease-in-out;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  height: 100%;
  box-sizing: border-box;
}

.sponsor-name {
  font-size: 14px;
  color: #333;
}

.sponsor-money {
  font-size: 13px;
  color: #e6a23c;
}

.sponsor-avatar {
  width: 70px;
  height: 70px;
  border-radius: 50%;
  border: 3px solid #ff6b6b;
  transition: transform 0.3s ease-in-out;
  margin: 6px 0;
}

.sponsor-avatar:hover {
  transform: scale(1.1) rotate(5deg);
}

.monitor-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  background: linear-gradient(135deg, #f9f9f9, #ffffff);
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease-in-out;
  cursor: pointer;
  text-align: center;
}

.monitor-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.monitor-header h3 {
  font-size: 18px;
  font-weight: bold;
  color: #409eff;
}

.monitor-body p {
  font-size: 14px;
  color: #666;
  margin: 10px 0;
}

.monitor-footer .el-button {
  margin-top: 10px;
}

@media (max-width: 768px) {
  .top-spacer {
    height: 70px;
  }
  .container {
    width: 96%;
  }
  .wrapper {
    padding: 12px;
    margin-bottom: 15px;
    border-radius: 12px;
  }
  .title {
    font-size: 20px;
    margin: 15px auto;
  }
  .search-box {
    width: 100%;
    margin: 12px auto;
  }
  .card-header h3 {
    font-size: 15px;
  }
  .sponsor-avatar {
    width: 60px;
    height: 60px;
  }
}
</style>
