<script setup>
import { ref, watch } from 'vue'

const svgElement = ref(null)

// CSDN 178 100
// 响应式数据
const width = ref(800)  // 默认更大的宽度以适应大屏
const height = ref(600) // 默认更大的高度以适应大屏
const bgType = ref('color')
const bgColor = ref('#3498db')
const bgImage = ref('')
const textContent = ref('示例文本')
const textColor = ref('#ffffff')
const fontSize = ref(32) // 更大的默认字体大小
const fontWeight = ref('normal')

// Hash 标记配置
const hashColor = ref('#ffffff')
const hashSize = ref(80) // 更大的默认hash大小
const hashX = ref(30) // 水平位置
const hashY = ref(0)  // 垂直位置，将在watch中初始化


// 自动计算垂直居中位置
watch(height, (newHeight) => {
  hashY.value = newHeight / 2
}, { immediate: true })

// 重置位置函数
const resetHashPosition = () => {
  hashX.value = 30
  hashY.value = height.value / 2
}

// // 下载图片函数
// const downloadImage = () => {
//   const svgContent = `
//     <svg width="${width.value}" height="${height.value}" xmlns="http://www.w3.org/2000/svg">
//       <rect width="100%" height="100%" fill="${bgType.value === 'color' ? bgColor.value : 'transparent'}"/>
//       ${bgType.value === 'image' && bgImage.value ? 
//         `<image href="${bgImage.value}" width="100%" height="100%" preserveAspectRatio="xMidYMid slice"/>` : ''}
//       <text x="30" y="${height.value / 2}" fill="${hashColor.value}" font-size="${hashSize.value}" 
//             font-weight="bold" dominant-baseline="middle">#</text>
//       <foreignObject x="0" y="0" width="${width.value}" height="${height.value}">
//         <div xmlns="http://www.w3.org/1999/xhtml"
//              style="display: flex; justify-content: center; align-items: center; height: 100%; padding: 30px; 
//                    text-align: center; word-break: break-word; color: ${textColor.value}; 
//                    font-size: ${fontSize.value}px; font-weight: ${fontWeight.value}">
//           ${textContent.value}
//         </div>
//       </foreignObject>
//     </svg>
//   `

//   const svgBlob = new Blob([svgContent], { type: 'image/svg+xml;charset=utf-8' })
//   const url = URL.createObjectURL(svgBlob)

//   const link = document.createElement('a')
//   link.href = url
//   link.download = 'generated-image.svg'
//   document.body.appendChild(link)
//   link.click()
//   document.body.removeChild(link)
  
//   setTimeout(() => {
//     URL.revokeObjectURL(url)
//   }, 100)
// }

// 下载图片函数
const downloadImage = async (format) => {
  if (!svgElement.value) return
  
  if (format === 'svg') {
    // SVG 下载逻辑
    const svgContent = svgElement.value.outerHTML
    const svgBlob = new Blob([svgContent], { type: 'image/svg+xml;charset=utf-8' })
    const url = URL.createObjectURL(svgBlob)

    const link = document.createElement('a')
    link.href = url
    link.download = 'generated-image.svg'
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    
    setTimeout(() => {
      URL.revokeObjectURL(url)
    }, 100)
  } else if (format === 'png') {
    // PNG 下载逻辑
    try {
      const svgContent = svgElement.value.outerHTML
      const canvas = document.createElement('canvas')
      const ctx = canvas.getContext('2d')
      
      // 设置 Canvas 尺寸
      canvas.width = width.value
      canvas.height = height.value
      
      // 创建 SVG 的 Blob URL
      const svgBlob = new Blob([svgContent], { type: 'image/svg+xml;charset=utf-8' })
      const svgUrl = URL.createObjectURL(svgBlob)
      
      // 加载 SVG 到 Canvas
      const img = new Image()
      img.onload = () => {
        ctx.drawImage(img, 0, 0)
        URL.revokeObjectURL(svgUrl)
        
        // 转换为 PNG 并下载
        canvas.toBlob((blob) => {
          const pngUrl = URL.createObjectURL(blob)
          const link = document.createElement('a')
          link.href = pngUrl
          link.download = 'generated-image.png'
          document.body.appendChild(link)
          link.click()
          document.body.removeChild(link)
          
          setTimeout(() => {
            URL.revokeObjectURL(pngUrl)
          }, 100)
        }, 'image/png')
      }
      
      img.onerror = () => {
        console.error('加载 SVG 图片失败')
        alert('生成 PNG 失败，请重试')
        URL.revokeObjectURL(svgUrl)
      }
      
      img.src = svgUrl
    } catch (error) {
      console.error('生成 PNG 失败:', error)
      alert('生成 PNG 失败，请重试')
    }
  }
}
</script>
<template>
  <div class="generator-container">
    <!-- 预览区域 -->
    <div class="preview-section">
      <div 
        class="image-container"
        :style="{
          width: `${width}px`,
          height: `${height}px`
        }"
      >
        <svg 
          ref="svgElement"
          :width="width" 
          :height="height" 
          xmlns="http://www.w3.org/2000/svg"
          class="absolute inset-0"
        >
          <rect 
            width="100%" 
            height="100%" 
            :fill="bgType === 'color' ? bgColor : 'transparent'"
          />
          <image 
            v-if="bgType === 'image' && bgImage" 
            :href="bgImage" 
            width="100%" 
            height="100%" 
            preserveAspectRatio="xMidYMid slice"
          />
          <text 
            :x="hashX" 
            :y="hashY" 
            :fill="hashColor" 
            :font-size="hashSize" 
            font-weight="bold" 
            text-anchor="middle"
            dominant-baseline="middle"
          >
            #
          </text>
          <foreignObject 
            x="0" 
            y="0" 
            :width="width" 
            :height="height" 
          >
            <div 
              xmlns="http://www.w3.org/1999/xhtml"
              class="flex justify-center items-center h-full p-5 text-center break-words"
              :style="{
                color: textColor,
                fontSize: `${fontSize}px`,
                fontWeight: fontWeight
              }"
            >
              {{ textContent }}
            </div>
          </foreignObject>
        </svg>
      </div>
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
            @click="downloadImage('svg')"
            class="flex-1 p-3 bg-blue-600 text-white rounded hover:bg-blue-700 transition-colors"
          >
            下载 SVG
          </button>
          <button 
            @click="downloadImage('png')"
            class="flex-1 p-3 bg-green-600 text-white rounded hover:bg-green-700 transition-colors"
          >
            下载 PNG
          </button>
        </div>
      </div>
    </div>
  </div>
</template>



<style scoped>
.generator-container {
  display: grid;
  grid-template-columns: 1fr;
  grid-template-rows: 1fr 1fr;
  height: 100vh;
  width: 100vw;
}

.preview-section {
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: white;
  overflow: auto;
  padding: 2rem;
}

.image-container {
  position: relative;
  border: 1px solid #e5e7eb;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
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
  
  .preview-section {
    padding: 3rem;
  }
  
  .control-section {
    padding: 3rem;
  }
}

@media (min-width: 1920px) {
  .generator-container {
    grid-template-columns: 1.2fr 0.8fr;
  }
  
  .preview-section {
    padding: 4rem;
  }
  
  .control-content {
    max-width: 800px;
  }
}

.form-group label {
  color: #4b5563;
}

input, select, textarea {
  transition: border-color 0.2s, box-shadow 0.2s;
}

input:focus, select:focus, textarea:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
  outline: none;
}
</style>