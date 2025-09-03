<template>
  <div class="generator-container">
    <!-- 预览区域 -->
    <div class="preview-section">
      <div ref="pixiContainer" v-show="!loading" class="pixi-renderer"></div>
      <Loading v-show="loading" />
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
                  :max="width"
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
            
            <button 
              @click="resetHashPosition"
              class="w-full p-2 bg-gray-200 text-gray-700 rounded hover:bg-gray-300 transition-colors"
            >
              重置#标记位置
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
          <button 
            @click="downloadImage('webp')"
            class="flex-1 p-3 bg-purple-600 text-white rounded hover:bg-purple-700 transition-colors"
          >
            下载 WebP
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, watch, shallowRef } from 'vue';
import * as PIXI from 'pixi.js';
import { Color, Assets, Sprite, ContainerChild, Container, Application, Text } from 'pixi.js';
import Loading from './Loading.vue';

// 响应式数据
const width = ref<number>(800);
const height = ref<number>(600);
const bgType = ref<'color' | 'image'>('color');
const bgColor = ref<string>('#3498db');
const bgImage = ref<string>('');
const textContent = ref<string>('示例文本');
const textColor = ref<string>('#ffffff');
const fontSize = ref<number>(32);
const fontWeight = ref<'normal' | 'bold'>('normal');
const hashColor = ref<string>('#ffffff');
const hashSize = ref<number>(80);
const hashX = ref<number>(150);
const hashY = ref<number>(300);
const loading = ref(true);

const pixiContainer = ref<HTMLDivElement | null>(null);
const app = shallowRef<Application | null>(null);
const bgSprite = ref<Sprite | null>(null);

// 初始化 PixiJS 应用
const initPixiApp = (): void => {
  if (app.value) {
    app.value.destroy(true);
  }

  app.value = new Application()
  app.value.init({
    width: width.value,
    height: height.value,
    backgroundColor: new Color(bgColor.value).toNumber(),
    antialias: true,
    resolution: window.devicePixelRatio || 1,
    autoDensity: true
  }).then(() => {
    if (pixiContainer.value && app.value) {
      pixiContainer.value.innerHTML = '';
      pixiContainer.value.appendChild(app.value.canvas as HTMLCanvasElement);
    }
    
    // 初始化背景
    bgSprite.value = new PIXI.Sprite();
    if (app.value) {
      app.value.stage.addChildAt(bgSprite.value as unknown as ContainerChild, 0);
    }
    updateDisplay();
  })
};

// 更新显示内容
const updateDisplay = async (): Promise<void> => {
  if (!app.value || !bgSprite.value) return;

  loading.value = true;
  
  // 更新背景
  if (bgType.value === 'color') {
    app.value.renderer.background.color.value = new Color(bgColor.value).toNumber();
    bgSprite.value.texture = PIXI.Texture.EMPTY;
  } else if (bgType.value === 'image' && bgImage.value) {
    try {
      const texture = await Assets.load(bgImage.value);
      bgSprite.value.texture = texture;
      bgSprite.value.width = width.value;
      bgSprite.value.height = height.value;
    } catch (error) {
      console.error('背景图片加载失败:', error);
      bgSprite.value.texture = PIXI.Texture.EMPTY;
      
      app.value.renderer.background.color.value = new Color('#cccccc').toNumber();
    }
  }
  
  // 清除旧内容（保留背景）
  while (app.value.stage.children.length > 1) {
    app.value.stage.removeChildAt(1);
  }
  
  // 添加 Hash 标记
  const hashText = new Text({
    text: "#",
    style: {
      fontSize: hashSize.value,
      fill: hashColor.value,
      fontWeight: "bold",
      align: "center",
    },
  });
  hashText.x = hashX.value;
  hashText.y = hashY.value;
  // v8 推荐用 anchor 属性
  hashText.anchor.set(0.5);
  app.value.stage.addChild(hashText);

  // 添加主文本
  const mainText = new Text({
    text: textContent.value,
    style: {
      fontSize: fontSize.value,
      fill: textColor.value,
      fontWeight: fontWeight.value,
      align: "center",
      wordWrap: true,
      wordWrapWidth: width.value - 100,
      breakWords: true,
    },
  });
  mainText.x = width.value / 2;
  mainText.y = height.value / 2;
  mainText.anchor.set(0.5);
  app.value.stage.addChild(mainText);
  setTimeout(() => {
    loading.value = false;
  }, 2000);
  loading.value = false;
};

// 重置Hash标记位置
const resetHashPosition = (): void => {
  hashX.value = 150;
  hashY.value = height.value / 2;
};

// 下载图片
const downloadImage = async (format: 'png' | 'jpeg' | 'webp'): Promise<void> => {
  if (!app.value) return;
  
  try {
    const offscreenCanvas = document.createElement('canvas');
    const offscreenCtx = offscreenCanvas.getContext('2d');
    if (!offscreenCtx) throw new Error('无法获取 2D 上下文');
    
    const scale = 2;

    offscreenCanvas.width = width.value * scale;
    offscreenCanvas.height = height.value * scale;
    offscreenCtx.fillStyle = bgColor.value;
    offscreenCtx.fillRect(0, 0, offscreenCanvas.width, offscreenCanvas.height);
    
    const originalWidth = app.value.renderer.width;
    const originalHeight = app.value.renderer.height;
    app.value.renderer.resize(width.value * scale, height.value * scale);
    
    const extract = app.value.renderer.extract;
    const canvas = extract.canvas(app.value.stage as Container);

    offscreenCtx.drawImage(canvas as unknown as HTMLCanvasElement, 0, 0);
    
    app.value.renderer.resize(originalWidth, originalHeight);
    
    const blob = await new Promise<Blob | null>(resolve => {
      offscreenCanvas.toBlob(resolve, `image/${format}`, format === 'png' ? 1 : 0.92);
    });
    
    if (!blob) throw new Error('生成图片失败');
    
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `design-${width.value}x${height.value}-${Date.now()}.${format}`;
    link.click();
    
    setTimeout(() => {
      URL.revokeObjectURL(url);
    }, 100);
    
  } catch (error) {
    console.error('下载失败:', error);
    alert('图片导出失败，请重试');
  }
};

// 监听所有参数变化
watch([
  width, height, bgType, bgColor, bgImage, 
  textContent, textColor, fontSize, fontWeight,
  hashColor, hashSize, hashX, hashY
], () => {
  if (app.value) {
    if (width.value !== app.value.renderer.width || height.value !== app.value.renderer.height) {
      initPixiApp();
    } else {
      updateDisplay();
    }
  }
}, { deep: true });

// 初始化
onMounted(initPixiApp);
</script>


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

.pixi-renderer {
  max-width: 100%;
  max-height: 100%;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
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

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: #4b5563;
}

input, select, textarea {
  width: 100%;
  padding: 0.5rem;
  border: 1px solid #e5e7eb;
  border-radius: 0.375rem;
  transition: border-color 0.2s, box-shadow 0.2s;
}

input:focus, select:focus, textarea:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
  outline: none;
}

button {
  transition: all 0.3s ease;
}

button:hover {
  transform: translateY(-1px);
}

@media (min-width: 1024px) {
  .generator-container {
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 1fr;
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
</style>