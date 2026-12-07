<script setup lang="ts">
import { computed, nextTick, ref, watch } from 'vue'
import {
  CircleCheck,
  CircleClose,
  DocumentCopy,
  Download,
  Filter,
  InfoFilled,
  Message,
  Plus,
  Refresh,
  Search,
  Service,
  UserFilled,
  VideoPlay,
} from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'
import { copyText, downloadTextFile } from '@/services/exporter'
import { useAppStore } from '@/stores/app'
import { countryLabel } from '@/services/countries'
import type { EmailSource } from '@/types'

const QQ_GROUP_NUMBER = '1139440802'

const store = useAppStore()
const requestedCount = ref<number | undefined>(1)
const selectedCountry = ref((() => {
  try {
    return localStorage.getItem('gptauto.registrationCountry') || ''
  } catch {
    return ''
  }
})())
const selectedGroup = ref((() => {
  try {
    return localStorage.getItem('gptauto.registrationProxyGroup') || ''
  } catch {
    return ''
  }
})())
const selectedEmailSource = ref<EmailSource>((() => {
  try {
    const saved = localStorage.getItem('gptauto.emailSource')
    return saved === 'standard' || saved === 'mailcom_alias' ? saved : 'all'
  } catch {
    return 'all'
  }
})())
const syncingAliases = ref(false)
const logViewport = ref<HTMLElement>()
const logSearchKeyword = ref('')
const selectedLogLevel = ref<string>('all')
const autoScrollLogs = ref(true)

const availableForSource = computed(() => {
  if (selectedEmailSource.value === 'mailcom_alias') return store.stats.emails.aliases
  if (selectedEmailSource.value === 'standard') {
    return Math.max(0, store.stats.emails.available - store.stats.emails.aliases)
  }
  return store.stats.emails.available
})

const running = computed(() =>
  ['queued', 'running', 'waiting_for_database'].includes(store.runState.status),
)
const countValid = computed(
  () =>
    Number.isInteger(requestedCount.value) &&
    Number(requestedCount.value) >= 1 &&
    Number(requestedCount.value) <= availableForSource.value &&
    Boolean(selectedCountry.value) &&
    Boolean(selectedGroup.value) &&
    (store.proxyGroups.find(
      (item) => item.country === selectedCountry.value && item.group === selectedGroup.value,
    )?.enabled || 0) >=
      Math.min(Number(requestedCount.value) || 1, store.settings.concurrency) &&
    store.mongoHealth.status === 'online',
)
const groupOptions = computed(() =>
  store.proxyGroups
    .filter((item) => item.country === selectedCountry.value && item.enabled > 0)
    .map((item) => ({ ...item, label: `${item.group} · ${item.enabled} 条启用代理` })),
)
const countryOptions = computed(() =>
  store.proxyCountries
    .filter((item) => item.country !== 'ZZ' && item.enabled > 0)
    .map((item) => ({
      ...item,
      label: `${countryLabel(item.country)} · ${item.enabled} 条启用代理`,
    })),
)
const progress = computed(() => {
  if (!store.runState.requested || store.runState.requested <= 0) return 0
  const ratio = (store.runState.processed / store.runState.requested) * 100
  return Math.min(100, Math.max(0, Math.round(ratio)))
})
const successRate = computed(() => {
  if (!store.runState.processed || store.runState.processed <= 0) return 0
  const ratio = (store.runState.succeeded / store.runState.processed) * 100
  return Math.min(100, Math.max(0, Math.round(ratio)))
})
const workspaceRequired = computed(() =>
  Math.max(0, Number(requestedCount.value) || 0) > 0 ? 1 : 0,
)
const pendingCount = computed(() => {
  if (store.runState.status === 'idle') {
    return Math.max(0, Number(requestedCount.value) || 0)
  }
  return Math.max(0, store.runState.pending)
})

const filteredLogs = computed(() => {
  return store.displayedLogs.filter((entry) => {
    if (selectedLogLevel.value !== 'all' && entry.level !== selectedLogLevel.value) {
      return false
    }
    if (logSearchKeyword.value.trim()) {
      const q = logSearchKeyword.value.trim().toLowerCase()
      const matchMsg = entry.message?.toLowerCase().includes(q)
      const matchEmail = entry.email?.toLowerCase().includes(q)
      const matchEvent = entry.event?.toLowerCase().includes(q)
      return matchMsg || matchEmail || matchEvent
    }
    return true
  })
})

const logText = computed(() => filteredLogs.value.map((entry) => JSON.stringify(entry)).join('\n'))
const selectedHistory = computed(() =>
  store.runHistory.find((item) => item.runId === store.selectedLogRunId),
)
const historyOptions = computed(() => {
  if (
    store.runState.runId &&
    !store.runHistory.some((item) => item.runId === store.runState.runId)
  ) {
    return [
      {
        runId: store.runState.runId,
        filename: `run-${store.runState.runId}.jsonl`,
        startedAt: store.runState.startedAt ?? new Date().toISOString(),
        updatedAt: store.runState.finishedAt ?? store.runState.startedAt ?? new Date().toISOString(),
        entryCount: store.currentRunLogs.length,
        lastEvent: store.currentRunLogs.at(-1)?.event ?? 'run_created',
      },
      ...store.runHistory,
    ]
  }
  return store.runHistory
})

watch(
  availableForSource,
  (available) => {
    if (running.value) return
    if (available === 0) requestedCount.value = undefined
    else if (!requestedCount.value || requestedCount.value > available) requestedCount.value = 1
  },
  { immediate: true },
)

watch(
  countryOptions,
  (options) => {
    if (!options.some((item) => item.country === selectedCountry.value)) {
      selectedCountry.value = options[0]?.country || ''
    }
  },
  { immediate: true },
)

watch(selectedCountry, (value) => {
  try {
    if (value) localStorage.setItem('gptauto.registrationCountry', value)
  } catch {
    // Local storage is optional.
  }
})

watch(
  groupOptions,
  (options) => {
    if (!options.some((item) => item.group === selectedGroup.value)) {
      selectedGroup.value = options[0]?.group || ''
    }
  },
  { immediate: true },
)

watch(selectedGroup, (value) => {
  try {
    if (value) localStorage.setItem('gptauto.registrationProxyGroup', value)
  } catch {
    // Local storage is optional.
  }
})

watch(selectedEmailSource, (value) => {
  try {
    localStorage.setItem('gptauto.emailSource', value)
  } catch {
    // Local storage is optional.
  }
})

watch(
  () => store.displayedLogs.length,
  async () => {
    if (!autoScrollLogs.value) return
    if (store.selectedLogRunId !== store.runState.runId) return
    await nextTick()
    if (logViewport.value) logViewport.value.scrollTop = logViewport.value.scrollHeight
  },
)

function formatTime(value: string) {
  return new Intl.DateTimeFormat('zh-CN', {
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit',
    hour12: false,
  }).format(new Date(value))
}

function runStatusLabel() {
  if (store.runState.status === 'queued') return '排队中'
  if (store.runState.status === 'running') return '运行中'
  if (store.runState.status === 'waiting_for_database') return '等待数据库恢复'
  if (store.runState.status === 'completed') return '已完成'
  if (store.runState.status === 'failed') return '异常结束'
  if (store.runState.status === 'cancelled') return '已取消'
  if (store.runState.status === 'interrupted') return '服务中断'
  return '等待启动'
}

function logLevelLabel(level: string) {
  if (level === 'success') return '成功'
  if (level === 'warning') return '警告'
  if (level === 'error') return '错误'
  return '信息'
}

function workerStageLabel(stage: string) {
  const labels: Record<string, string> = {
    queued: '排队',
    roxy_starting: '启动 Roxy',
    proxy_check: '检查代理',
    login: '登录页',
    email: '提交邮箱',
    verification: '验证码',
    profile: '账号资料',
    access_token: '提取 AT',
    two_factor: '设置 2FA',
    password_setup: '添加密码',
    cleanup: '清理资源',
    success: '成功',
    partial_success: '部分成功',
    failed: '失败',
    cancelled: '已取消',
  }
  return labels[stage] ?? stage
}

function workerDiagnostic(worker: (typeof store.runWorkers)[number]) {
  const parts = [worker.errorCode, worker.errorStage, worker.errorOperation].filter(Boolean)
  return parts.join(' · ')
}

function formatElapsed(milliseconds: number) {
  if (milliseconds < 1000) return `${milliseconds}ms`
  return `${(milliseconds / 1000).toFixed(1)}s`
}

function setPresetCount(num: number) {
  if (running.value) return
  const max = availableForSource.value
  if (max === 0) return
  if (num === -1) {
    requestedCount.value = max
  } else {
    const nextVal = Math.min(max, Math.max(1, (Number(requestedCount.value) || 0) + num))
    requestedCount.value = nextVal
  }
}

async function copyQQGroupNumber() {
  try {
    await copyText(QQ_GROUP_NUMBER)
    ElMessage.success(`官方交流群号已复制：${QQ_GROUP_NUMBER}`)
  } catch {
    ElMessage.info(`官方交流群 QQ：${QQ_GROUP_NUMBER}`)
  }
}

async function startRun() {
  if (!countValid.value || requestedCount.value === undefined) {
    ElMessage.warning('请输入不超过当前可用邮箱数的正整数')
    return
  }
  try {
    const result = await store.startBrowserProbeRun(
      requestedCount.value,
      selectedCountry.value,
      selectedGroup.value,
      selectedEmailSource.value,
    )
    if (result.status === 'completed') {
      ElMessage.success(`真实探测完成：成功 ${result.succeeded}，失败 ${result.failed}`)
    } else {
      ElMessage.warning(`真实探测结束：${runStatusLabel()}`)
    }
  } catch (error) {
    ElMessage.error(error instanceof Error ? error.message : '真实探测启动失败')
  }
}

async function syncAliases() {
  syncingAliases.value = true
  try {
    const result = await store.syncMailcomAliases()
    ElMessage.success(`分裂邮箱同步完成：新增 ${result.imported}，已存在 ${result.duplicateCount}`)
  } catch (error) {
    ElMessage.error(error instanceof Error ? error.message : '分裂邮箱同步失败')
  } finally {
    syncingAliases.value = false
  }
}

async function cancelRun() {
  if (!running.value || store.runState.cancelRequested) return
  try {
    await store.cancelRun()
    ElMessage.warning('取消请求已提交，正在释放未处理邮箱')
  } catch (error) {
    ElMessage.error(error instanceof Error ? error.message : '取消任务失败')
  }
}

async function selectHistory(runId: string) {
  try {
    await store.openRunLog(runId)
  } catch (error) {
    ElMessage.error(error instanceof Error ? error.message : '日志读取失败')
  }
}

async function refreshHistory() {
  try {
    await store.loadRunHistory()
    ElMessage.success('日志列表已刷新')
  } catch (error) {
    ElMessage.warning(error instanceof Error ? error.message : '日志服务不可用')
  }
}

async function copyLogs() {
  if (!logText.value) return
  try {
    await copyText(logText.value)
    ElMessage.success(`已复制 ${filteredLogs.value.length} 条 JSONL 日志`)
  } catch (error) {
    ElMessage.error(error instanceof Error ? error.message : '复制失败')
  }
}

function downloadLogs() {
  if (!logText.value) return
  const filename = selectedHistory.value?.filename ?? `run-${store.selectedLogRunId ?? 'local'}.jsonl`
  downloadTextFile(logText.value, filename)
  ElMessage.success(`已下载 ${filename}`)
}
</script>

<template>
  <section class="launch-view">
    <!-- Community Help Banner -->
    <div class="community-banner panel" @click="copyQQGroupNumber">
      <div class="banner-left">
        <div class="banner-icon"><el-icon><Service /></el-icon></div>
        <div class="banner-text">
          <strong>GPTauto 官方交流群 QQ：{{ QQ_GROUP_NUMBER }}</strong>
          <span>获取最新优化节点、Roxy 参数调优、接码策略与交流答疑（点击一键复制群号）</span>
        </div>
      </div>
      <div class="banner-right">
        <el-button type="primary" size="small" :icon="DocumentCopy" round>
          复制群号
        </el-button>
      </div>
    </div>

    <!-- Page Header -->
    <div class="page-heading launch-heading">
      <div>
        <h2>任务启动台</h2>
        <p>基于 Windows 多进程调度 Roxy 代理与独立指纹浏览器，每个 worker 使用独立沙箱隔离。</p>
      </div>
      <div class="heading-badges">
        <el-tag type="info" effect="dark" round>固定生成 Free 账号</el-tag>
        <el-tag type="success" effect="dark" round>多进程隔离架构</el-tag>
      </div>
    </div>

    <!-- Metrics Cards Grid -->
    <div class="launch-metrics">
      <article class="panel metric-card metric-card--mail">
        <div class="metric-title">
          <span>当前可用邮箱</span>
          <el-icon><Message /></el-icon>
        </div>
        <strong>{{ store.stats.emails.available }}</strong>
        <p>其中分裂邮箱 {{ store.stats.emails.aliases }} 个</p>
      </article>

      <article class="panel metric-card metric-card--plus">
        <div class="metric-title">
          <span>Plus 账号池</span>
          <el-icon><UserFilled /></el-icon>
        </div>
        <strong>{{ store.stats.accounts.plus.total }}</strong>
        <div class="metric-breakdown">
          <span><i class="dot dot--green" />已接码 {{ store.stats.accounts.plus.bound }}</span>
          <span><i class="dot dot--amber" />未接码 {{ store.stats.accounts.plus.unbound }}</span>
        </div>
        <small>接码状态表示是否已绑定手机号</small>
      </article>

      <article class="panel metric-card metric-card--free">
        <div class="metric-title">
          <span>Free 账号池</span>
          <el-icon><UserFilled /></el-icon>
        </div>
        <strong>{{ store.stats.accounts.free.total }}</strong>
        <div class="metric-breakdown">
          <span><i class="dot dot--green" />有优惠资格 {{ store.stats.accounts.free.eligible }}</span>
          <span><i class="dot dot--muted" />无优惠资格 {{ store.stats.accounts.free.ineligible }}</span>
        </div>
        <small>真实探测成功后写入账号池</small>
      </article>
    </div>

    <!-- Main Workspace Split: Launch Control & Realtime Progress -->
    <div class="launch-workspace">
      <!-- Left: Step-by-Step Task Form -->
      <article class="panel start-panel">
        <div class="section-heading">
          <div class="section-icon"><el-icon><VideoPlay /></el-icon></div>
          <div>
            <h3>启动真实探测</h3>
            <p>失败邮箱自动释放回池，成功账号提取 AT 并归档入池。</p>
          </div>
        </div>

        <div class="run-form">
          <!-- Step 1 -->
          <div class="form-step-header">
            <span class="step-badge">1</span>
            <span>选择邮箱源与代理</span>
          </div>

          <label>邮箱来源</label>
          <div class="source-row">
            <el-select v-model="selectedEmailSource" :disabled="running" aria-label="注册邮箱来源">
              <el-option label="全部邮箱" value="all" />
              <el-option label="仅普通邮箱" value="standard" />
              <el-option label="仅分裂邮箱" value="mailcom_alias" />
            </el-select>
            <el-button :icon="Refresh" :loading="syncingAliases" :disabled="running" @click="syncAliases">
              同步分裂
            </el-button>
          </div>

          <label>注册国家 / 代理池</label>
          <el-select
            v-model="selectedCountry"
            filterable
            placeholder="请选择注册国家"
            :disabled="running"
          >
            <el-option
              v-for="option in countryOptions"
              :key="option.country"
              :label="option.label"
              :value="option.country"
            />
          </el-select>

          <label>代理分组</label>
          <el-select
            v-model="selectedGroup"
            filterable
            placeholder="请选择代理分组"
            :disabled="running || !selectedCountry"
          >
            <el-option
              v-for="option in groupOptions"
              :key="`${option.country}-${option.group}`"
              :label="option.label"
              :value="option.group"
            />
          </el-select>

          <!-- Step 2 -->
          <div class="form-step-header" style="margin-top: 18px;">
            <span class="step-badge">2</span>
            <span>设定处理数量</span>
          </div>

          <label>本次待处理数量</label>
          <el-input-number
            v-model="requestedCount"
            :min="1"
            :max="Math.max(1, availableForSource)"
            :step="1"
            :disabled="running || availableForSource === 0 || store.mongoHealth.status !== 'online'"
            controls-position="right"
          />

          <!-- Quick Preset Buttons -->
          <div class="quick-presets">
            <button type="button" class="preset-btn" :disabled="running" @click="setPresetCount(1)">+1</button>
            <button type="button" class="preset-btn" :disabled="running" @click="setPresetCount(5)">+5</button>
            <button type="button" class="preset-btn" :disabled="running" @click="setPresetCount(10)">+10</button>
            <button type="button" class="preset-btn preset-btn--max" :disabled="running" @click="setPresetCount(-1)">最大可用</button>
          </div>

          <!-- Configuration summary hints -->
          <div class="run-hints">
            <span>当前来源可用 {{ availableForSource }}</span>
            <span>并发 {{ store.settings.concurrency }}</span>
            <span>注册国家 {{ selectedCountry ? countryLabel(selectedCountry) : '未选择' }}</span>
            <span>代理分组 {{ selectedGroup || '未选择' }}</span>
            <span>需要 workspace {{ workspaceRequired }}</span>
            <span>类型 Free</span>
          </div>

          <!-- Step 3 -->
          <div class="run-actions">
            <el-button
              class="start-button"
              type="primary"
              size="large"
              :icon="VideoPlay"
              :loading="running && !store.runState.cancelRequested"
              :disabled="!countValid || running"
              @click="startRun"
            >
              {{ store.runState.status === 'waiting_for_database' ? '等待数据库恢复' : running ? '真实探测运行中' : '启动真实探测' }}
            </el-button>
            <el-button
              v-if="running"
              class="cancel-button"
              type="danger"
              size="large"
              plain
              :loading="store.runState.cancelRequested"
              :disabled="store.runState.cancelRequested"
              @click="cancelRun"
            >
              {{ store.runState.cancelRequested ? '正在取消' : '取消任务' }}
            </el-button>
          </div>

          <!-- Validation Alerts -->
          <el-alert
            v-if="availableForSource === 0"
            type="warning"
            :closable="false"
            :title="selectedEmailSource === 'mailcom_alias' ? '分裂邮箱池为空，请先同步 MailCom Hub' : selectedEmailSource === 'standard' ? '普通邮箱池为空，请先导入邮箱' : '邮箱池为空，请先导入邮箱'"
            show-icon
          />
          <el-alert
            v-else-if="countryOptions.length === 0"
            type="warning"
            :closable="false"
            title="没有已分类且启用的注册代理，请先到配置栏设置代理国家"
            show-icon
          />
          <el-alert
            v-else-if="store.mongoHealth.status !== 'online'"
            type="error"
            :closable="false"
            title="MongoDB 当前不可用，恢复连接后可启动任务"
            show-icon
          />
        </div>
      </article>

      <!-- Right: Progress & Realtime Workers Monitor -->
      <article class="panel progress-panel">
        <div class="progress-heading">
          <div>
            <span>本次任务监控</span>
            <div class="status-live-row">
              <span class="live-pulse" :class="{ 'live-pulse--active': running }" />
              <strong>{{ runStatusLabel() }}</strong>
            </div>
          </div>
          <el-tag
            class="success-rate-tag"
            :type="store.runState.status === 'failed' ? 'danger' : running ? 'warning' : 'success'"
            effect="dark"
            round
          >
            成功率 {{ successRate }}%
          </el-tag>
        </div>

        <el-progress
          :percentage="progress"
          :status="store.runState.status === 'failed' ? 'exception' : store.runState.status === 'completed' ? 'success' : undefined"
          :stroke-width="12"
          striped
          :striped-flow="running"
        />

        <el-alert
          v-if="store.runState.terminalReasonCode === 'roxy_circuit_open'"
          class="circuit-alert"
          type="error"
          :closable="false"
          title="Roxy 连续异常，任务已安全终止；未处理邮箱已释放，请重启 Roxy 后重新发起。"
          show-icon
        />

        <div class="run-summary">
          <div class="summary-pending">
            <span>待处理</span>
            <strong>{{ pendingCount }}</strong>
          </div>
          <div>
            <span>已处理</span>
            <strong>{{ store.runState.processed }}</strong>
          </div>
          <div class="summary-success">
            <span>成功</span>
            <strong>{{ store.runState.succeeded }}</strong>
          </div>
          <div class="summary-failed">
            <span>失败</span>
            <strong>{{ store.runState.failed }}</strong>
          </div>
        </div>

        <div class="worker-overview">
          <span>活动 worker</span>
          <strong>{{ store.runState.activeWorkers }} / {{ store.runState.workerCount }}</strong>
        </div>

        <div v-if="store.runWorkers.length" class="worker-list">
          <div
            v-for="worker in store.runWorkers"
            :key="worker.workerId"
            class="worker-row"
          >
            <div class="worker-main">
              <span class="worker-sequence">#{{ worker.sequence }}</span>
              <strong class="worker-email" :title="worker.email">{{ worker.email }}</strong>
              <code class="worker-ip">{{ worker.egressIp || '等待出口 IP' }}</code>
              <el-tag
                :type="worker.status === 'failed' ? 'danger' : worker.status === 'success' ? 'success' : worker.status === 'partial_success' ? 'warning' : 'info'"
                size="small"
                effect="dark"
              >
                {{ workerStageLabel(worker.stage) }} · {{ formatElapsed(worker.stageElapsedMs) }}
              </el-tag>
            </div>
            <code v-if="workerDiagnostic(worker)" class="worker-diagnostic">
              {{ workerDiagnostic(worker) }}
            </code>
          </div>
        </div>

        <div class="rule-note">
          <el-icon><CircleCheck /></el-icon>
          <span>所有 worker 共享一个 workspace；每个 worker 使用独立进程、代理和临时指纹窗口。</span>
        </div>
      </article>
    </div>

    <!-- Bottom: JSONL Log Terminal with Search & Filters -->
    <article class="panel log-panel">
      <div class="log-toolbar">
        <div>
          <h3>任务日志终端</h3>
          <p>UTF-8 JSONL · 最近保留 10 次 · 敏感凭据自动脱敏</p>
        </div>
        <div class="log-actions">
          <!-- Log Search Input -->
          <el-input
            v-model="logSearchKeyword"
            placeholder="搜索日志关键词 / 邮箱..."
            class="log-search-input"
            clearable
            :prefix-icon="Search"
            size="small"
          />

          <!-- Log Level Radio Buttons -->
          <div class="log-level-filters">
            <button
              type="button"
              class="level-btn"
              :class="{ active: selectedLogLevel === 'all' }"
              @click="selectedLogLevel = 'all'"
            >
              全部
            </button>
            <button
              type="button"
              class="level-btn level-btn--success"
              :class="{ active: selectedLogLevel === 'success' }"
              @click="selectedLogLevel = 'success'"
            >
              成功
            </button>
            <button
              type="button"
              class="level-btn level-btn--warning"
              :class="{ active: selectedLogLevel === 'warning' }"
              @click="selectedLogLevel = 'warning'"
            >
              警告
            </button>
            <button
              type="button"
              class="level-btn level-btn--danger"
              :class="{ active: selectedLogLevel === 'error' }"
              @click="selectedLogLevel = 'error'"
            >
              错误
            </button>
          </div>

          <el-tag :type="store.logServiceOnline ? 'success' : 'warning'" effect="dark" round size="small">
            {{ store.logServiceOnline ? '日志在线' : '日志离线' }}
          </el-tag>

          <el-select
            :model-value="store.selectedLogRunId"
            class="history-select"
            placeholder="选择历史任务"
            size="small"
            @change="selectHistory"
          >
            <el-option
              v-for="item in historyOptions"
              :key="item.runId"
              :label="`${formatTime(item.startedAt)} · ${item.lastEvent}`"
              :value="item.runId"
            />
          </el-select>

          <el-button :icon="Refresh" circle size="small" aria-label="刷新日志列表" @click="refreshHistory" />
          <el-button :icon="DocumentCopy" size="small" :disabled="!logText" @click="copyLogs">复制</el-button>
          <el-button :icon="Download" size="small" :disabled="!logText" @click="downloadLogs">下载</el-button>
        </div>
      </div>

      <el-alert
        v-if="store.logError"
        class="log-alert"
        type="warning"
        :closable="false"
        :title="store.logError"
        show-icon
      />

      <div ref="logViewport" class="log-viewport">
        <div v-if="!filteredLogs.length" class="empty-log">
          <el-icon><CircleClose /></el-icon>
          <span>{{ logSearchKeyword || selectedLogLevel !== 'all' ? '未找到符合条件的过滤日志' : '暂无任务日志，启动一次真实探测后将在这里实时显示。' }}</span>
        </div>
        <div
          v-for="(entry, index) in filteredLogs"
          :key="`${entry.timestamp}-${entry.event}-${index}`"
          class="log-row"
          :class="`log-row--${entry.level}`"
        >
          <time>{{ formatTime(entry.timestamp) }}</time>
          <span class="log-level">{{ logLevelLabel(entry.level) }}</span>
          <code>{{ entry.event }}</code>
          <strong v-if="entry.email">{{ entry.email }}</strong>
          <p>{{ entry.message }}</p>
        </div>
      </div>
    </article>
  </section>
</template>

<style scoped>
.launch-view {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

/* Community Banner */
.community-banner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 12px 18px;
  border-color: rgba(2, 132, 199, 0.3);
  background: linear-gradient(90deg, #f0f9ff 0%, #e0f2fe 100%);
  cursor: pointer;
  box-shadow: 0 4px 14px rgba(14, 165, 233, 0.08);
  transition: all var(--transition-fast);
}

.community-banner:hover {
  border-color: var(--accent);
  box-shadow: 0 6px 18px rgba(14, 165, 233, 0.16);
  transform: translateY(-1px);
}

.banner-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.banner-icon {
  display: grid;
  width: 36px;
  height: 36px;
  flex: 0 0 36px;
  place-items: center;
  border-radius: var(--radius-sm);
  background: #ffffff;
  border: 1px solid rgba(2, 132, 199, 0.25);
  color: var(--accent);
  font-size: 18px;
  box-shadow: 0 2px 6px rgba(2, 132, 199, 0.12);
}

.banner-text strong {
  display: block;
  font-size: 13px;
  color: var(--accent-strong);
  letter-spacing: 0.01em;
}

.banner-text span {
  font-size: 11px;
  color: var(--text-secondary);
}

/* Launch Heading */
.launch-heading {
  align-items: center;
}

.heading-badges {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

/* Launch Metrics */
.launch-metrics {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
}

.metric-card {
  position: relative;
  min-height: 160px;
  padding: 20px;
  overflow: hidden;
  background: #ffffff;
  border: 1px solid var(--border-subtle);
  box-shadow: var(--shadow-panel);
}

.metric-card::before {
  content: '';
  position: absolute;
  top: -24px;
  right: -24px;
  width: 90px;
  height: 90px;
  border-radius: 50%;
  filter: blur(36px);
  opacity: 0.12;
  pointer-events: none;
}

.metric-card--mail::before { background: var(--accent); }
.metric-card--plus::before { background: var(--success); }
.metric-card--free::before { background: var(--warning); }

.metric-title {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: var(--text-secondary);
  font-size: 12px;
  font-weight: 600;
}

.metric-title .el-icon {
  color: var(--accent);
  font-size: 18px;
}

.metric-card > strong {
  display: block;
  margin: 14px 0 12px;
  font-size: 36px;
  font-weight: 900;
  line-height: 1;
  letter-spacing: -0.04em;
  color: var(--text-primary);
}

.metric-card > p,
.metric-card > small {
  color: var(--text-muted);
  font-size: 11px;
}

.metric-breakdown {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
  flex-wrap: wrap;
}

.metric-breakdown span {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 8px;
  border: 1px solid var(--border-subtle);
  border-radius: 6px;
  color: var(--text-secondary);
  background: #f8fafc;
  font-size: 11px;
}

.dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
}

.dot--green { background: var(--success); }
.dot--amber { background: var(--warning); }
.dot--muted { background: var(--text-muted); }

/* Launch Workspace Layout */
.launch-workspace {
  display: grid;
  grid-template-columns: minmax(320px, 0.76fr) minmax(460px, 1.24fr);
  gap: 16px;
}

.start-panel,
.progress-panel {
  padding: 22px;
  background: #ffffff;
  border: 1px solid var(--border-subtle);
  box-shadow: var(--shadow-panel);
}

.section-heading {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.section-heading h3,
.section-heading p,
.log-toolbar h3,
.log-toolbar p {
  margin: 0;
}

.section-heading h3,
.log-toolbar h3 {
  font-size: 15px;
  font-weight: 700;
  color: var(--text-primary);
}

.section-heading p,
.log-toolbar p {
  margin-top: 4px;
  color: var(--text-muted);
  font-size: 12px;
}

.section-icon {
  display: grid;
  width: 40px;
  height: 40px;
  flex: 0 0 40px;
  place-items: center;
  border: 1px solid rgba(2, 132, 199, 0.25);
  border-radius: var(--radius-sm);
  color: var(--accent);
  background: #f0f9ff;
  box-shadow: 0 2px 8px rgba(14, 165, 233, 0.12);
}

/* Step Header */
.form-step-header {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  font-weight: 700;
  color: var(--accent-strong);
  margin-bottom: 10px;
}

.step-badge {
  display: grid;
  width: 18px;
  height: 18px;
  place-items: center;
  border-radius: 50%;
  background: var(--accent);
  color: #ffffff;
  font-size: 10px;
  font-weight: 900;
}

.run-form label {
  display: block;
  margin-bottom: 6px;
  color: var(--text-secondary);
  font-size: 11px;
  font-weight: 600;
}

.run-form .el-input-number {
  width: 100%;
}

.source-row {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: 8px;
  margin-bottom: 14px;
}

.source-row .el-select {
  width: 100%;
}

.quick-presets {
  display: flex;
  gap: 6px;
  margin-top: 8px;
  margin-bottom: 14px;
}

.preset-btn {
  flex: 1;
  height: 28px;
  border: 1px solid var(--border-subtle);
  border-radius: 6px;
  background: #f8fafc;
  color: var(--text-secondary);
  font-size: 11px;
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-fast);
}

.preset-btn:hover:not(:disabled) {
  border-color: var(--accent);
  color: var(--accent-strong);
  background: #e0f2fe;
}

.preset-btn--max {
  flex: 1.5;
  color: var(--accent-strong);
  border-color: rgba(2, 132, 199, 0.3);
  background: #f0f9ff;
}

.run-hints {
  display: flex;
  justify-content: space-between;
  gap: 8px;
  margin: 10px 0 16px;
  color: var(--text-muted);
  font-size: 10px;
  flex-wrap: wrap;
}

.start-button {
  width: 100%;
}

.run-actions {
  display: flex;
  gap: 10px;
  margin-bottom: 12px;
}

.run-actions .cancel-button {
  min-width: 112px;
}

/* Progress Panel */
.progress-heading,
.log-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.progress-heading {
  margin-bottom: 20px;
}

.progress-heading > div span {
  display: block;
  color: var(--text-muted);
  font-size: 10px;
}

.status-live-row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 4px;
}

.status-live-row strong {
  font-size: 18px;
  font-weight: 800;
  color: var(--text-primary);
}

.live-pulse {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--text-muted);
}

.live-pulse--active {
  background: var(--success);
  box-shadow: 0 0 10px var(--success-glow);
  animation: pulse 1.6s infinite;
}

@keyframes pulse {
  0% { transform: scale(0.95); opacity: 0.7; }
  50% { transform: scale(1.3); opacity: 1; }
  100% { transform: scale(0.95); opacity: 0.7; }
}

.success-rate-tag {
  display: inline-flex;
  min-width: 118px;
  height: 34px;
  align-items: center;
  justify-content: center;
  font-size: 13px;
  font-weight: 900;
  letter-spacing: 0.02em;
  text-align: center;
}

.success-rate-tag :deep(.el-tag__content) {
  width: 100%;
  color: inherit;
  text-align: center;
}

.run-summary {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  margin-top: 22px;
}

.run-summary div {
  padding: 12px;
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-sm);
  background: #f8fafc;
  transition: all var(--transition-fast);
}

.run-summary div:hover {
  border-color: var(--accent);
  background: #f0f9ff;
}

.run-summary span,
.run-summary strong {
  display: block;
}

.run-summary span {
  color: var(--text-muted);
  font-size: 10px;
}

.run-summary strong {
  margin-top: 6px;
  font-size: 22px;
  font-weight: 800;
  color: var(--text-primary);
}

.summary-success strong { color: var(--success); }
.summary-failed strong { color: var(--danger); }

.worker-overview {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 18px;
  color: var(--text-muted);
  font-size: 12px;
  font-weight: 600;
}

.worker-overview strong { color: var(--accent); }

.worker-list {
  display: grid;
  gap: 8px;
  max-height: 240px;
  margin-top: 10px;
  overflow-y: auto;
}

.circuit-alert {
  margin-top: 14px;
}

.worker-row {
  display: block;
  padding: 10px 12px;
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-sm);
  background: #f8fafc;
  font-size: 11px;
  transition: border-color var(--transition-fast);
}

.worker-row:hover {
  border-color: var(--accent);
  background: #f0f9ff;
}

.worker-main {
  display: grid;
  grid-template-columns: 34px minmax(160px, 1fr) minmax(120px, 0.7fr) auto;
  gap: 8px;
  align-items: center;
}

.worker-sequence { color: var(--text-muted); font-weight: 700; }
.worker-email { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; color: var(--text-primary); }
.worker-ip { color: var(--accent); font-family: "SFMono-Regular", Consolas, monospace; font-weight: 600; }

.worker-diagnostic {
  display: block;
  margin: 6px 0 0 42px;
  color: var(--danger);
  font-size: 10px;
}

.rule-note {
  display: flex;
  gap: 8px;
  margin-top: 16px;
  color: var(--text-muted);
  font-size: 11px;
}

.rule-note .el-icon {
  flex: 0 0 auto;
  color: var(--accent);
  margin-top: 2px;
}

/* Log Terminal Panel */
.log-panel {
  overflow: hidden;
  background: #ffffff;
  border: 1px solid var(--border-subtle);
  box-shadow: var(--shadow-panel);
}

.log-toolbar {
  padding: 16px 20px;
  border-bottom: 1px solid var(--border-subtle);
  background: #f8fafc;
}

.log-actions {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.log-search-input {
  width: 200px;
}

.log-level-filters {
  display: inline-flex;
  border: 1px solid var(--border-subtle);
  border-radius: 6px;
  overflow: hidden;
  background: #ffffff;
}

.level-btn {
  height: 28px;
  padding: 0 8px;
  border: 0;
  border-right: 1px solid var(--border-subtle);
  background: transparent;
  color: var(--text-secondary);
  font-size: 10px;
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-fast);
}

.level-btn:last-child {
  border-right: 0;
}

.level-btn.active {
  background: #e0f2fe;
  color: var(--accent-strong);
}

.level-btn--success.active { background: rgba(5, 150, 105, 0.12); color: var(--success); }
.level-btn--warning.active { background: rgba(217, 119, 6, 0.12); color: var(--warning); }
.level-btn--danger.active { background: rgba(225, 29, 72, 0.12); color: var(--danger); }

.history-select {
  width: 220px;
}

.log-alert {
  margin: 12px 20px 0;
}

.log-viewport {
  overflow: auto;
  min-height: 260px;
  max-height: 440px;
  padding: 10px 0;
  background: #0f172a;
}

.log-row {
  display: grid;
  grid-template-columns: 118px 44px 150px minmax(150px, 220px) minmax(260px, 1fr);
  gap: 10px;
  align-items: start;
  min-width: 920px;
  padding: 7px 18px;
  border-left: 2px solid transparent;
  font-family: "SFMono-Regular", Consolas, monospace;
  font-size: 11px;
  transition: background var(--transition-fast);
}

.log-row:hover { background: rgba(255, 255, 255, 0.05); }
.log-row--success { border-left-color: var(--success); }
.log-row--warning { border-left-color: var(--warning); }
.log-row--error { border-left-color: var(--danger); }

.log-row time,
.log-row code {
  color: #94a3b8;
}

.log-row strong {
  overflow: hidden;
  color: #7dd3fc;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.log-row p {
  margin: 0;
  color: #e2e8f0;
}

.log-level {
  color: #38bdf8;
  font-weight: 700;
}

.log-row--success .log-level { color: #34d399; }
.log-row--warning .log-level { color: #fbbf24; }
.log-row--error .log-level { color: #f87171; }

.empty-log {
  display: flex;
  min-height: 240px;
  align-items: center;
  justify-content: center;
  gap: 8px;
  color: #94a3b8;
  font-size: 13px;
}

@media (max-width: 1080px) {
  .launch-metrics,
  .launch-workspace {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .community-banner {
    flex-direction: column;
    align-items: flex-start;
  }

  .launch-heading,
  .log-toolbar {
    align-items: stretch;
    flex-direction: column;
  }

  .run-summary {
    grid-template-columns: repeat(2, 1fr);
  }

  .log-actions,
  .history-select,
  .log-search-input {
    width: 100%;
  }
}
</style>


