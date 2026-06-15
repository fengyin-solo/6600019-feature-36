<template>
  <div class="flex flex-col gap-2">
    <div v-for="(comp, idx) in components" :key="comp.key" class="bg-gray-900 rounded-xl p-3">
      <h3 class="text-xs text-gray-400 mb-1">{{ comp.label }}</h3>
      <v-chart
        :ref="el => setChartRef(comp.key, el)"
        :option="chartOptions[comp.key]"
        :autoresize="true"
        class="h-40"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { LineChart } from 'echarts/charts'
import { GridComponent, TooltipComponent, MarkLineComponent, DataZoomComponent } from 'echarts/components'
import VChart from 'vue-echarts'
import { useSeismicStore } from '../store/seismic'
import type { EChartsOption, ECharts } from 'echarts'
import { computed, reactive, watch, nextTick, ref, onBeforeUnmount } from 'vue'

use([CanvasRenderer, LineChart, GridComponent, TooltipComponent, MarkLineComponent, DataZoomComponent])

const store = useSeismicStore()

const components = [
  { key: 'bhz' as const, label: 'BHZ (垂直分量)', color: '#22d3ee' },
  { key: 'bhn' as const, label: 'BHN (南北分量)', color: '#a78bfa' },
  { key: 'bhe' as const, label: 'BHE (东西分量)', color: '#34d399' },
]

type ComponentKey = 'bhz' | 'bhn' | 'bhe'

const chartVRefs = reactive<Record<ComponentKey, any>>({
  bhz: null,
  bhn: null,
  bhe: null,
})

const chartInstances = reactive<Record<ComponentKey, ECharts | null>>({
  bhz: null,
  bhn: null,
  bhe: null,
})

const eventBoundRefs = reactive<Record<ComponentKey, boolean>>({
  bhz: false,
  bhn: false,
  bhe: false,
})

function setChartRef(key: ComponentKey, el: any) {
  chartVRefs[key] = el
  nextTick(() => tryBindChartEvents(key))
}

function tryGetEChartsInstance(key: ComponentKey): ECharts | null {
  const vref = chartVRefs[key]
  if (!vref) return null
  if (typeof vref.getEchartsInstance === 'function') {
    try {
      const inst = vref.getEchartsInstance()
      if (inst) return inst
    } catch {}
  }
  if (vref.chart) {
    const ref = vref.chart
    const inst = typeof ref === 'function' ? ref() : (ref?.value ?? ref)
    if (inst) return inst
  }
  const exposed = (vref as any).__v_skip ? vref : null
  if (exposed && typeof exposed.getOption === 'function') {
    return exposed as unknown as ECharts
  }
  return null
}

function tryBindChartEvents(key: ComponentKey, retries = 3) {
  if (eventBoundRefs[key]) return
  const inst = tryGetEChartsInstance(key)
  if (!inst) {
    if (retries > 0) {
      setTimeout(() => tryBindChartEvents(key, retries - 1), 50)
    }
    return
  }
  chartInstances[key] = inst
  eventBoundRefs[key] = true
  inst.on('dataZoom', (params: any) => onDataZoom(key, params))
}

watch(
  () => store.waveform,
  (wf) => {
    if (wf) {
      components.forEach(c => {
        if (!eventBoundRefs[c.key]) {
          setTimeout(() => tryBindChartEvents(c.key, 5), 100)
        }
      })
    }
  }
)

onBeforeUnmount(() => {
  components.forEach(c => {
    const inst = chartInstances[c.key]
    if (inst) {
      inst.off('dataZoom')
    }
  })
})

const waveformData = computed(() => {
  const wf = store.waveform
  if (!wf) return null
  const step = 5
  return {
    time: wf.time.filter((_, i) => i % step === 0),
    bhz: wf.bhz.filter((_, i) => i % step === 0),
    bhn: wf.bhn.filter((_, i) => i % step === 0),
    bhe: wf.bhe.filter((_, i) => i % step === 0),
  }
})

function buildChartOption(key: ComponentKey, color: string): EChartsOption {
  const wfData = waveformData.value
  if (!wfData) {
    return {}
  }
  const time = wfData.time
  const data = wfData[key]
  const timeMax = time[time.length - 1]

  const markLines = store.picks.map(p => ({
    xAxis: p.time,
    label: { formatter: p.type, color: p.type === 'P' ? '#ef4444' : '#3b82f6', fontSize: 14, fontWeight: 'bold' as const },
    lineStyle: { color: p.type === 'P' ? '#ef4444' : '#3b82f6', width: 2, type: 'dashed' as const }
  }))

  const viewRange = store.viewRange
  const xMin = viewRange ? Math.max(0, viewRange.start) : 0
  const xMax = viewRange ? Math.min(timeMax, viewRange.end) : timeMax

  const dataZoomOpts: any[] = [
    {
      type: 'inside',
      xAxisIndex: 0,
      startValue: xMin,
      endValue: xMax,
      zoomLock: false,
      moveOnMouseMove: true,
      moveOnMouseWheel: true,
      preventDefaultMouseMove: true,
    },
  ]

  if (key === 'bhe') {
    dataZoomOpts.push({
      type: 'slider',
      xAxisIndex: 0,
      startValue: xMin,
      endValue: xMax,
      height: 20,
      bottom: 5,
      borderColor: 'transparent',
      backgroundColor: '#1f2937',
      fillerColor: 'rgba(34, 211, 238, 0.2)',
      handleStyle: { color: '#22d3ee' },
      moveHandleStyle: { color: '#22d3ee' },
      textStyle: { color: '#666' },
    })
  }

  return {
    tooltip: { trigger: 'axis', formatter: (params: any) => `t=${params[0].value[0].toFixed(2)}s\namp=${params[0].value[1].toFixed(4)}` },
    grid: key === 'bhe'
      ? { left: 50, right: 20, top: 10, bottom: 45 }
      : { left: 50, right: 20, top: 10, bottom: 25 },
    xAxis: { type: 'value', min: 0, max: timeMax, axisLabel: { color: '#666', formatter: '{value}s' } },
    yAxis: { type: 'value', axisLabel: { color: '#666' }, splitLine: { lineStyle: { color: '#1f2937' } } },
    dataZoom: dataZoomOpts,
    series: [{
      type: 'line',
      showSymbol: false,
      lineStyle: { color, width: 1 },
      areaStyle: { color: { type: 'linear', x: 0, y: 0, x2: 0, y2: 1, colorStops: [{ offset: 0, color: color + '33' }, { offset: 1, color: 'transparent' }] } },
      data: time.map((t, i) => [t, data[i]]),
      markLine: { symbol: 'none', data: markLines }
    }]
  }
}

const chartOptions = reactive<Record<ComponentKey, EChartsOption>>({
  bhz: {},
  bhn: {},
  bhe: {},
})

const isSyncingZoom = ref(false)

function updateAllOptions() {
  components.forEach(c => {
    chartOptions[c.key] = buildChartOption(c.key, c.color)
  })
}

watch(
  () => [store.waveform, store.picks],
  () => {
    updateAllOptions()
    nextTick(() => {
      if (store.viewRange) {
        syncZoomToAllCharts()
      }
    })
  },
  { deep: true, immediate: true }
)

function syncZoomToAllCharts() {
  const range = store.viewRange
  if (!range) return
  isSyncingZoom.value = true
  components.forEach(c => {
    const chart = chartInstances[c.key]
    if (chart) {
      chart.dispatchAction({
        type: 'dataZoom',
        startValue: range.start,
        endValue: range.end,
      })
    }
  })
  setTimeout(() => {
    isSyncingZoom.value = false
  }, 50)
}

function onDataZoom(sourceKey: ComponentKey, params: any) {
  if (isSyncingZoom.value) return

  const batch = params.batch ?? [params]
  const fromChart = batch.find((b: any) => b.startValue != null || b.endValue != null)
    ?? batch[0]
  if (!fromChart) return

  const { startValue, endValue } = fromChart
  if (startValue == null || endValue == null) return

  const wfData = waveformData.value
  if (!wfData) return
  const timeMax = wfData.time[wfData.time.length - 1]

  const clampedStart = Math.max(0, Math.min(startValue, endValue))
  const clampedEnd = Math.min(timeMax, Math.max(startValue, endValue))

  store.setViewRange({ start: clampedStart, end: clampedEnd })

  isSyncingZoom.value = true
  components.forEach(c => {
    if (c.key === sourceKey) return
    const chart = chartInstances[c.key]
    if (chart) {
      chart.dispatchAction({
        type: 'dataZoom',
        startValue: clampedStart,
        endValue: clampedEnd,
      })
    }
  })
  setTimeout(() => {
    isSyncingZoom.value = false
  }, 50)
}
</script>
