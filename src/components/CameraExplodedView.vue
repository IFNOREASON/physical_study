<template>
  <div class="camera-exploded-view">
    <div ref="canvasContainer" class="canvas-container"></div>
    <div class="controls">
      <button class="btn" @click="toggleExplosion">爆炸/组合</button>
      <button class="btn" @click="resetView">重置视图</button>
      <div class="info">
        <p>使用鼠标拖动可旋转模型</p>
        <p>滚轮可缩放模型</p>
      </div>
    </div>
    <div class="component-list">
      <h4>相机组件</h4>
      <ul>
        <li>📷 相机机身</li>
        <li>🔍 镜头系统</li>
        <li>⚡ 快门</li>
        <li>📡 感光元件</li>
        <li>💻 图像处理芯片</li>
        <li>💾 存储系统</li>
        <li>👁️ 取景器</li>
        <li>🎛️ 控制系统</li>
      </ul>
    </div>
  </div>
</template>

<script>
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

export default {
  name: 'CameraExplodedView',
  data() {
    return {
      scene: null,
      camera: null,
      renderer: null,
      controls: null,
      cameraComponents: [],
      isExploded: false,
      originalPositions: []
    }
  },
  mounted() {
    this.initThreeJS()
    this.createCameraComponents()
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
      this.camera.position.z = 8
      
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
    createCameraComponents() {
      // 相机机身
      const bodyGeometry = new THREE.BoxGeometry(2, 1, 1)
      const bodyMaterial = new THREE.MeshPhongMaterial({ color: 0x333333 })
      const body = new THREE.Mesh(bodyGeometry, bodyMaterial)
      this.scene.add(body)
      this.cameraComponents.push(body)
      this.originalPositions.push({ x: 0, y: 0, z: 0 })
      
      // 相机镜头
      const lensGeometry = new THREE.CylinderGeometry(0.3, 0.5, 0.8, 32)
      const lensMaterial = new THREE.MeshPhongMaterial({ color: 0x666666 })
      const lens = new THREE.Mesh(lensGeometry, lensMaterial)
      lens.position.x = 1
      lens.rotation.z = Math.PI / 2
      this.scene.add(lens)
      this.cameraComponents.push(lens)
      this.originalPositions.push({ x: 1, y: 0, z: 0 })
      
      // 镜头前端
      const lensFrontGeometry = new THREE.CylinderGeometry(0.2, 0.2, 0.1, 32)
      const lensFrontMaterial = new THREE.MeshPhongMaterial({ color: 0x000000 })
      const lensFront = new THREE.Mesh(lensFrontGeometry, lensFrontMaterial)
      lensFront.position.x = 1.5
      lensFront.rotation.z = Math.PI / 2
      this.scene.add(lensFront)
      this.cameraComponents.push(lensFront)
      this.originalPositions.push({ x: 1.5, y: 0, z: 0 })
      
      // 相机顶部
      const topGeometry = new THREE.BoxGeometry(1.5, 0.2, 0.8)
      const topMaterial = new THREE.MeshPhongMaterial({ color: 0x444444 })
      const top = new THREE.Mesh(topGeometry, topMaterial)
      top.position.y = 0.6
      this.scene.add(top)
      this.cameraComponents.push(top)
      this.originalPositions.push({ x: 0, y: 0.6, z: 0 })
      
      // 相机取景器
      const viewfinderGeometry = new THREE.BoxGeometry(0.5, 0.1, 0.3)
      const viewfinderMaterial = new THREE.MeshPhongMaterial({ color: 0x222222 })
      const viewfinder = new THREE.Mesh(viewfinderGeometry, viewfinderMaterial)
      viewfinder.position.set(0.5, 0.7, 0)
      this.scene.add(viewfinder)
      this.cameraComponents.push(viewfinder)
      this.originalPositions.push({ x: 0.5, y: 0.7, z: 0 })
      
      // 相机底座
      const baseGeometry = new THREE.BoxGeometry(1.8, 0.1, 0.9)
      const baseMaterial = new THREE.MeshPhongMaterial({ color: 0x555555 })
      const base = new THREE.Mesh(baseGeometry, baseMaterial)
      base.position.y = -0.55
      this.scene.add(base)
      this.cameraComponents.push(base)
      this.originalPositions.push({ x: 0, y: -0.55, z: 0 })
      
      // 感光元件
      const sensorGeometry = new THREE.BoxGeometry(1.2, 0.05, 0.8)
      const sensorMaterial = new THREE.MeshPhongMaterial({ color: 0x888888 })
      const sensor = new THREE.Mesh(sensorGeometry, sensorMaterial)
      sensor.position.set(0, 0, 0.51)
      this.scene.add(sensor)
      this.cameraComponents.push(sensor)
      this.originalPositions.push({ x: 0, y: 0, z: 0.51 })
      
      // 图像处理芯片
      const chipGeometry = new THREE.BoxGeometry(0.8, 0.03, 0.6)
      const chipMaterial = new THREE.MeshPhongMaterial({ color: 0x999999 })
      const chip = new THREE.Mesh(chipGeometry, chipMaterial)
      chip.position.set(0, -0.3, 0)
      this.scene.add(chip)
      this.cameraComponents.push(chip)
      this.originalPositions.push({ x: 0, y: -0.3, z: 0 })
    },
    animate() {
      this.animationId = requestAnimationFrame(this.animate)
      
      if (this.controls) {
        this.controls.update()
      }
      
      if (this.renderer && this.scene && this.camera) {
        this.renderer.render(this.scene, this.camera)
      }
    },
    toggleExplosion() {
      this.isExploded = !this.isExploded
      
      this.cameraComponents.forEach((component, index) => {
        if (this.isExploded) {
          // 爆炸效果
          const direction = new THREE.Vector3(
            (Math.random() - 0.5) * 2,
            (Math.random() - 0.5) * 2,
            (Math.random() - 0.5) * 2
          ).normalize()
          const distance = 2
          component.position.copy(this.originalPositions[index])
          component.position.add(direction.multiplyScalar(distance))
        } else {
          // 组合效果
          component.position.copy(this.originalPositions[index])
        }
      })
    },
    resetView() {
      if (this.camera) {
        this.camera.position.set(0, 0, 8)
      }
      if (this.controls) {
        this.controls.reset()
      }
      
      // 重置到组合状态
      this.isExploded = false
      this.cameraComponents.forEach((component, index) => {
        component.position.copy(this.originalPositions[index])
      })
    }
  }
}
</script>

<style scoped>
.camera-exploded-view {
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

.component-list {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 15px 20px;
  margin-top: 10px;
  width: 100%;
  max-width: 600px;
}

.component-list h4 {
  color: #64c8ff;
  margin-bottom: 10px;
  text-align: center;
}

.component-list ul {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 10px;
}

.component-list li {
  color: #ccc;
  font-size: 0.9em;
  display: flex;
  align-items: center;
  gap: 5px;
}

@media (max-width: 768px) {
  .canvas-container {
    height: 300px;
  }
  
  .controls {
    flex-direction: column;
    gap: 10px;
  }
  
  .component-list ul {
    grid-template-columns: 1fr;
  }
}
</style>