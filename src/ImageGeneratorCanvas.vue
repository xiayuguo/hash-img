<template>
  <div class="generator-container">
    <!-- 预览区域 -->
    <div class="preview-section">
      <canvas ref="canvas" class="border border-gray-300"></canvas>
    </div>

    <!-- 控制区域 -->
    <div class="control-section">
      <div class="control-content">
        <h2 class="text-2xl font-bold mb-6 text-gray-800">图片配置</h2>
        
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <!-- 第一列 -->
          <div class="space-y-6">
            <div class="form-group">
              <label class="block mb-2 font-medium">宽度:</label>
              <div class="flex items-center gap-2">
                <input 
                  v-model.number="width" 
                  type="number" 
                  min="100" 
                  class="w-full p-2 border border-gray-300 rounded"
                >
                <span class="whitespace-nowrap">px</span>
              </div>
            </div>
            
            <div class="form-group">
              <label class="block mb-2 font-medium">高度:</label>
              <div class="flex items-center gap-2">
                <input 
                  v-model.number="height" 
                  type="number" 
                  min="100" 
                  class="w-full p-2 border border-gray-300 rounded"
                >
                <span class="whitespace-nowrap">px</span>
              </div>
            </div>
            
            <div class="form-group">
              <label class="block mb-2 font-medium">背景类型:</label>
              <select 
                v-model="bgType"
                class="w-full p-2 border border-gray-300 rounded"
              >
                <option value="color">纯色</option>
                <option value="image">图片</option>
              </select>
            </div>
            
            <div class="form-group" v-if="bgType === 'color'">
              <label class="block mb-2 font-medium">背景颜色:</label>
              <div class="flex items-center gap-3">
                <input 
                  v-model="bgColor" 
                  type="color" 
                  class="w-12 h-8 p-1 border border-gray-300 rounded"
                >
                <span class="text-sm">{{ bgColor }}</span>
              </div>
            </div>
            
            <div class="form-group" v-if="bgType === 'image'">
              <label class="block mb-2 font-medium">背景图片URL:</label>
              <input 
                v-model="bgImage" 
                type="text" 
                placeholder="输入图片URL"
                class="w-full p-2 border border-gray-300 rounded"
              >
            </div>
          </div>
          
          <!-- 第二列 -->
          <div class="space-y-6">
            <div class="form-group">
              <label class="block mb-2 font-medium">文本内容:</label>
              <textarea 
                v-model="textContent" 
                rows="3" 
                placeholder="输入要显示的文本"
                class="w-full p-2 border border-gray-300 rounded resize-y min-h-80px"
              ></textarea>
            </div>
            
            <div class="form-group">
              <label class="block mb-2 font-medium">文本颜色:</label>
              <div class="flex items-center gap-3">
                <input 
                  v-model="textColor" 
                  type="color" 
                  class="w-12 h-8 p-1 border border-gray-300 rounded"
                >
                <span class="text-sm">{{ textColor }}</span>
              </div>
            </div>
            
            <div class="form-group">
              <label class="block mb-2 font-medium">字体大小:</label>
              <div class="flex items-center gap-2">
                <input 
                  v-model.number="fontSize" 
                  type="number" 
                  min="8" 
                  class="w-full p-2 border border-gray-300 rounded"
                >
                <span class="whitespace-nowrap">px</span>
              </div>
            </div>
            
            <div class="form-group">
              <label class="block mb-2 font-medium">字体粗细:</label>
              <select 
                v-model="fontWeight"
                class="w-full p-2 border border-gray-300 rounded"
              >
                <option value="normal">正常</option>
                <option value="bold">加粗</option>
              </select>
            </div>
            
            <div class="form-group">
              <label class="block mb-2 font-medium">#标记颜色:</label>
              <div class="flex items-center gap-3">
                <input 
                  v-model="hashColor" 
                  type="color" 
                  class="w-12 h-8 p-1 border border-gray-300 rounded"
                >
                <span class="text-sm">{{ hashColor }}</span>
              </div>
            </div>
            
            <div class="form-group">
              <label class="block mb-2 font-medium">#标记大小:</label>
              <div class="flex items-center gap-2">
                <input 
                  v-model.number="hashSize" 
                  type="number" 
                  min="10" 
                  class="w-full p-2 border border-gray-300 rounded"
                >
                <span class="whitespace-nowrap">px</span>
              </div>
            </div>
            <div class="form-group">
              <label class="block mb-2 font-medium">#标记水平位置:</label>
              <div class="flex items-center gap-2">
                <input 
                  v-model.number="hashX" 
                  type="number" 
                  min="0" 
                  :max="width - 50"
                  class="w-full p-2 border border-gray-300 rounded"
                >
                <span class="whitespace-nowrap">px</span>
              </div>
            </div>
            
            <div class="form-group">
              <label class="block mb-2 font-medium">#标记垂直位置:</label>
              <div class="flex items-center gap-2">
                <input 
                  v-model.number="hashY" 
                  type="number" 
                  min="0" 
                  :max="height"
                  class="w-full p-2 border border-gray-300 rounded"
                >
                <span class="whitespace-nowrap">px</span>
              </div>
            </div>
            
            <!-- 重置位置按钮 -->
            <button 
              @click="resetHashPosition"
              class="w-full p-2 bg-gray-200 text-gray-700 rounded hover:bg-gray-300 transition-colors"
            >
              重置#标记位置到默认
            </button>
          </div>
        </div>
        
        <div class="flex gap-4 mt-8">
          <button 
            @click="downloadImage('png')"
            class="flex-1 p-3 bg-blue-600 text-white rounded hover:bg-blue-700 transition-colors"
          >
            下载 PNG
          </button>
          <button 
            @click="downloadImage('jpeg')"
            class="flex-1 p-3 bg-green-600 text-white rounded hover:bg-green-700 transition-colors"
          >
            下载 JPEG
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'

// 常量数据
const defaultHashX = 120

// 响应式数据
const width = ref(800)
const height = ref(600)
const bgType = ref('color')
const bgColor = ref('#3498db')
const bgImage = ref('')
const textContent = ref('示例文本')
const textColor = ref('#ffffff')
const fontSize = ref(32)
const fontWeight = ref('normal')
const hashColor = ref('#ffffff')
const hashSize = ref(80)
const hashX = ref(defaultHashX)
const hashY = ref(0)

const canvas = ref(null)
const ctx = ref(null)


// 初始化 Canvas
const initCanvas = () => {
  if (!canvas.value) return
  
  ctx.value = setupCanvas(canvas.value, width.value, height.value);
  drawCanvas()
}

// 绘制 Canvas
const drawCanvas = () => {
  if (!ctx.value) return
  
  // 清空画布
  ctx.value.clearRect(0, 0, width.value, height.value)
  
  // 绘制背景
  if (bgType.value === 'color') {
    ctx.value.fillStyle = bgColor.value
    ctx.value.fillRect(0, 0, width.value, height.value)
  } else if (bgType.value === 'image' && bgImage.value) {
    drawBackgroundImage()
  }
  
  // 绘制 Hash 标记
  drawHashMark()
  
  // 绘制文本
  drawText()
}


// 获取精确的文本高度
function getTextHeight(ctx, text, font) {
  ctx.save();
  ctx.font = font;
  const metrics = ctx.measureText(text);
  const height = metrics.actualBoundingBoxAscent + metrics.actualBoundingBoxDescent;
  ctx.restore();
  return height;
}

// 绘制背景图片
const drawBackgroundImage = () => {
  const img = new Image()
  img.crossOrigin = 'Anonymous'
  img.onload = () => {
    ctx.value.drawImage(img, 0, 0, width.value, height.value)
    // 重新绘制其他元素（因为图片是异步加载）
    drawHashMark()
    drawText()
  }
  img.onerror = () => {
    console.error('背景图片加载失败')
    // 使用备用背景色
    ctx.value.fillStyle = '#cccccc'
    ctx.value.fillRect(0, 0, width.value, height.value)
    drawHashMark()
    drawText()
  }
  img.src = bgImage.value
}

// 绘制 Hash 标记
const drawHashMark = () => {
  ctx.value.fillStyle = hashColor.value
  ctx.value.font = `bold ${hashSize.value}px sans-serif`
  ctx.value.textAlign = 'left'
  ctx.value.textBaseline = 'middle'

  // 使用Math.round确保像素对齐
  const x = Math.round(hashX.value)
  const y = Math.round(hashY.value)
  
  ctx.value.fillText('#', x, y)
}

// 文本垂直居中绘制函数
const drawCenteredText = (ctx, text, x, y, maxWidth, font, color) => {
  ctx.save();
  ctx.font = font;
  ctx.fillStyle = color;
  
  // 关键测量逻辑
  const metrics = ctx.measureText(text);
  const yPos = y + (metrics.actualBoundingBoxAscent - metrics.actualBoundingBoxDescent) / 2;
  
  ctx.textBaseline = 'alphabetic';
  ctx.textAlign = 'center';
  ctx.fillText(text, x, yPos, maxWidth);
  ctx.restore();
};

// 绘制文本
const drawText = () => {
  const font = `${fontWeight.value} ${fontSize.value}px sans-serif`
  drawCenteredText(ctx.value, textContent.value, width.value / 2, height.value / 2, width.value, font, textColor.value)
}

// 文本换行处理
const wrapText = (text, maxWidth, fontSize) => {
  const words = text.split(' ')
  const lines = []
  let currentLine = words[0]
  
  ctx.value.font = `${fontWeight.value} ${fontSize.value}px sans-serif`
  
  for (let i = 1; i < words.length; i++) {
    const word = words[i]
    const width = ctx.value.measureText(currentLine + ' ' + word).width
    if (width < maxWidth) {
      currentLine += ' ' + word
    } else {
      lines.push(currentLine)
      currentLine = word
    }
  }
  lines.push(currentLine)
  return lines
}

// 下载图片
const downloadImage = (format) => {
  if (!canvas.value) return
  
  const mimeType = format === 'png' ? 'image/png' : 'image/jpeg'
  const fileName = `generated-image.${format}`
  
  canvas.value.toBlob((blob) => {
    const url = URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = url
    link.download = fileName
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    setTimeout(() => {
      URL.revokeObjectURL(url)
    }, 100)
  }, mimeType, 0.92) // 0.92 是 JPEG 质量参数
}

// 重置位置函数
const resetHashPosition = () => {
  hashX.value = defaultHashX
  hashY.value = height.value / 2
}

const setupCanvas = (canvas, width, height) => {
  const dpr = window.devicePixelRatio || 1;
  
  // 设置 canvas 的 CSS 尺寸
  canvas.style.width = `${width}px`;
  canvas.style.height = `${height}px`;
  
  // 设置 canvas 的实际像素尺寸
  canvas.width = width * dpr;
  canvas.height = height * dpr;
  
  const ctx = canvas.getContext('2d');
  
  // 缩放上下文以匹配 CSS 尺寸
  ctx.scale(dpr, dpr);
  
  return ctx;
};

// 初始化 Canvas
onMounted(initCanvas)


watch(height, (newHeight) => {
  hashY.value = newHeight / 2
}, { immediate: true })

// 监听所有配置变化，重新绘制
watch([width, height, bgType, bgColor, bgImage, textContent, textColor, fontSize, fontWeight, hashColor, hashSize, hashX, hashY], 
  drawCanvas,
  { deep: true }
)
</script>

<style scoped>
.generator-container {
  display: grid;
  grid-template-columns: 1fr;
  grid-template-rows: 1fr 1fr;
  height: 100vh;
}

.preview-section {
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: white;
  overflow: auto;
  padding: 2rem;
}

.control-section {
  background-color: #f9fafb;
  overflow-y: auto;
  padding: 2rem;
}

.control-content {
  max-width: 1200px;
  margin: 0 auto;
}

@media (min-width: 1024px) {
  .generator-container {
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 1fr;
  }
}

@media (min-width: 1920px) {
  .generator-container {
    grid-template-columns:1fr 1fr;
  }
  
  .preview-section {
    padding: 4rem;
  }
  
  .control-content {
    max-width: 800px;
  }
}
</style>