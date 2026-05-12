<template>
  <div class="middle-experiment">
    <div class="reflection-refraction-container">
      <div class="scene">
        <div class="interface" :style="{ transform: `rotate(${angle}deg)` }"></div>
        
        <div class="light-source">
          <div class="source-dot"></div>
        </div>
        
        <div class="light-ray incident" :style="incidentRayStyle"></div>
        <div class="light-ray reflected" :style="reflectedRayStyle"></div>
        <div class="light-ray refracted" :style="refractedRayStyle" v-if="showRefraction"></div>
        
        <div class="angle-labels">
          <div class="angle-label incident-angle" :style="incidentAngleLabelStyle">
            {{ incidentAngle }}°
          </div>
          <div class="angle-label reflected-angle" :style="reflectedAngleLabelStyle">
            {{ reflectedAngle }}°
          </div>
          <div class="angle-label refracted-angle" :style="refractedAngleLabelStyle" v-if="showRefraction">
            {{ refractedAngle }}°
          </div>
        </div>
        
        <div class="normal" :style="normalStyle"></div>
      </div>
      
      <div class="controls">
        <div class="control-group">
          <label>入射角 (°)</label>
          <input type="range" min="0" max="90" v-model.number="incidentAngle" @input="updateRays">
          <div class="value-display">{{ incidentAngle }}°</div>
        </div>
        
        <div class="control-group">
          <label>界面角度 (°)</label>
          <input type="range" min="0" max="90" v-model.number="angle" @input="updateRays">
          <div class="value-display">{{ angle }}°</div>
        </div>
        
        <div class="control-group">
          <label>介质类型</label>
          <select v-model="medium" @change="updateRays">
            <option value="air">空气 → 空气</option>
            <option value="glass">空气 → 玻璃</option>
            <option value="water">空气 → 水</option>
          </select>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'MiddleSchoolExperiment',
  data() {
    return {
      incidentAngle: 30,
      angle: 0,
      medium: 'glass',
      showRefraction: true
    }
  },
  computed: {
    reflectedAngle() {
      return this.incidentAngle
    },
    refractedAngle() {
      const n1 = 1.0 // 空气折射率
      let n2 = 1.0 // 默认折射率
      
      if (this.medium === 'glass') {
        n2 = 1.5
      } else if (this.medium === 'water') {
        n2 = 1.33
      }
      
      // 使用折射定律计算折射角
      const sinTheta2 = (n1 / n2) * Math.sin(this.incidentAngle * Math.PI / 180)
      if (sinTheta2 > 1) {
        // 全反射
        this.showRefraction = false
        return 0
      } else {
        this.showRefraction = true
        return Math.round(Math.asin(sinTheta2) * 180 / Math.PI)
      }
    },
    incidentRayStyle() {
      const angleRad = (this.angle + this.incidentAngle) * Math.PI / 180
      const length = 200
      const x = Math.cos(angleRad) * length
      const y = Math.sin(angleRad) * length
      return {
        transform: `rotate(${this.angle + this.incidentAngle}deg)`,
        width: `${length}px`
      }
    },
    reflectedRayStyle() {
      const angleRad = (this.angle - this.reflectedAngle) * Math.PI / 180
      const length = 200
      return {
        transform: `rotate(${this.angle - this.reflectedAngle}deg)`,
        width: `${length}px`
      }
    },
    refractedRayStyle() {
      if (!this.showRefraction) return { display: 'none' }
      
      const angleRad = (this.angle - this.refractedAngle) * Math.PI / 180
      const length = 200
      return {
        transform: `rotate(${this.angle - this.refractedAngle}deg)`,
        width: `${length}px`
      }
    },
    normalStyle() {
      return {
        transform: `rotate(${this.angle}deg)`
      }
    },
    incidentAngleLabelStyle() {
      const x = 50 + Math.cos((this.angle + this.incidentAngle / 2) * Math.PI / 180) * 60
      const y = 50 + Math.sin((this.angle + this.incidentAngle / 2) * Math.PI / 180) * 60
      return {
        left: `${x}%`,
        top: `${y}%`
      }
    },
    reflectedAngleLabelStyle() {
      const x = 50 + Math.cos((this.angle - this.reflectedAngle / 2) * Math.PI / 180) * 60
      const y = 50 + Math.sin((this.angle - this.reflectedAngle / 2) * Math.PI / 180) * 60
      return {
        left: `${x}%`,
        top: `${y}%`
      }
    },
    refractedAngleLabelStyle() {
      if (!this.showRefraction) return { display: 'none' }
      
      const x = 50 - Math.cos((this.angle - this.refractedAngle / 2) * Math.PI / 180) * 60
      const y = 50 - Math.sin((this.angle - this.refractedAngle / 2) * Math.PI / 180) * 60
      return {
        left: `${x}%`,
        top: `${y}%`
      }
    }
  },
  methods: {
    updateRays() {
      // 触发计算属性更新
    }
  }
}
</script>

<style scoped>
.middle-experiment {
  width: 100%;
  min-height: 400px;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 20px 0;
}

.reflection-refraction-container {
  display: flex;
  gap: 40px;
  align-items: center;
  width: 100%;
  max-width: 800px;
}

.scene {
  position: relative;
  width: 400px;
  height: 400px;
  border: 2px solid rgba(100, 200, 255, 0.3);
  border-radius: 10px;
  background: rgba(0, 0, 0, 0.3);
  overflow: hidden;
}

.interface {
  position: absolute;
  top: 50%;
  left: 0;
  width: 100%;
  height: 2px;
  background: linear-gradient(90deg, #64c8ff, #4169e1);
  box-shadow: 0 0 10px rgba(100, 200, 255, 0.5);
  transform-origin: center;
}

.light-source {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: rgba(255, 255, 0, 0.8);
  box-shadow: 0 0 20px rgba(255, 255, 0, 0.8);
  display: flex;
  justify-content: center;
  align-items: center;
  animation: pulse 1s infinite alternate;
}

.source-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 0 10px #fff;
}

.light-ray {
  position: absolute;
  top: 50%;
  left: 50%;
  height: 2px;
  background: linear-gradient(90deg, rgba(255, 255, 0, 0.8), transparent);
  transform-origin: left center;
  transform: translateY(-50%);
  box-shadow: 0 0 10px rgba(255, 255, 0, 0.5);
}

.light-ray.reflected {
  background: linear-gradient(90deg, rgba(255, 165, 0, 0.8), transparent);
  box-shadow: 0 0 10px rgba(255, 165, 0, 0.5);
}

.light-ray.refracted {
  background: linear-gradient(90deg, rgba(0, 255, 255, 0.8), transparent);
  box-shadow: 0 0 10px rgba(0, 255, 255, 0.5);
}

.normal {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 200px;
  height: 1px;
  background: rgba(255, 255, 255, 0.3);
  transform-origin: left center;
  transform: translateY(-50%) rotate(0deg);
  z-index: 1;
}

.angle-labels {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.angle-label {
  position: absolute;
  background: rgba(0, 0, 0, 0.7);
  color: #fff;
  padding: 5px 10px;
  border-radius: 15px;
  font-size: 0.9em;
  font-weight: bold;
  transform: translate(-50%, -50%);
  z-index: 2;
}

.angle-label.incident-angle {
  color: #ffff00;
}

.angle-label.reflected-angle {
  color: #ffa500;
}

.angle-label.refracted-angle {
  color: #00ffff;
}

.controls {
  display: flex;
  flex-direction: column;
  gap: 20px;
  width: 250px;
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

.control-group select {
  width: 100%;
  padding: 10px;
  border: none;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.1);
  color: #fff;
  font-size: 0.9em;
  cursor: pointer;
}

.control-group select option {
  background: #1a1a2e;
  color: #fff;
}

.value-display {
  text-align: right;
  font-size: 1.1em;
  color: #64c8ff;
  font-weight: bold;
}

@keyframes pulse {
  from {
    opacity: 0.7;
    transform: translate(-50%, -50%) scale(1);
  }
  to {
    opacity: 1;
    transform: translate(-50%, -50%) scale(1.1);
  }
}

@media (max-width: 768px) {
  .reflection-refraction-container {
    flex-direction: column;
    gap: 20px;
  }
  
  .scene {
    width: 300px;
    height: 300px;
  }
  
  .controls {
    width: 100%;
    max-width: 300px;
  }
}
</style>