<template>
  <div class="camera-imaging-principle">
    <div class="visualization-container">
      <div class="visualization-item">
        <h4>单相机物理模型</h4>
        <div ref="cameraModelContainer" class="canvas-container"></div>
      </div>
      <div class="visualization-item">
        <h4>成像原理交互图</h4>
        <div ref="imagingContainer" class="canvas-container"></div>
      </div>
    </div>
    <div class="controls">
      <div class="control-group">
        <label>物体距离 (cm)</label>
        <input type="range" min="10" max="100" v-model.number="objectDistance" @input="updateImaging">
        <div class="value-display">{{ objectDistance }} cm</div>
      </div>
      <div class="control-group">
        <label>焦距 (cm)</label>
        <input type="range" min="1" max="20" v-model.number="focalLength" @input="updateImaging">
        <div class="value-display">{{ focalLength }} cm</div>
      </div>
      <button class="btn" @click="resetView">重置视图</button>
    </div>
    <div class="info-panel">
      <h4>成像原理</h4>
      <p>相机成像基于凸透镜成像原理，物体发出的光线通过镜头折射后在感光元件上形成倒立的实像。</p>
      <div class="formula">
        <p>成像公式：1/f = 1/u + 1/v</p>
        <p>放大率：m = v/u = h'/h</p>
      </div>
      <div class="calculation-result">
        <p>像距：{{ imageDistance.toFixed(2) }} cm</p>
        <p>放大率：{{ magnification.toFixed(2) }}</p>
        <p>像高：{{ imageHeight.toFixed(2) }} cm</p>
      </div>
    </div>
  </div>
</template>

<script>
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

export default {
  name: 'CameraImagingPrinciple',
  data() {
    return {
      // 相机物理模型场景
      cameraModelScene: null,
      cameraModelCamera: null,
      cameraModelRenderer: null,
      cameraModelControls: null,
      cameraModel: null,
      
      // 成像原理场景
      imagingScene: null,
      imagingCamera: null,
      imagingRenderer: null,
      imagingControls: null,
      object: null,
      lens: null,
      image: null,
      lightRays: [],
      
      objectDistance: 50,
      focalLength: 10,
      objectHeight: 10
    }
  },
  computed: {
    imageDistance() {
      // 1/f = 1/u + 1/v
      const u = this.objectDistance / 100 // 转换为米
      const f = this.focalLength / 100 // 转换为米
      if (u === f) return Infinity
      return (1 / (1/f - 1/u)) * 100 // 转换回厘米
    },
    magnification() {
      if (this.imageDistance === Infinity) return 0
      return this.imageDistance / this.objectDistance
    },
    imageHeight() {
      return this.objectHeight * this.magnification
    }
  },
  mounted() {
    this.initCameraModel()
    this.initImagingScene()
    this.updateImaging()
    this.animate()
  },
  beforeUnmount() {
    if (this.animationId) {
      cancelAnimationFrame(this.animationId)
    }
    if (this.cameraModelRenderer) {
      this.cameraModelRenderer.dispose()
    }
    if (this.imagingRenderer) {
      this.imagingRenderer.dispose()
    }
  },
  methods: {
    // 初始化相机物理模型
    initCameraModel() {
      // 创建场景
      this.cameraModelScene = new THREE.Scene()
      this.cameraModelScene.background = new THREE.Color(0x1a1a2e)
      
      // 创建相机
      const container = this.$refs.cameraModelContainer
      this.cameraModelCamera = new THREE.PerspectiveCamera(75, container.clientWidth / container.clientHeight, 0.1, 1000)
      this.cameraModelCamera.position.z = 5
      
      // 创建渲染器
      this.cameraModelRenderer = new THREE.WebGLRenderer({ antialias: true })
      this.cameraModelRenderer.setSize(container.clientWidth, container.clientHeight)
      container.appendChild(this.cameraModelRenderer.domElement)
      
      // 添加轨道控制器
      this.cameraModelControls = new OrbitControls(this.cameraModelCamera, this.cameraModelRenderer.domElement)
      this.cameraModelControls.enableDamping = true
      this.cameraModelControls.dampingFactor = 0.05
      
      // 添加光源
      const ambientLight = new THREE.AmbientLight(0xffffff, 0.5)
      this.cameraModelScene.add(ambientLight)
      
      const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8)
      directionalLight.position.set(1, 1, 1)
      this.cameraModelScene.add(directionalLight)
      
      // 创建相机模型
      this.createCameraModel()
    },
    
    // 创建相机物理模型
    createCameraModel() {
      // 创建相机主体
      const cameraBody = new THREE.Group()
      
      // 相机机身
      const bodyGeometry = new THREE.BoxGeometry(2, 1, 1)
      const bodyMaterial = new THREE.MeshPhongMaterial({ color: 0x333333 })
      const body = new THREE.Mesh(bodyGeometry, bodyMaterial)
      cameraBody.add(body)
      
      // 相机镜头
      const lensGeometry = new THREE.CylinderGeometry(0.3, 0.5, 0.8, 32)
      const lensMaterial = new THREE.MeshPhongMaterial({ color: 0x666666 })
      const lens = new THREE.Mesh(lensGeometry, lensMaterial)
      lens.position.x = 1
      lens.rotation.z = Math.PI / 2
      cameraBody.add(lens)
      
      // 镜头前端
      const lensFrontGeometry = new THREE.CylinderGeometry(0.2, 0.2, 0.1, 32)
      const lensFrontMaterial = new THREE.MeshPhongMaterial({ color: 0x000000 })
      const lensFront = new THREE.Mesh(lensFrontGeometry, lensFrontMaterial)
      lensFront.position.x = 1.5
      lensFront.rotation.z = Math.PI / 2
      cameraBody.add(lensFront)
      
      // 相机顶部
      const topGeometry = new THREE.BoxGeometry(1.5, 0.2, 0.8)
      const topMaterial = new THREE.MeshPhongMaterial({ color: 0x444444 })
      const top = new THREE.Mesh(topGeometry, topMaterial)
      top.position.y = 0.6
      cameraBody.add(top)
      
      // 相机取景器
      const viewfinderGeometry = new THREE.BoxGeometry(0.5, 0.1, 0.3)
      const viewfinderMaterial = new THREE.MeshPhongMaterial({ color: 0x222222 })
      const viewfinder = new THREE.Mesh(viewfinderGeometry, viewfinderMaterial)
      viewfinder.position.set(0.5, 0.7, 0)
      cameraBody.add(viewfinder)
      
      // 相机底座
      const baseGeometry = new THREE.BoxGeometry(1.8, 0.1, 0.9)
      const baseMaterial = new THREE.MeshPhongMaterial({ color: 0x555555 })
      const base = new THREE.Mesh(baseGeometry, baseMaterial)
      base.position.y = -0.55
      cameraBody.add(base)
      
      this.cameraModel = cameraBody
      this.cameraModelScene.add(cameraBody)
    },
    
    // 初始化成像原理场景
    initImagingScene() {
      // 创建场景
      this.imagingScene = new THREE.Scene()
      this.imagingScene.background = new THREE.Color(0x1a1a2e)
      
      // 创建相机
      const container = this.$refs.imagingContainer
      this.imagingCamera = new THREE.PerspectiveCamera(75, container.clientWidth / container.clientHeight, 0.1, 1000)
      this.imagingCamera.position.set(0, 0, 10)
      
      // 创建渲染器
      this.imagingRenderer = new THREE.WebGLRenderer({ antialias: true })
      this.imagingRenderer.setSize(container.clientWidth, container.clientHeight)
      container.appendChild(this.imagingRenderer.domElement)
      
      // 添加轨道控制器
      this.imagingControls = new OrbitControls(this.imagingCamera, this.imagingRenderer.domElement)
      this.imagingControls.enableDamping = true
      this.imagingControls.dampingFactor = 0.05
      
      // 添加光源
      const ambientLight = new THREE.AmbientLight(0xffffff, 0.5)
      this.imagingScene.add(ambientLight)
      
      const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8)
      directionalLight.position.set(1, 1, 1)
      this.imagingScene.add(directionalLight)
      
      // 创建场景物体
      this.createImagingObjects()
    },
    
    // 创建成像原理场景物体
    createImagingObjects() {
      // 创建物体
      const objectGeometry = new THREE.BoxGeometry(2, this.objectHeight / 10, 1)
      const objectMaterial = new THREE.MeshPhongMaterial({ color: 0xff6b6b })
      this.object = new THREE.Mesh(objectGeometry, objectMaterial)
      this.imagingScene.add(this.object)
      
      // 创建镜头
      const lensGeometry = new THREE.CylinderGeometry(1, 1, 0.2, 32)
      const lensMaterial = new THREE.MeshPhongMaterial({ color: 0x64c8ff, transparent: true, opacity: 0.5 })
      this.lens = new THREE.Mesh(lensGeometry, lensMaterial)
      this.lens.rotation.z = Math.PI / 2
      this.imagingScene.add(this.lens)
      
      // 创建像
      const imageGeometry = new THREE.PlaneGeometry(2, this.objectHeight / 10)
      const imageMaterial = new THREE.MeshPhongMaterial({ color: 0x4ecdc4, side: THREE.DoubleSide })
      this.image = new THREE.Mesh(imageGeometry, imageMaterial)
      this.imagingScene.add(this.image)
    },
    
    // 更新成像原理
    updateImaging() {
      // 清除旧的光线
      this.lightRays.forEach(ray => {
        this.imagingScene.remove(ray)
      })
      this.lightRays = []
      
      // 更新物体位置
      this.object.position.x = -this.objectDistance / 10
      
      // 更新镜头位置
      this.lens.position.x = 0
      
      // 更新像的位置和大小
      if (this.imageDistance !== Infinity && this.imageDistance > 0) {
        this.image.position.x = this.imageDistance / 10
        this.image.scale.y = this.magnification
        this.image.rotation.y = Math.PI // 倒立
      } else {
        this.image.position.x = 10 // 移到远处
        this.image.scale.y = 0.1
      }
      
      // 创建光线
      this.createLightRays()
    },
    
    // 创建光线
    createLightRays() {
      // 从物体顶部发出的光线
      const topPoint = new THREE.Vector3(
        this.object.position.x,
        this.object.position.y + this.objectHeight / 20,
        0
      )
      
      // 从物体底部发出的光线
      const bottomPoint = new THREE.Vector3(
        this.object.position.x,
        this.object.position.y - this.objectHeight / 20,
        0
      )
      
      // 镜头中心
      const lensCenter = new THREE.Vector3(0, 0, 0)
      
      // 像的顶部和底部
      const imageTop = new THREE.Vector3(
        this.image.position.x,
        this.image.position.y + (this.imageHeight / 20) * this.magnification,
        0
      )
      
      const imageBottom = new THREE.Vector3(
        this.image.position.x,
        this.image.position.y - (this.imageHeight / 20) * this.magnification,
        0
      )
      
      // 创建光线
      this.createRay(topPoint, lensCenter, imageBottom)
      this.createRay(bottomPoint, lensCenter, imageTop)
      this.createRay(topPoint, new THREE.Vector3(0, 0.5, 0), imageBottom)
      this.createRay(bottomPoint, new THREE.Vector3(0, -0.5, 0), imageTop)
    },
    
    // 创建光线
    createRay(start, through, end) {
      const points = [start, through, end]
      const geometry = new THREE.BufferGeometry().setFromPoints(points)
      const material = new THREE.LineBasicMaterial({ color: 0xffff00, linewidth: 2 })
      const ray = new THREE.Line(geometry, material)
      this.imagingScene.add(ray)
      this.lightRays.push(ray)
    },
    
    // 动画循环
    animate() {
      this.animationId = requestAnimationFrame(this.animate)
      
      // 更新相机模型场景
      if (this.cameraModelControls) {
        this.cameraModelControls.update()
      }
      if (this.cameraModelRenderer && this.cameraModelScene && this.cameraModelCamera) {
        this.cameraModelRenderer.render(this.cameraModelScene, this.cameraModelCamera)
      }
      
      // 更新成像原理场景
      if (this.imagingControls) {
        this.imagingControls.update()
      }
      if (this.imagingRenderer && this.imagingScene && this.imagingCamera) {
        this.imagingRenderer.render(this.imagingScene, this.imagingCamera)
      }
    },
    
    // 重置视图
    resetView() {
      this.objectDistance = 50
      this.focalLength = 10
      this.updateImaging()
      
      // 重置相机模型视图
      if (this.cameraModelCamera) {
        this.cameraModelCamera.position.set(0, 0, 5)
      }
      if (this.cameraModelControls) {
        this.cameraModelControls.reset()
      }
      
      // 重置成像原理视图
      if (this.imagingCamera) {
        this.imagingCamera.position.set(0, 0, 10)
      }
      if (this.imagingControls) {
        this.imagingControls.reset()
      }
    }
  }
}
</script>

<style scoped>
.camera-imaging-principle {
  width: 100%;
  min-height: 400px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.visualization-container {
  display: flex;
  gap: 20px;
  width: 100%;
  flex-wrap: wrap;
}

.visualization-item {
  flex: 1;
  min-width: 300px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.visualization-item h4 {
  color: #64c8ff;
  margin: 0;
  font-size: 1.1em;
}

.canvas-container {
  width: 100%;
  height: 300px;
  border-radius: 10px;
  overflow: hidden;
  background: rgba(0, 0, 0, 0.5);
}

.controls {
  display: flex;
  gap: 30px;
  align-items: center;
  flex-wrap: wrap;
  justify-content: center;
  width: 100%;
  max-width: 800px;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
  min-width: 200px;
}

.control-group label {
  color: #ccc;
  font-weight: bold;
  font-size: 0.9em;
}

.control-group input[type="range"] {
  width: 100%;
  height: 8px;
  border-radius: 4px;
  background: rgba(255, 255, 255, 0.2);
  outline: none;
  -webkit-appearance: none;
}

.control-group input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #64c8ff;
  cursor: pointer;
  box-shadow: 0 0 10px rgba(100, 200, 255, 0.5);
  transition: transform 0.2s;
}

.control-group input[type="range"]::-webkit-slider-thumb:hover {
  transform: scale(1.2);
}

.value-display {
  text-align: right;
  font-size: 1.1em;
  color: #64c8ff;
  font-weight: bold;
}

.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 20px;
  background: linear-gradient(135deg, #64c8ff, #4169e1);
  color: #fff;
  font-size: 0.9em;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(100, 200, 255, 0.4);
}

.info-panel {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 20px;
  margin-top: 10px;
  width: 100%;
  max-width: 800px;
}

.info-panel h4 {
  color: #64c8ff;
  margin-bottom: 15px;
  text-align: center;
}

.info-panel p {
  color: #ccc;
  line-height: 1.6;
  margin-bottom: 10px;
}

.formula {
  background: rgba(100, 200, 255, 0.1);
  padding: 15px;
  border-radius: 8px;
  margin: 15px 0;
  text-align: center;
  font-family: 'Times New Roman', serif;
  font-size: 1.1em;
  color: #64c8ff;
}

.calculation-result {
  background: rgba(78, 205, 196, 0.1);
  padding: 15px;
  border-radius: 8px;
  margin-top: 15px;
}

.calculation-result p {
  color: #4ecdc4;
  font-weight: bold;
  margin: 5px 0;
}

@media (max-width: 768px) {
  .canvas-container {
    height: 300px;
  }
  
  .controls {
    flex-direction: column;
    gap: 20px;
    align-items: stretch;
  }
  
  .control-group {
    min-width: 100%;
  }
}
</style>