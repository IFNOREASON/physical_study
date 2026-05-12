<template>
  <div class="university-experiment">
    <div class="electromagnetic-induction-container">
      <div class="scene">
        <div class="magnet" :style="magnetStyle">
          <div class="magnet-north">N</div>
          <div class="magnet-south">S</div>
        </div>
        
        <div class="coil">
          <div class="coil-wire" v-for="i in coilTurns" :key="i" :style="{ transform: `rotate(${i * 360 / coilTurns}deg)` }"></div>
        </div>
        
        <div class="galvanometer">
          <div class="galvanometer-scale">
            <div class="scale-mark" v-for="i in 11" :key="i" :style="{ left: `${(i-1) * 10}%` }">
              {{ i-6 }}
            </div>
          </div>
          <div class="galvanometer-needle" :style="{ transform: `rotate(${needleAngle}deg)` }"></div>
        </div>
        
        <div class="field-lines" v-if="showFieldLines" :style="{ transform: `translateX(${magnetPosition}px)` }">
          <div class="field-line" v-for="i in 20" :key="i" :style="getFieldLineStyle(i)"></div>
        </div>
      </div>
      
      <div class="controls">
        <h3>⚙️ 参数控制</h3>
        
        <div class="control-group">
          <label>磁铁移动速度</label>
          <input type="range" min="1" max="10" v-model.number="magnetSpeed" @input="updateAnimation">
          <div class="value-display">{{ magnetSpeed }}</div>
        </div>
        
        <div class="control-group">
          <label>线圈匝数</label>
          <input type="range" min="5" max="20" v-model.number="coilTurns" @input="updateCoil">
          <div class="value-display">{{ coilTurns }} 匝</div>
        </div>
        
        <div class="control-group">
          <label>磁场强度</label>
          <input type="range" min="1" max="10" v-model.number="magneticField" @input="updateField">
          <div class="value-display">{{ magneticField }}</div>
        </div>
        
        <div class="control-group">
          <label>显示磁场线</label>
          <input type="checkbox" v-model="showFieldLines">
        </div>
        
        <div class="animation-controls">
          <button class="btn btn-primary" @click="toggleAnimation">
            {{ isAnimating ? '⏸️ 暂停动画' : '▶️ 播放动画' }}
          </button>
          <button class="btn btn-secondary" @click="reset">
            🔄 重置
          </button>
        </div>
        
        <div class="induction-info">
          <h4>感应电动势</h4>
          <div class="emf-value">{{ emf.toFixed(2) }} V</div>
          <p>磁通量变化率: {{ fluxChangeRate.toFixed(2) }} Wb/s</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'UniversityExperiment',
  data() {
    return {
      isAnimating: false,
      magnetPosition: 0,
      magnetSpeed: 5,
      coilTurns: 10,
      magneticField: 5,
      showFieldLines: true,
      needleAngle: 0,
      emf: 0,
      fluxChangeRate: 0,
      animationId: null
    }
  },
  computed: {
    magnetStyle() {
      return {
        transform: `translateX(${this.magnetPosition}px)`,
        transition: this.isAnimating ? 'none' : 'transform 0.3s ease'
      }
    }
  },
  methods: {
    updateAnimation() {
      // 触发动画更新
      this.updateValues()
    },
    updateCoil() {
      // 触发线圈更新
      this.updateValues()
    },
    updateField() {
      // 触发磁场更新
      this.updateValues()
    },
    updateValues() {
      // 即使动画未运行，也更新值以反映参数变化
      if (!this.isAnimating) {
        const time = Date.now() / 1000
        const position = Math.sin(time * this.magnetSpeed / 5) * 200
        this.fluxChangeRate = Math.cos(time * this.magnetSpeed / 5) * this.magneticField * this.coilTurns / 10
        this.emf = -this.fluxChangeRate
        this.needleAngle = this.emf * 10
      }
    },
    getFieldLineStyle(index) {
      const angle = (index / 20) * Math.PI * 2
      const radius = 80 + (index % 5) * 20
      const x = Math.cos(angle) * radius
      const y = Math.sin(angle) * radius
      
      return {
        transform: `translate(${x}px, ${y}px) rotate(${angle * 180 / Math.PI}deg)`,
        opacity: 0.6
      }
    },
    animate() {
      if (this.isAnimating) {
        this.magnetPosition = Math.sin(Date.now() / 1000 * this.magnetSpeed / 5) * 200
        
        // 计算磁通量变化率（模拟）
        this.fluxChangeRate = Math.cos(Date.now() / 1000 * this.magnetSpeed / 5) * this.magneticField * this.coilTurns / 10
        
        // 计算感应电动势（法拉第电磁感应定律）
        this.emf = -this.fluxChangeRate
        
        // 更新电流表指针角度
        this.needleAngle = this.emf * 10
        
        this.animationId = requestAnimationFrame(this.animate)
      }
    },
    toggleAnimation() {
      this.isAnimating = !this.isAnimating
      if (this.isAnimating) {
        this.animate()
      } else if (this.animationId) {
        cancelAnimationFrame(this.animationId)
      }
    },
    reset() {
      this.isAnimating = false
      this.magnetPosition = 0
      this.needleAngle = 0
      this.emf = 0
      this.fluxChangeRate = 0
      if (this.animationId) {
        cancelAnimationFrame(this.animationId)
      }
    }
  }
}
</script>

<style scoped>
.university-experiment {
  width: 100%;
  min-height: 400px;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 20px 0;
}

.electromagnetic-induction-container {
  display: flex;
  gap: 40px;
  align-items: center;
  width: 100%;
  max-width: 900px;
}

.scene {
  position: relative;
  width: 500px;
  height: 300px;
  border: 2px solid rgba(100, 200, 255, 0.3);
  border-radius: 10px;
  background: rgba(0, 0, 0, 0.3);
  overflow: hidden;
}

.magnet {
  position: absolute;
  top: 50%;
  left: 100px;
  transform: translateY(-50%);
  width: 80px;
  height: 40px;
  background: linear-gradient(90deg, #ff6b6b, #4ecdc4);
  border-radius: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 15px;
  box-shadow: 0 0 20px rgba(255, 107, 107, 0.5);
  z-index: 2;
}

.magnet-north {
  font-size: 1.2em;
  font-weight: bold;
  color: #fff;
  text-shadow: 0 0 10px rgba(255, 255, 255, 0.8);
}

.magnet-south {
  font-size: 1.2em;
  font-weight: bold;
  color: #fff;
  text-shadow: 0 0 10px rgba(255, 255, 255, 0.8);
}

.coil {
  position: absolute;
  top: 50%;
  right: 100px;
  transform: translateY(-50%);
  width: 120px;
  height: 120px;
  border-radius: 50%;
  border: 2px solid rgba(100, 200, 255, 0.5);
  background: rgba(100, 200, 255, 0.1);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1;
}

.coil-wire {
  position: absolute;
  width: 100%;
  height: 4px;
  background: linear-gradient(90deg, #64c8ff, #4169e1);
  box-shadow: 0 0 10px rgba(100, 200, 255, 0.5);
  transform-origin: center;
}

.galvanometer {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  width: 200px;
  height: 100px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  padding: 15px;
  display: flex;
  flex-direction: column;
  align-items: center;
  backdrop-filter: blur(5px);
}

.galvanometer-scale {
  position: relative;
  width: 160px;
  height: 30px;
  border-bottom: 2px solid rgba(100, 200, 255, 0.5);
  margin-bottom: 10px;
}

.scale-mark {
  position: absolute;
  top: 30px;
  transform: translateX(-50%);
  font-size: 0.8em;
  color: #64c8ff;
}

.galvanometer-needle {
  width: 2px;
  height: 40px;
  background: #ff6b6b;
  transform-origin: bottom center;
  transition: transform 0.1s ease;
  box-shadow: 0 0 5px rgba(255, 107, 107, 0.8);
}

.field-lines {
  position: absolute;
  top: 50%;
  left: 100px;
  transform: translateY(-50%);
  width: 80px;
  height: 80px;
  z-index: 1;
  pointer-events: none;
}

.field-line {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 120px;
  height: 2px;
  background: linear-gradient(90deg, rgba(255, 107, 107, 0.8), rgba(78, 205, 196, 0.8));
  border-radius: 1px;
  box-shadow: 0 0 5px rgba(255, 107, 107, 0.5);
}

.controls {
  display: flex;
  flex-direction: column;
  gap: 20px;
  width: 250px;
}

.controls h3 {
  margin-bottom: 10px;
  font-size: 1.2em;
  border-bottom: 2px solid rgba(100, 200, 255, 0.3);
  padding-bottom: 10px;
  color: #64c8ff;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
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

.control-group input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.value-display {
  text-align: right;
  font-size: 1.1em;
  color: #64c8ff;
  font-weight: bold;
}

.animation-controls {
  display: flex;
  gap: 10px;
  margin-top: 10px;
}

.btn {
  flex: 1;
  padding: 12px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1em;
  font-weight: bold;
  transition: all 0.3s;
}

.btn-primary {
  background: linear-gradient(135deg, #64c8ff, #4169e1);
  color: #fff;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(100, 200, 255, 0.4);
}

.btn-secondary {
  background: rgba(255, 255, 255, 0.2);
  color: #fff;
}

.btn-secondary:hover {
  background: rgba(255, 255, 255, 0.3);
}

.induction-info {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 15px;
  margin-top: 10px;
}

.induction-info h4 {
  margin-bottom: 10px;
  color: #64c8ff;
  font-size: 1.1em;
}

.emf-value {
  font-size: 1.5em;
  font-weight: bold;
  color: #ff6b6b;
  text-align: center;
  margin-bottom: 10px;
}

.induction-info p {
  font-size: 0.9em;
  color: #ccc;
  text-align: center;
}

@media (max-width: 768px) {
  .electromagnetic-induction-container {
    flex-direction: column;
    gap: 20px;
  }
  
  .scene {
    width: 350px;
    height: 250px;
  }
  
  .controls {
    width: 100%;
    max-width: 350px;
  }
  
  .magnet {
    left: 50px;
  }
  
  .coil {
    right: 50px;
  }
}
</style>