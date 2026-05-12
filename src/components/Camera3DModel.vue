<template>
  <div class="camera-3d-model">
    <div ref="canvasContainer" class="canvas-container"></div>
    <div class="controls">
      <button class="btn" @click="rotateModel">旋转模型</button>
      <button class="btn" @click="resetView">重置视图</button>
      <div class="info">
        <p>使用鼠标拖动可旋转模型</p>
        <p>滚轮可缩放模型</p>
      </div>
    </div>
  </div>
</template>

<script>
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

export default {
  name: 'Camera3DModel',
  data() {
    return {
      scene: null,
      camera: null,
      renderer: null,
      controls: null,
      cameraModel: null,
      isRotating: false
    }
  },
  mounted() {
    this.initThreeJS()
    this.createCameraModel()
    this.animate()
  },
  beforeUnmount() {
    if (this.animationId) {
      cancelAnimationFrame(this.animationId)
    }
    if (this.renderer) {
      this.renderer.dispose()
    }
  },
  methods: {
    initThreeJS() {
      // 创建场景
      this.scene = new THREE.Scene()
      this.scene.background = new THREE.Color(0x1a1a2e)
      
      // 创建相机
      this.camera = new THREE.PerspectiveCamera(75, this.$refs.canvasContainer.clientWidth / this.$refs.canvasContainer.clientHeight, 0.1, 1000)
      this.camera.position.z = 5
      
      // 创建渲染器
      this.renderer = new THREE.WebGLRenderer({ antialias: true })
      this.renderer.setSize(this.$refs.canvasContainer.clientWidth, this.$refs.canvasContainer.clientHeight)
      this.$refs.canvasContainer.appendChild(this.renderer.domElement)
      
      // 添加轨道控制器
      this.controls = new OrbitControls(this.camera, this.renderer.domElement)
      this.controls.enableDamping = true
      this.controls.dampingFactor = 0.05
      
      // 添加光源
      const ambientLight = new THREE.AmbientLight(0xffffff, 0.5)
      this.scene.add(ambientLight)
      
      const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8)
      directionalLight.position.set(1, 1, 1)
      this.scene.add(directionalLight)
    },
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
      const topMaterial = new THREE.MeshPhongMaterial({ color: 0x333333 })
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
      const baseMaterial = new THREE.MeshPhongMaterial({ color: 0x444444 })
      const base = new THREE.Mesh(baseGeometry, baseMaterial)
      base.position.y = -0.55
      cameraBody.add(base)
      
      this.cameraModel = cameraBody
      this.scene.add(cameraBody)
    },
    animate() {
      this.animationId = requestAnimationFrame(this.animate)
      
      if (this.controls) {
        this.controls.update()
      }
      
      if (this.isRotating && this.cameraModel) {
        this.cameraModel.rotation.y += 0.01
      }
      
      if (this.renderer && this.scene && this.camera) {
        this.renderer.render(this.scene, this.camera)
      }
    },
    rotateModel() {
      this.isRotating = !this.isRotating
    },
    resetView() {
      if (this.camera) {
        this.camera.position.set(0, 0, 5)
      }
      if (this.controls) {
        this.controls.reset()
      }
      if (this.cameraModel) {
        this.cameraModel.rotation.set(0, 0, 0)
      }
      this.isRotating = false
    }
  }
}
</script>

<style scoped>
.camera-3d-model {
  width: 100%;
  min-height: 400px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.canvas-container {
  width: 100%;
  height: 400px;
  border-radius: 10px;
  overflow: hidden;
  background: rgba(0, 0, 0, 0.5);
}

.controls {
  display: flex;
  gap: 15px;
  align-items: center;
  flex-wrap: wrap;
  justify-content: center;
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

.info {
  font-size: 0.8em;
  color: #ccc;
  text-align: center;
}

.info p {
  margin: 5px 0;
}

@media (max-width: 768px) {
  .canvas-container {
    height: 300px;
  }
  
  .controls {
    flex-direction: column;
    gap: 10px;
  }
}
</style>