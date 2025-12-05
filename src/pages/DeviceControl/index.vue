<template>
  <div class="device-control-page">
    <a-card shadow="hover" class="page-card">
      <template #header>
        <div class="card-header">
          <div class="card-title">
            <h2>设备控制</h2>
            <a-tag color="blue" class="device-count-tag">{{ devices.length }} 个设备</a-tag>
          </div>
          <div class="card-actions">
            <a-button type="primary" @click="refreshDevices" :loading="refreshing">
              <template #icon>
                <icon name="refresh" :spin="refreshing" />
              </template>
              刷新设备列表
            </a-button>
          </div>
        </div>
      </template>

      <!-- 设备列表 -->
      <div class="device-list">
        <a-row :gutter="[16, 16]">
          <a-col :xs="24" :sm="12" :md="8" :lg="6" v-for="device in devices" :key="device.id">
            <a-card shadow="hover" class="device-card" :class="{ 'device-offline': !device.online }">
              <div class="device-header">
                <div class="device-title">
                  <a-icon :icon="getDeviceIcon(device.type)" class="device-type-icon" />
                  <h3>{{ device.name }}</h3>
                </div>
                <a-tag :color="device.online ? 'green' : 'red'" class="status-tag">
                  {{ device.online ? '在线' : '离线' }}
                </a-tag>
              </div>
              
              <div class="device-info">
                <div class="info-item">
                  <span class="info-label">类型</span>
                  <span class="info-value">{{ getDeviceTypeName(device.type) }}</span>
                </div>
                <div class="info-item">
                  <span class="info-label">状态</span>
                  <span class="info-value">{{ getDeviceStatusName(device.status) }}</span>
                </div>
              </div>

              <!-- 开关型设备控制 -->
              <div v-if="device.type === 'light' || device.type === 'socket'" class="device-controls">
                <div class="control-section">
                  <span class="control-label">{{ device.type === 'light' ? '灯光' : '插座' }}</span>
                  <div class="control-wrapper">
                    <a-switch
                      v-model="device.status"
                      :active-value="'on'"
                      :inactive-value="'off'"
                      @change="handleDeviceControl(device)"
                      :disabled="!device.online"
                      size="medium"
                    >
                    </a-switch>
                    <span class="control-status">{{ device.status === 'on' ? '开启' : '关闭' }}</span>
                  </div>
                </div>
                <!-- 灯光亮度调节 -->
                <div v-if="device.type === 'light' && device.status === 'on'" class="brightness-control">
                  <span class="control-label">亮度</span>
                  <div class="slider-wrapper">
                    <a-slider
                      v-model="device.params.brightness"
                      :min="0"
                      :max="100"
                      @change="handleDeviceControl(device)"
                      :disabled="!device.online"
                      :show-tooltip="false"
                    >
                    </a-slider>
                    <span class="brightness-value">{{ device.params.brightness || 0 }}%</span>
                  </div>
                </div>
              </div>

              <!-- 调节型设备控制 -->
              <div v-else-if="device.type === 'air conditioner' || device.type === 'curtain'" class="device-controls">
                <div class="control-section">
                  <span class="control-label">{{ device.type === 'air conditioner' ? '空调' : '窗帘' }}</span>
                  <div class="slider-wrapper">
                    <a-slider
                      v-model="device.params.brightness"
                      :min="0"
                      :max="100"
                      @change="handleDeviceControl(device)"
                      :disabled="!device.online"
                    >
                    </a-slider>
                    <span class="slider-value">{{ device.params.brightness || 0 }}%</span>
                  </div>
                </div>
              </div>

              <!-- 传感器设备状态 -->
              <div v-else-if="device.type === 'sensor'" class="device-sensor">
                <div class="sensor-item">
                  <a-icon icon="temperature" class="sensor-icon" />
                  <div class="sensor-info">
                    <span class="sensor-label">温度</span>
                    <span class="sensor-value">{{ device.params.temperature || 0 }}°C</span>
                  </div>
                </div>
                <div class="sensor-item">
                  <a-icon icon="water" class="sensor-icon" />
                  <div class="sensor-info">
                    <span class="sensor-label">湿度</span>
                    <span class="sensor-value">{{ device.params.humidity || 0 }}%</span>
                  </div>
                </div>
              </div>

              <!-- 操作按钮 -->
              <div class="device-actions">
                <a-button type="primary" size="small" @click="viewDeviceDetails(device)" class="detail-btn">
                  <template #icon>
                    <icon name="eye" />
                  </template>
                  查看详情
                </a-button>
              </div>
            </a-card>
          </a-col>
        </a-row>
      </div>

      <!-- 设备详情对话框 -->
      <a-modal
        v-model:visible="detailDialogVisible"
        title="设备详情"
        width="60%"
        :footer="false"
      >
        <div v-if="selectedDevice" class="device-detail">
          <a-descriptions :column="2" border :size="'large'">
            <a-descriptions-item label="设备ID">{{ selectedDevice.id }}</a-descriptions-item>
            <a-descriptions-item label="设备名称">{{ selectedDevice.name }}</a-descriptions-item>
            <a-descriptions-item label="设备类型">{{ getDeviceTypeName(selectedDevice.type) }}</a-descriptions-item>
            <a-descriptions-item label="设备状态">{{ getDeviceStatusName(selectedDevice.status) }}</a-descriptions-item>
            <a-descriptions-item label="在线状态">
              <a-tag :color="selectedDevice.online ? 'green' : 'red'">
                {{ selectedDevice.online ? '在线' : '离线' }}
              </a-tag>
            </a-descriptions-item>
            <a-descriptions-item label="参数信息" :span="2">
              <pre>{{ JSON.stringify(selectedDevice.params, null, 2) }}</pre>
            </a-descriptions-item>
          </a-descriptions>
        </div>
        <template #footer>
          <div class="dialog-footer">
            <a-button @click="detailDialogVisible = false" type="primary">关闭</a-button>
          </div>
        </template>
      </a-modal>
    </a-card>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import Icon from '@arco-design/web-vue/es/icon'

// 设备列表
const devices = ref([
  {
    id: 'DEV123456',
    name: '智能灯泡',
    type: 'light',
    status: 'on',
    params: {
      brightness: 80,
      color: '#FF0000'
    },
    online: true
  },
  {
    id: 'DEV789012',
    name: '智能插座',
    type: 'socket',
    status: 'off',
    params: {},
    online: true
  },
  {
    id: 'DEV345678',
    name: '温度传感器',
    type: 'sensor',
    status: 'active',
    params: {
      temperature: 25.5,
      humidity: 45
    },
    online: true
  },
  {
    id: 'DEV901234',
    name: '智能窗帘',
    type: 'curtain',
    status: 'open',
    params: {
      brightness: 50,
      position: 50
    },
    online: false
  },
  {
    id: 'DEV456789',
    name: '客厅空调',
    type: 'air conditioner',
    status: 'on',
    params: {
      temperature: 24,
      mode: 'cool',
      fanSpeed: 'medium'
    },
    online: true
  }
])

// 设备详情对话框
const detailDialogVisible = ref(false)
const selectedDevice = ref<any>(null)
const refreshing = ref(false)

// 刷新设备列表
const refreshDevices = () => {
  refreshing.value = true
  console.log('刷新设备列表')
  // 模拟API调用
  setTimeout(() => {
    refreshing.value = false
  }, 1000)
}

// 设备控制
const handleDeviceControl = (device: any) => {
  console.log('控制设备:', device)
  // 这里可以调用API发送控制指令
}

// 查看设备详情
const viewDeviceDetails = (device: any) => {
  selectedDevice.value = device
  detailDialogVisible.value = true
}

// 获取设备图标
const getDeviceIcon = (type: string) => {
  const iconMap: Record<string, string> = {
    light: 'bulb',
    socket: 'power',
    sensor: 'sensor',
    curtain: 'menu-unfold',
    'air conditioner': 'snow'
  }
  return iconMap[type] || 'question'
}

// 获取设备类型名称
const getDeviceTypeName = (type: string) => {
  const typeMap: Record<string, string> = {
    light: '智能灯泡',
    socket: '智能插座',
    sensor: '温度传感器',
    curtain: '智能窗帘',
    'air conditioner': '智能空调'
  }
  return typeMap[type] || type
}

// 获取设备状态名称
const getDeviceStatusName = (status: string) => {
  const statusMap: Record<string, string> = {
    on: '开启',
    off: '关闭',
    active: '活跃',
    open: '打开',
    close: '关闭'
  }
  return statusMap[status] || status
}

// 页面挂载时刷新设备列表
onMounted(() => {
  refreshDevices()
})
</script>

<style scoped>
.device-control-page {
  padding: 0;
}

.page-card {
  margin-bottom: 0;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0;
}

.card-title {
  display: flex;
  align-items: center;
  gap: 12px;
}

.card-title h2 {
  margin: 0;
  font-size: 20px;
  font-weight: 600;
  color: #1d2129;
}

.device-count-tag {
  font-size: 12px;
  height: 20px;
  line-height: 20px;
}

.card-actions {
  display: flex;
  gap: 8px;
}

.device-list {
  margin-top: 0;
  padding: 16px 0 0;
}

.device-card {
  height: 100%;
  display: flex;
  flex-direction: column;
  border-radius: 8px;
  transition: all 0.3s ease;
  border: 1px solid #e8e8e8;
}

.device-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
}

.device-offline {
  opacity: 0.6;
}

.device-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 16px;
}

.device-title {
  display: flex;
  align-items: center;
  gap: 10px;
  flex: 1;
}

.device-type-icon {
  font-size: 20px;
  color: #165dff;
}

.device-title h3 {
  margin: 0;
  font-size: 16px;
  font-weight: 500;
  color: #1d2129;
  flex: 1;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.status-tag {
  font-size: 12px;
  height: 20px;
  line-height: 20px;
  padding: 0 8px;
}

.device-info {
  margin-bottom: 16px;
  padding: 12px;
  background-color: #f9fafb;
  border-radius: 6px;
}

.info-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.info-item:last-child {
  margin-bottom: 0;
}

.info-label {
  font-size: 13px;
  color: #666;
}

.info-value {
  font-size: 13px;
  color: #1d2129;
  font-weight: 500;
}

.device-controls {
  margin: 16px 0;
}

.control-section {
  margin-bottom: 16px;
}

.control-section:last-child {
  margin-bottom: 0;
}

.control-label {
  display: block;
  font-size: 13px;
  color: #666;
  margin-bottom: 8px;
  font-weight: 500;
}

.control-wrapper {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.control-status {
  font-size: 14px;
  color: #1d2129;
  font-weight: 500;
  min-width: 40px;
  text-align: right;
}

.brightness-control {
  margin-top: 16px;
  padding-top: 16px;
  border-top: 1px dashed #e8e8e8;
}

.slider-wrapper {
  display: flex;
  align-items: center;
  gap: 12px;
}

.slider-wrapper .a-slider {
  flex: 1;
}

.brightness-value,
.slider-value {
  font-size: 13px;
  color: #165dff;
  font-weight: 500;
  min-width: 40px;
  text-align: right;
}

.device-sensor {
  margin: 16px 0;
  padding: 16px;
  background-color: #f0f9ff;
  border-radius: 6px;
  border: 1px solid #e0f2fe;
}

.sensor-item {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
}

.sensor-item:last-child {
  margin-bottom: 0;
}

.sensor-icon {
  font-size: 24px;
  color: #165dff;
}

.sensor-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.sensor-label {
  font-size: 12px;
  color: #666;
}

.sensor-value {
  font-size: 20px;
  font-weight: 600;
  color: #1d2129;
}

.device-actions {
  margin-top: auto;
  display: flex;
  justify-content: flex-end;
  padding-top: 16px;
  border-top: 1px solid #f0f0f0;
}

.detail-btn {
  border-radius: 6px;
  font-size: 13px;
  height: 32px;
  line-height: 32px;
  padding: 0 16px;
}

.device-detail {
  padding: 8px 0;
}

.device-detail pre {
  background-color: #f5f7fa;
  padding: 12px;
  border-radius: 6px;
  overflow-x: auto;
  font-size: 13px;
  line-height: 1.6;
  margin: 0;
}

.dialog-footer {
  display: flex;
  justify-content: center;
}
</style>