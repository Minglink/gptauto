<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { useRoute } from 'vue-router'
import {
  CircleCheck,
  Collection,
  Connection,
  CreditCard,
  DocumentCopy,
  Expand,
  Fold,
  InfoFilled,
  Message,
  Monitor,
  Operation,
  Setting,
  Service,
  VideoPlay,
} from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'
import { copyText } from '@/services/exporter'
import { useAppStore } from '@/stores/app'

const route = useRoute()
const store = useAppStore()
const collapsed = ref(false)
const communityDialogVisible = ref(false)
let healthTimer: ReturnType<typeof setInterval> | undefined

const QQ_GROUP_NUMBER = '1084913983'

const pageTitle = computed(() => String(route.meta.title ?? '启动界面'))
const mongoStatusLabel = computed(() => {
  if (store.mongoHealth.status === 'online') return 'MongoDB 在线'
  if (store.mongoHealth.status === 'reconnecting') return 'MongoDB 正在重连'
  return 'MongoDB 不可用'
})
const mongoStatusClass = computed(() => {
  if (store.mongoHealth.status === 'online') return 'status-pill--online'
  if (store.mongoHealth.status === 'reconnecting') return 'status-pill--reconnecting'
  return 'status-pill--offline'
})

function syncSidebar() {
  collapsed.value = window.innerWidth < 920
}

async function copyQQGroup() {
  try {
    await copyText(QQ_GROUP_NUMBER)
    ElMessage.success(`官方交流群号已复制：${QQ_GROUP_NUMBER}`)
  } catch {
    ElMessage.info(`官方交流群 QQ：${QQ_GROUP_NUMBER}`)
  }
}

onMounted(() => {
  syncSidebar()
  window.addEventListener('resize', syncSidebar)
  void store.bootstrap()
  healthTimer = setInterval(() => void store.refreshHealth(), 5000)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', syncSidebar)
  if (healthTimer) clearInterval(healthTimer)
})
</script>

<template>
  <div class="app-shell">
    <aside class="sidebar" :class="{ collapsed }">
      <div class="brand">
        <div class="brand-mark">GA</div>
        <div v-if="!collapsed" class="brand-copy">
          <div class="brand-header-title">
            <strong>GPTauto</strong>
            <span class="brand-badge">v2.5</span>
          </div>
          <span>本机控制台</span>
        </div>
      </div>

      <div class="nav-menu-container">
        <el-menu class="nav-menu" router :default-active="route.path" :collapse="collapsed">
          <el-menu-item index="/launch">
            <el-icon><VideoPlay /></el-icon>
            <template #title>启动界面</template>
          </el-menu-item>
          <el-menu-item index="/settings">
            <el-icon><Setting /></el-icon>
            <template #title>配置栏</template>
          </el-menu-item>
          <el-menu-item index="/accounts">
            <el-icon><Collection /></el-icon>
            <template #title>账号池</template>
          </el-menu-item>
          <el-menu-item index="/emails">
            <el-icon><Message /></el-icon>
            <template #title>邮箱池</template>
          </el-menu-item>
          <el-menu-item index="/payment-tools">
            <el-icon><CreditCard /></el-icon>
            <template #title>支付工具</template>
          </el-menu-item>
          <el-menu-item index="/pipeline">
            <el-icon><Operation /></el-icon>
            <template #title>日本流水线</template>
          </el-menu-item>
          <el-menu-item index="/hero-sms">
            <el-icon><Message /></el-icon>
            <template #title>HeroSMS 接码</template>
          </el-menu-item>
          <el-menu-item index="/paid-accounts">
            <el-icon><CircleCheck /></el-icon>
            <template #title>成品管理</template>
          </el-menu-item>
          <el-menu-item index="/agreement-tools">
            <el-icon><Connection /></el-icon>
            <template #title>协议授权</template>
          </el-menu-item>
        </el-menu>
      </div>

      <div class="sidebar-footer">
        <!-- Community QQ Widget in Sidebar -->
        <el-tooltip
          v-if="!collapsed"
          content="点击快速复制官方交流群号"
          placement="top"
        >
          <div class="sidebar-community-card" @click="copyQQGroup">
            <div class="community-header">
              <span><el-icon><Service /></el-icon>交流群</span>
              <span class="community-badge">活跃</span>
            </div>
            <div class="community-qq-number">
              <span>QQ: {{ QQ_GROUP_NUMBER }}</span>
              <el-icon class="copy-icon"><DocumentCopy /></el-icon>
            </div>
          </div>
        </el-tooltip>
        <el-tooltip
          v-else
          :content="`交流群 QQ: ${QQ_GROUP_NUMBER} (点击复制)`"
          placement="right"
        >
          <button class="collapse-button" type="button" @click="copyQQGroup">
            <el-icon><Service /></el-icon>
          </button>
        </el-tooltip>

        <button class="collapse-button" type="button" @click="collapsed = !collapsed">
          <el-icon><component :is="collapsed ? Expand : Fold" /></el-icon>
          <span v-if="!collapsed">收起导航</span>
        </button>
      </div>
    </aside>

    <div class="workspace">
      <header class="topbar">
        <div>
          <p class="eyebrow">GPTAUTO / LOCAL CONSOLE</p>
          <h1>{{ pageTitle }}</h1>
        </div>
        <div class="service-status">
          <!-- Topbar Community QQ Badge Button -->
          <el-tooltip content="点击查看交流群信息 / 一键复制群号" placement="bottom">
            <button class="topbar-qq-btn" type="button" @click="communityDialogVisible = true">
              <el-icon><Service /></el-icon>
              <span>交流群：{{ QQ_GROUP_NUMBER }}</span>
            </button>
          </el-tooltip>

          <el-tooltip
            :content="store.mongoHealth.error || `数据库：${store.mongoHealth.database}`"
            placement="bottom"
          >
            <span class="status-pill" :class="mongoStatusClass"><i />{{ mongoStatusLabel }}</span>
          </el-tooltip>
          <span
            class="status-pill"
            :class="store.configServiceOnline ? 'status-pill--online' : 'status-pill--offline'"
          >
            <i />配置服务{{ store.configServiceOnline ? '在线' : '离线' }}
          </span>
          <span class="mode-badge"><el-icon><Monitor /></el-icon>本机模式</span>
        </div>
      </header>

      <main class="content-area">
        <router-view />
      </main>
    </div>

    <!-- Community Dialog -->
    <el-dialog
      v-model="communityDialogVisible"
      title="GPTauto 官方技术交流群"
      width="480px"
      append-to-body
      class="community-dialog"
    >
      <div class="community-dialog-content">
        <div class="community-dialog-header">
          <div class="community-icon-large">
            <el-icon><Service /></el-icon>
          </div>
          <div>
            <h4>欢迎加入 GPTauto 交流群</h4>
            <p>获取最新更新、配置建议、问题答疑与自动化玩法交流</p>
          </div>
        </div>

        <div class="community-box">
          <div class="community-box-label">官方交流群 QQ 群号</div>
          <div class="community-box-main">
            <strong class="qq-num-display">{{ QQ_GROUP_NUMBER }}</strong>
            <el-button type="primary" :icon="DocumentCopy" @click="copyQQGroup">
              一键复制群号
            </el-button>
          </div>
        </div>

        <div class="community-tips">
          <div class="tip-item">
            <el-icon><InfoFilled /></el-icon>
            <span>群内提供节点代理推荐、Roxy 优化建议与邮箱配置经验分享。</span>
          </div>
          <div class="tip-item">
            <el-icon><CircleCheck /></el-icon>
            <span>如遇到运行异常或脚本反馈，可在群内直接联系维护者。</span>
          </div>
        </div>
      </div>
      <template #footer>
        <div class="dialog-footer">
          <el-button @click="communityDialogVisible = false">关闭</el-button>
          <el-button type="primary" @click="copyQQGroup(); communityDialogVisible = false">
            复制并关闭
          </el-button>
        </div>
      </template>
    </el-dialog>
  </div>
</template>

<style scoped>
.community-dialog-content {
  display: flex;
  flex-direction: column;
  gap: 18px;
  padding: 8px 0;
}

.community-dialog-header {
  display: flex;
  align-items: center;
  gap: 14px;
}

.community-icon-large {
  display: grid;
  width: 48px;
  height: 48px;
  flex: 0 0 48px;
  place-items: center;
  border-radius: var(--radius-md);
  background: linear-gradient(135deg, #e0f2fe, #bae6fd);
  border: 1px solid rgba(2, 132, 199, 0.35);
  color: var(--accent-strong);
  font-size: 24px;
}

.community-dialog-header h4 {
  margin: 0 0 4px;
  font-size: 16px;
  font-weight: 700;
  color: var(--text-primary);
}

.community-dialog-header p {
  margin: 0;
  color: var(--text-secondary);
  font-size: 12px;
}

.community-box {
  padding: 16px;
  border: 1px solid rgba(2, 132, 199, 0.3);
  border-radius: var(--radius-md);
  background: linear-gradient(135deg, #f0f9ff, #e0f2fe);
}

.community-box-label {
  font-size: 11px;
  color: var(--text-muted);
  margin-bottom: 8px;
}

.community-box-main {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.qq-num-display {
  font-family: "SFMono-Regular", Consolas, monospace;
  font-size: 22px;
  font-weight: 900;
  color: var(--accent-strong);
  letter-spacing: 0.05em;
}

.community-tips {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 12px;
  border-radius: var(--radius-sm);
  background: #f8fafc;
  border: 1px solid var(--border-subtle);
}

.tip-item {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  color: var(--text-secondary);
  font-size: 12px;
  line-height: 1.4;
}

.tip-item .el-icon {
  margin-top: 2px;
  color: var(--accent);
}
</style>


