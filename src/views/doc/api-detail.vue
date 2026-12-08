<template>
  <!-- 顶部预留空间 -->
  <div class="top-spacer"></div>
  <el-container class="api-container" v-loading="loading">
    <!-- API 详情 -->
    <el-card class="api-glass-card">
      <h2 class="title">API 详情</h2>
      <p><strong>接口名称：</strong> {{ apiInfo.name }}</p>
      <p><strong>描述：</strong> {{ apiInfo.content }}</p>
      <p><strong>适用场景：</strong> 煤油</p>
    </el-card>

    <!-- API 信息 -->
    <el-card class="api-section">
      <h2 class="title">接口信息(点击复制)</h2>
      <el-descriptions :column="isMobile ? 1 : 2" border>
        <el-descriptions-item label="接口地址">
          <el-tag type="success" class="clickable-tag" @click="copyText(apiInfo.apiUrl)">{{ apiInfo.apiUrl }}</el-tag>
        </el-descriptions-item>
        <el-descriptions-item label="请求方法">
          <el-tag type="warning">{{ apiInfo.requestType }}</el-tag>
        </el-descriptions-item>
        <el-descriptions-item label="返回格式">
          <el-tag type="info">{{ apiInfo.responseType }}</el-tag>
        </el-descriptions-item>
        <el-descriptions-item label="调用次数">
          <el-tag type="success" v-if="apiInfo?.apiConfig?.countNumber">{{ apiInfo.apiConfig.countNumber }}</el-tag>
          <el-tag v-else>0</el-tag>
        </el-descriptions-item>
      </el-descriptions>
    </el-card>

    <!-- 请求参数说明 -->
    <el-card class="api-section" v-if="apiInfo.requestParams">
      <h2 class="title">请求参数说明</h2>
      <div class="table-responsive">
        <el-table :data="JSON.parse(apiInfo.requestParams)" border stripe style="width: 100%">
          <el-table-column prop="name" label="名称" min-width="100"></el-table-column>
          <el-table-column prop="required" label="必填" width="80" align="center">
            <template #default="scope">
              <el-tag type="success" v-if="scope.row.required === 1">是</el-tag>
              <el-tag type="danger" v-else>否</el-tag>
            </template>
          </el-table-column>
          <el-table-column prop="type" label="类型" min-width="100"></el-table-column>
          <el-table-column prop="des" label="说明" min-width="150"></el-table-column>
        </el-table>
      </div>
    </el-card>


    <!-- 在线调试请求窗口 -->
    <el-card class="api-section" style="max-width: 1300px;" v-loading="debugLoading">
      <h2 class="title">在线调试请求</h2>
      <el-form :model="requestData" :label-width="isMobile ? 'auto' : '80px'" :label-position="isMobile ? 'top' : 'left'" :inline="!isMobile">
        <el-form-item label="接口地址" class="form-item-full">
          <el-input v-model="requestData.url" placeholder="请输入接口地址" style="width: 100%; min-width: 200px;"></el-input>
        </el-form-item>
        <el-form-item label="请求方法">
          <el-select v-model="requestData.method" placeholder="选择请求方法" style="width: 120px;">
            <el-option label="GET" value="get" />
            <el-option label="POST" value="post" />
            <el-option label="PUT" value="put" />
            <el-option label="DELETE" value="delete" />
          </el-select>
        </el-form-item>

        <el-form-item label="请求参数" v-if="requestData.params.length > 0" class="form-item-full">
          <div class="table-responsive">
            <el-table :data="requestData.params" border stripe style="width: 100%">
              <el-table-column prop="name" label="名称" align="center" min-width="90"></el-table-column>
              <el-table-column prop="required" label="必填" align="center" width="70">
                <template #default="scope">
                  <el-tag type="success" v-if="scope.row.required === 1">是</el-tag>
                  <el-tag type="danger" v-else>否</el-tag>
                </template>
              </el-table-column>
              <el-table-column prop="type" label="类型" align="center" min-width="90"></el-table-column>
              <el-table-column prop="dataLength" label="数据长度" align="center" min-width="90"></el-table-column>
              <el-table-column prop="value" label="值" align="center" min-width="220">
                <template #default="scope">
                  <template v-if="scope.row.type.includes('string[]')">
                    <div class="string-array-wrapper">
                      <el-tag
                          v-if="scope.row.value !== '[]'"
                          v-for="(item, index) in scope.row.value"
                          :key="index"
                          closable
                          @close="removeString(scope.row, index)"
                          style="margin: 4px 4px 4px 0"
                      >
                        {{ item }}
                      </el-tag>

                      <el-input
                          v-model="newString"
                          size="small"
                          placeholder="输入后回车添加"
                          @keyup.enter="addString(scope.row)"
                          style="width: 100%; max-width: 200px; margin-top: 4px"
                      />
                    </div>
                  </template>
                  <!-- 如果是 base64 图片 -->
<!--                  <template v-else-if="scope.row.type.includes('base64')">-->
<!--                    <el-input-->
<!--                        :value="Array.isArray(scope.row.value) ? `当前有[${scope.row.value.length}]组数据` : scope.row.value"-->
<!--                        readonly-->
<!--                    >-->
<!--                      <template #append>-->
<!--                        <el-upload-->
<!--                            :show-file-list="false"-->
<!--                            :before-upload="file => handleImageToBase64(file, scope.row)"-->
<!--                        >-->
<!--                          <el-button type="primary" icon="Upload">上传图片</el-button>-->
<!--                        </el-upload>-->
<!--                      </template>-->
<!--                    </el-input>-->
<!--                  </template>-->
<!--                  <template v-else-if="scope.row.type.includes('base64')">-->
<!--                    <template v-for="(item,index) in scope.row.value" :key="index">-->
<!--                      <el-image style="width: 50px;height: 50px;" :src="item"></el-image>-->
<!--                    </template>-->
<!--                      <el-upload-->
<!--                          :show-file-list="false"-->
<!--                          :before-upload="file => handleImageToBase64(file, scope.row)"-->
<!--                      >-->
<!--                        <el-button type="primary" icon="Upload">上传图片</el-button>-->
<!--                      </el-upload>-->
<!--                  </template>-->
                  <template v-else-if="scope.row.type.includes('base64')">
                    <div class="image-upload-wrapper">
                      <div>可简单拖动改变顺序</div>
                      <!-- 图片列表 -->
                      <div class="image-list">
                        <div
                            v-if="scope.row.value !== '[]'"
                            v-for="(item, index) in scope.row.value"
                            :key="index"
                            class="image-item"
                            draggable="true"
                            @dragstart="dragStart(index, scope.row)"
                            @dragover.prevent
                            @drop="drop(index, scope.row)"
                        >
                          <el-image :src="item" :preview-src-list="scope.row" preview-teleported style="width: 50px; height: 50px;" />
                          <el-button
                              type="text"
                              icon="Delete"
                              @click="removeImage(scope.row, index)"
                          />
                        </div>
                      </div>

                      <!-- 上传按钮 -->
                      <el-upload
                          :show-file-list="false"
                          :before-upload="file => handleImageToBase64(file, scope.row)"
                      >
                        <el-button type="primary" icon="Upload">上传图片</el-button>
                      </el-upload>
                    </div>
                  </template>
<!--                  如果是JSON -->
                  <template v-else-if="scope.row.type.includes('JSON')">
                    <div class="json-wrapper">
                      <el-form :model="scope.row.value" label-width="80px" :inline="isMobile" size="small">
                        <!-- 是否启用 -->
                        <el-form-item label="启用" prop="enable">
                          <el-switch
                              v-model="scope.row.value.enable"
                              active-text="启用"
                              inactive-text="禁用"
                              active-color="#13ce66"
                              inactive-color="#ff4949"
                          />
                        </el-form-item>

                        <!-- 颜色值 -->
                        <el-form-item label="颜色值" prop="color">
                          <el-color-picker
                              v-model="scope.row.value.color"
                              show-alpha
                              color-format="hex"
                              style="width: 200px;"
                          />
                          <el-button icon="search" type="success" @click="openGlobalSelectColor(scope.row.value)">取色器</el-button>
                        </el-form-item>

                        <!-- 模糊度 -->
                        <el-form-item label="模糊度" prop="similarity">
                          <el-input-number
                              v-model="scope.row.value.similarity"
                              :min="0"
                              :max="1"
                              :step="0.01"
                              placeholder="0~1"
                              style="width: 200px;"
                          />
                        </el-form-item>

                        <!-- 混合度 -->
                        <el-form-item label="混合度" prop="blend">
                          <el-input-number
                              v-model="scope.row.value.blend"
                              :min="0"
                              :max="1"
                              :step="0.01"
                              placeholder="0~1"
                              style="width: 200px;"
                          />
                        </el-form-item>
                      </el-form>
                      <div>勾选后默认gif,png的话则为一帧的gif透明矢量图</div>
                    </div>
                  </template>

                  <!-- 其他类型：默认输入框 -->
                  <template v-else>
                    <el-input
                        v-model="scope.row.value"
                    />
                  </template>
                </template>
              </el-table-column>


              <el-table-column prop="des" label="说明"  align="center"></el-table-column>
            </el-table>
          </div>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="sendRequest">发送请求</el-button>
        </el-form-item>
      </el-form>

      <el-divider></el-divider>
      <el-card style="padding: 15px">
        <h3>返回结果:
          <el-button type="success" size="small" @click="copyImage()" style="margin-top: 5px;">复制内容</el-button>
        </h3>
        <div v-if="responseResult.code === 200" style="width: 120px;height: 120px;border: #2dff12 1px solid;padding: 2px; margin-top: 10px;">
          <el-image :src="responseResult.data" :preview-src-list="[responseResult.data]" preview-teleported style="width: 100%;height: 100%"></el-image>
        </div>
        <div style="margin-top: 10px; word-break: break-all;">
          {{responseResult.msg}}
        </div>
      </el-card>

    </el-card>

    <!-- 最近历史调用 -->
    <el-card class="api-section" style="margin-bottom: 20px;max-width: 1300px;" v-loading="historyLoading">
      <h2 class="title">最近历史调用</h2>
      <div class="table-responsive">
        <el-table :data="historyList" border stripe style="width: 100%" align="center">
          <el-table-column show-overflow-tooltip prop="id" label="id" align="center" min-width="80"></el-table-column>
          <el-table-column show-overflow-tooltip prop="createTime" label="调用时间" align="center" min-width="160"></el-table-column>
          <el-table-column show-overflow-tooltip prop="responseBody" label="响应结果" align="center" min-width="180">
            <template #default="{row}">
              <div v-if="row && row.requestStatus === '200'">
                 成功请求不展示资源
              </div>
              <div v-else>
                {{row.responseBody}}
              </div>
            </template>
          </el-table-column>
        </el-table>
      </div>
    </el-card>

    <div class="api-section" style="margin-bottom: 80px; max-width: 1300px; padding: 15px;" >
      <FriendLinkComment :linkId="id"></FriendLinkComment>
    </div>
    <!-- 👇 隐藏区域用于复制 DOM -->
    <div id="gifWrapper" contenteditable style="position: fixed; left: -9999px; top: -9999px;"></div>

  </el-container>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import { useRoute, useRouter } from "vue-router";
import { ElMessage } from "element-plus";
import FriendLinkComment from "@/components/FriendLinkComment.vue";

const route = useRoute();
const router = useRouter();
const id = route.query.id;
const apiInfo = ref({});
const loading = ref(true);
const historyLoading = ref(false);
const debugLoading = ref(false);

const isMobile = ref(window.innerWidth < 768);
const handleResize = () => {
  isMobile.value = window.innerWidth < 768;
};

onMounted(() => {
  window.addEventListener("resize", handleResize);
  init();
});

const init = () => {
  loadData()
}

const historyList = ref([]);
const loadHistory = () => {
  historyLoading.value = true
  let params = {
    type: requestData.value?.params?.[0]?.value,
    url: requestData.value?.url,
  }
  $https("/view-api/api-history","post",params,2,{}).then( res => {
    let data = res.data.data.records;
    historyList.value = data
  }).finally( ()=> {
    historyLoading.value = false
  })
};

const loadData = () => {
  let params = {
    id: id,
  };
  $https("/view-api/api-detail", "get", params, 1, {}).then((res) => {
    if (res.data.data && res.data.data.id) {
      apiInfo.value = res.data.data;
      requestData.value.url = apiInfo?.value?.apiUrl?.replace(/^\/api(\/|$)/, '/');
      requestData.value.method = apiInfo?.value?.requestType
      if (apiInfo.value?.requestParams) {
        try {
          requestData.value.params = JSON.parse(apiInfo.value.requestParams);

          for (let i = 0; i < requestData.value.params.length; i++) {
            let temp = requestData.value.params[i]
            if (temp.type.includes('JSON')){
              temp.value = JSON.parse(temp.value);
            }
          }
        } catch (e) {
          console.error("requestParams 不是合法的 JSON 字符串");
          requestData.value.params = null;
        }
        loadHistory()
      } else {
        requestData.value.params = null;
      }
    } else {
      router.push({
        path: "/",
      });
    }
  }).finally(() => {
    loading.value = false;
  });
}

onUnmounted(() => {
  window.removeEventListener("resize", handleResize);
});

const requestData = ref({
  url: "",
  method: "",
  params: [],
});
const responseResult = ref({});

const newString = ref("")

const addString = (row) => {
  const value = newString.value
  if (!value) return
  if (row.value === "[]"){
    row.value = [];
  }
  row.value.push(value)
  ElMessage.success(`添加 "${value}" 成功`)
}

const removeString = (row, index) => {
  row.value.splice(index, 1)
  ElMessage.info('已删除该字符串')
}

let dragIndex = null
const removeImage = (row, index) => {
  row.value.splice(index, 1)
}

const dragStart = (index, row) => {
  dragIndex = index
}

const drop = (index, row) => {
  if (dragIndex === null || dragIndex === index) return
  const temp = row.value[dragIndex]
  row.value.splice(dragIndex, 1)
  row.value.splice(index, 0, temp)
  dragIndex = null
  ElMessage.info('图片顺序已更新')
}

function copyText(text) {
  if (!text) return;

  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(text).then(() => {
      ElMessage.success('复制成功');
    }).catch(() => {
      fallbackCopy(text);
    });
  } else {
    fallbackCopy(text);
  }

  function fallbackCopy(str) {
    const textarea = document.createElement('textarea');
    textarea.value = str;
    textarea.style.position = 'fixed';
    textarea.style.top = '-9999px';
    document.body.appendChild(textarea);
    textarea.select();
    try {
      const successful = document.execCommand('copy');
      if (successful) {
        ElMessage.success('复制成功');
      }else{
        ElMessage.error('复制失败');
      }
    } catch (err) {
      ElMessage.error('复制失败，浏览器不支持');
    }
    document.body.removeChild(textarea);
  }
}

const copyImage = async (data = "") => {
  let base64Data;
  if (data === ""){
    base64Data = responseResult.value?.data;
  }else{
    base64Data = data;
  }
  if (!base64Data) {
    ElMessage.warning("图片数据为空");
    return;
  }

  if (!base64Data.startsWith("data:image/")) {
    copyText(base64Data);
    return;
  }

  try {
    if (navigator.clipboard && window.ClipboardItem) {
      const mimeType = base64Data.match(/^data:(.*?);base64,/)[1];
      const byteString = atob(base64Data.split(",")[1]);
      const arrayBuffer = new ArrayBuffer(byteString.length);
      const uint8Array = new Uint8Array(arrayBuffer);
      for (let i = 0; i < byteString.length; i++) {
        uint8Array[i] = byteString.charCodeAt(i);
      }
      const blob = new Blob([uint8Array], { type: mimeType });

      await navigator.clipboard.write([
        new ClipboardItem({ [mimeType]: blob })
      ]);

      ElMessage.success("图片已复制 ✅（可直接粘贴到微信或聊天框）");
      return;
    }
  } catch (err) {
    console.warn("Clipboard API 复制失败，回退到 execCommand 模式:", err);
  }

  let wrapper = document.getElementById("copyWrapper");
  if (!wrapper) {
    wrapper = document.createElement("div");
    wrapper.id = "copyWrapper";
    wrapper.contentEditable = true;
    wrapper.style.position = "fixed";
    wrapper.style.left = "-9999px";
    wrapper.style.top = "-9999px";
    document.body.appendChild(wrapper);
  }

  wrapper.innerHTML = "";
  const img = document.createElement("img");
  img.src = base64Data;
  wrapper.appendChild(img);

  const range = document.createRange();
  range.selectNode(img);
  const sel = window.getSelection();
  sel.removeAllRanges();
  sel.addRange(range);

  try {
    const success = document.execCommand("copy");
    if (success) {
      ElMessage.success("图片已复制 ✅（请尝试粘贴到微信）");
    } else {
      ElMessage.error("复制失败 ❌");
    }
  } catch (err) {
    console.error(err);
    ElMessage.error("浏览器不支持复制图片 ❌");
  }

  sel.removeAllRanges();
};

const openGlobalSelectColor = async (item) => {
  if (!window.EyeDropper) {
    ElMessage.error("当前浏览器不支持全局取色（EyeDropper API）");
    return;
  }
  const eyeDropper = new EyeDropper();

  try {
    const result = await eyeDropper.open();
    item.color = result.sRGBHex
  } catch (err) {
    console.log("取色取消");
  }
}

function handleImageToBase64(file, row) {
  if (!file.type.startsWith("image/")) {
    ElMessage.warning("请上传图片文件");
    return false;
  }
  if (file.size > 5 * 1024 * 1024) {
    ElMessage.warning("图片大小不能超过5MB");
    return false;
  }
  const reader = new FileReader();
  reader.readAsDataURL(file);
  reader.onload = () => {
    if (row.type.includes('[]')){
      if (row.value === "[]"){
        row.value = [];
      }
      row.value.push(reader.result);
    }else{
      row.value = reader.result;
    }
  };
  reader.onerror = () => {
    ElMessage.error("图片读取失败");
  };
  return false;
}

function sendRequest() {
  if (!requestData.value.url) {
    ElMessage.error("请填写接口地址");
    return;
  }
  let requestDataTemp = {}
  requestData.value.params.forEach(item => {
    if (item.required && !item.value) {
      ElMessage.error("必须填写必要参数" + item.name)
      return;
    }
    requestDataTemp[item.name] = item.value
    if (item.type.includes('[]') && !Array.isArray(item.value)) {
      requestDataTemp[item.name] = JSON.parse(item.value);
    }
    if (item.type.includes('JSON')){
      if (item.value && item.value.color) {
        const color = item.value.color;
        let hex = color.replace('#', '').replace('0x', '');

        item.value.color = '0x' + hex.toUpperCase();
      }
    }
  })
  let url = requestData.value.url;
  debugLoading.value = true;
  $https(url,requestData.value.method,requestDataTemp,requestData.value.method === "GET"?1:2,{}).then((res) => {
    responseResult.value = res.data;
  }).catch((res) => {
    responseResult.value = res.data;
  }).finally(() => {
    debugLoading.value = false;
  })
}
</script>

<style scoped>
.top-spacer {
  height: 80px;
}

.api-container {
  padding: 15px;
  display: flex;
  flex-direction: column;
  gap: 15px;
  align-items: center;
  opacity: 0.95;
  width: 100%;
  box-sizing: border-box;
}

.api-glass-card {
  width: 100%;
  max-width: 800px;
  padding: 15px;
  border-radius: 15px;
  background: rgba(255, 255, 255, 0.95);
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
  text-align: center;
  font-size: 15px;
  border: 1px solid rgba(255, 255, 255, 0.3);
  box-sizing: border-box;
}

.api-glass-card p {
  margin: 6px 0;
  font-size: 14px;
}

.api-section {
  width: 100%;
  max-width: 800px;
  padding: 15px;
  border-radius: 15px;
  background: rgba(255, 255, 255, 0.95);
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  box-sizing: border-box;
}

.api-section:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
}

.title {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 12px;
  color: #409eff;
}

.clickable-tag {
  cursor: pointer;
  word-break: break-all;
  white-space: normal;
}

.table-responsive {
  width: 100%;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}

.image-upload-wrapper {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.image-list {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.image-item {
  position: relative;
  cursor: grab;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.image-item .el-button {
  position: absolute;
  top: -8px;
  right: -8px;
  padding: 0;
}

@media (max-width: 768px) {
  .top-spacer {
    height: 70px;
  }
  .api-container {
    padding: 10px;
  }
  .api-section, .api-glass-card {
    padding: 12px;
    border-radius: 10px;
  }
  .form-item-full {
    width: 100%;
  }
}
</style>
