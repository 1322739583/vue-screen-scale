<template>
  <div class="screen-scale-root">
    <div class="screen-scale-center" ref="scaleRef">
      <div class="big-screen-scale">
        <div class="main-content">
          <div class="left-group">
            <div class="area area-large" ref="chartLarge">
              <!-- 左上区域（最大） -->
            </div>
            <div class="area area-bottom" ref="chartBottom">
              <!-- 左下区域（小） -->
            </div>
          </div>
          <div class="area area-right" ref="chartRight">
            <!-- 右侧区域（小） -->
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import * as echarts from 'echarts'

const chartLarge = ref(null)
const chartRight = ref(null)
const chartBottom = ref(null)
const scaleRef = ref(null)
const DESIGN_WIDTH = 1920
const DESIGN_HEIGHT = 1080

function setScale() {
  const root = scaleRef.value
  if (!root) return
  const ww = window.innerWidth //浏览器窗口宽度
  const wh = window.innerHeight //浏览器窗口高度
  /**取最小值是为了显示完整，必定能显示完整内容，只是上下左右可能出现空白。
   * 取最大值会内容溢出，显示不完整。
   */
  const scale = Math.min(ww / DESIGN_WIDTH, wh / DESIGN_HEIGHT)
  root.style.transform = `translate(-50%, -50%) scale(${scale})`
  root.style.left = '50%'
  root.style.top = '50%'
  /**
   * 以中心为变换基点，对scale 或 rotate会产生影响，但是目前已经通过平移实现居中，
   * 对scale是没效果的，但是考虑到扩展性，还是对rotate有影响。
   *  */
  root.style.transformOrigin = 'center center'
  root.style.width = DESIGN_WIDTH + 'px'
  root.style.height = DESIGN_HEIGHT + 'px'

  root.style.position = 'absolute'
}

function resizeCharts() {
  ;[chartLarge.value, chartRight.value, chartBottom.value].forEach((el) => {
    if (el && el.echartInstance) {
      el.echartInstance.resize()
    }
  })
}

function handleResize() {
  setScale()
  resizeCharts()
}

onMounted(() => {
  setScale()
  window.addEventListener('resize', handleResize)
  // 左上最大区域
  if (chartLarge.value) {
    chartLarge.value.echartInstance = echarts.init(chartLarge.value)
    chartLarge.value.echartInstance.setOption({
      title: { text: '销售趋势' },
      tooltip: {},
      xAxis: { data: ['一月', '二月', '三月', '四月', '五月', '六月'] },
      yAxis: {},
      series: [{ type: 'bar', data: [120, 200, 150, 80, 70, 110] }],
    })
  }
  // 右侧小区域
  if (chartRight.value) {
    chartRight.value.echartInstance = echarts.init(chartRight.value)
    chartRight.value.echartInstance.setOption({
      title: { text: '用户来源' },
      tooltip: {},
      legend: { data: ['直接访问', '搜索引擎'] },
      series: [
        {
          type: 'pie',
          radius: '60%',
          data: [
            { value: 335, name: '直接访问' },
            { value: 310, name: '搜索引擎' },
          ],
        },
      ],
    })
  }
  // 左下小区域
  if (chartBottom.value) {
    chartBottom.value.echartInstance = echarts.init(chartBottom.value)
    chartBottom.value.echartInstance.setOption({
      title: { text: '活跃度' },
      tooltip: {},
      xAxis: { type: 'category', data: ['周一', '周二', '周三', '周四', '周五', '周六', '周日'] },
      yAxis: { type: 'value' },
      series: [{ type: 'line', data: [150, 230, 224, 218, 135, 147, 260] }],
    })
  }
})
onBeforeUnmount(() => {
  window.removeEventListener('resize', handleResize)
})
</script>

<style scoped>
.screen-scale-root {
  position: fixed;
  left: 0;
  top: 0;
  width: 100vw;
  height: 100vh;
  background: #181c2a;
  overflow: hidden;
  z-index: 1;
}
.screen-scale-center {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
}
.big-screen-scale {
  width: 1920px;
  height: 1080px;
  background: #181c2a;
  overflow: hidden;
  box-sizing: border-box;
  padding: 0;
}
.main-content {
  display: flex;
  flex-direction: row;
  height: 100%;
  width: 100%;
  gap: 16px;
  padding: 24px;
  box-sizing: border-box;
}
.left-group {
  display: flex;
  flex-direction: column;
  flex: 2.5;
  gap: 16px;
  min-width: 0;
  height: 100%;
}
.area {
  box-sizing: border-box;
  background: rgba(255, 255, 255, 0.04);
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
  transition: all 0.3s;
  min-width: 0;
  min-height: 0;
  display: flex;
  width: 100%;
  height: 100%;
}
.area-large {
  flex: 3;
  min-height: 0;
  height: 0;
  width: 100%;
}
.area-bottom {
  flex: 1.1;
  min-height: 0;
  height: 0;
  width: 100%;
}
.area-right {
  flex: 1.2;
  min-width: 220px;
  min-height: 0;
  display: flex;
  height: 100%;
  width: 100%;
}
</style>
