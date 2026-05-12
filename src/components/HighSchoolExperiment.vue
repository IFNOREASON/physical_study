<template>
  <div class="high-experiment">
    <div class="double-slit-container">
      <div class="canvas-container">
        <canvas ref="canvas" width="800" height="500"></canvas>
      </div>
      
      <div class="controls">
        <h3>⚙️ 参数控制</h3>
        
        <div class="control-group">
          <label>波长 (nm)</label>
          <input type="range" id="wavelength" min="380" max="750" v-model.number="params.wavelength" @input="updateParams">
          <div class="value-display">{{ params.wavelength }} nm</div>
        </div>
        
        <div class="control-group">
          <label>缝间距 (μm)</label>
          <input type="range" id="slitDistance" min="10" max="200" v-model.number="params.slitDistance" @input="updateParams">
          <div class="value-display">{{ params.slitDistance }} μm</div>
        </div>
        
        <div class="control-group">
          <label>缝宽 (μm)</label>
          <input type="range" id="slitWidth" min="1" max="50" v-model.number="params.slitWidth" @input="updateParams">
          <div class="value-display">{{ params.slitWidth }} μm</div>
        </div>
        
        <div class="control-group">
          <label>屏幕距离 (m)</label>
          <input type="range" id="screenDistance" min="0.5" max="5" v-model.number="params.screenDistance" step="0.1" @input="updateParams">
          <div class="value-display">{{ params.screenDistance.toFixed(1) }} m</div>
        </div>
        
        <div class="control-group">
          <label>光强</label>
          <input type="range" id="intensity" min="0.1" max="2" v-model.number="params.intensity" step="0.1" @input="updateParams">
          <div class="value-display">{{ params.intensity.toFixed(1) }}</div>
        </div>
        
        <div class="control-group">
          <label>选择颜色</label>
          <div class="color-picker">
            <div class="color-btn" 
                 v-for="color in colors" 
                 :key="color.wavelength"
                 :style="{ background: color.color }"
                 :class="{ active: params.wavelength == color.wavelength }"
                 @click="selectColor(color.wavelength)">
            </div>
          </div>
        </div>
        
        <div class="animation-controls">
          <button class="btn btn-primary" @click="toggleAnimation">
            {{ params.animating ? '⏸️ 暂停动画' : '▶️ 播放动画' }}
          </button>
          <button class="btn btn-secondary" @click="reset">
            🔄 重置
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HighSchoolExperiment',
  data() {
    return {
      params: {
        wavelength: 550,
        slitDistance: 50,
        slitWidth: 10,
        screenDistance: 2,
        intensity: 1,
        animating: false,
        time: 0,
        showPhotons: true,
        photonRate: 5
      },
      photons: [],
      screenHits: [],
      colors: [
        { color: '#ff0000', wavelength: 650 },
        { color: '#ff8800', wavelength: 600 },
        { color: '#ffff00', wavelength: 570 },
        { color: '#00ff00', wavelength: 510 },
        { color: '#00ffff', wavelength: 490 },
        { color: '#0088ff', wavelength: 470 },
        { color: '#8800ff', wavelength: 420 }
      ],
      animationId: null
    }
  },
  mounted() {
    this.canvas = this.$refs.canvas
    this.ctx = this.canvas.getContext('2d')
    this.draw()
  },
  beforeUnmount() {
    if (this.animationId) {
      cancelAnimationFrame(this.animationId)
    }
  },
  methods: {
    wavelengthToRGB(wavelength) {
      let r, g, b
      
      if (wavelength >= 380 && wavelength < 440) {
        r = -(wavelength - 440) / (440 - 380)
        g = 0
        b = 1
      } else if (wavelength >= 440 && wavelength < 490) {
        r = 0
        g = (wavelength - 440) / (490 - 440)
        b = 1
      } else if (wavelength >= 490 && wavelength < 510) {
        r = 0
        g = 1
        b = -(wavelength - 510) / (510 - 490)
      } else if (wavelength >= 510 && wavelength < 580) {
        r = (wavelength - 510) / (580 - 510)
        g = 1
        b = 0
      } else if (wavelength >= 580 && wavelength < 645) {
        r = 1
        g = -(wavelength - 645) / (645 - 580)
        b = 0
      } else if (wavelength >= 645 && wavelength <= 750) {
        r = 1
        g = 0
        b = 0
      } else {
        r = 0
        g = 0
        b = 0
      }

      let factor
      if (wavelength >= 380 && wavelength < 420) {
        factor = 0.3 + 0.7 * (wavelength - 380) / (420 - 380)
      } else if (wavelength >= 420 && wavelength < 700) {
        factor = 1
      } else if (wavelength >= 700 && wavelength <= 750) {
        factor = 0.3 + 0.7 * (750 - wavelength) / (750 - 700)
      } else {
        factor = 0
      }

      r = Math.round(255 * r * factor)
      g = Math.round(255 * g * factor)
      b = Math.round(255 * b * factor)

      return { r, g, b }
    },
    calculateIntensity(x, y) {
      const lambda = this.params.wavelength * 1e-9
      const d = this.params.slitDistance * 1e-6
      const a = this.params.slitWidth * 1e-6
      const L = this.params.screenDistance
      
      const centerX = this.canvas.width / 2
      const screenX = (x - centerX) * 1e-3
      
      const delta = d * screenX / L
      const phase = 2 * Math.PI * delta / lambda
      
      const beta = Math.PI * a * screenX / (lambda * L)
      const singleSlitFactor = beta === 0 ? 1 : Math.pow(Math.sin(beta) / beta, 2)
      
      const interferenceIntensity = Math.pow(Math.cos(phase / 2), 2)
      
      return this.params.intensity * singleSlitFactor * interferenceIntensity
    },
    createPhoton() {
      const slitY = 100
      const slitCenter = this.canvas.width / 2
      const slitSeparation = (this.params.slitDistance / 200) * 100
      
      const slitChoice = Math.random() < 0.5 ? -1 : 1
      const slitX = slitCenter + slitChoice * slitSeparation
      
      return {
        x: this.canvas.width / 2,
        y: 20,
        targetSlitX: slitX,
        targetSlitY: slitY,
        phase: Math.random() * Math.PI * 2,
        speed: 3,
        stage: 0,
        trail: []
      }
    },
    updatePhotons() {
      const slitY = 100
      const screenY = this.canvas.height - 80
      const slitCenter = this.canvas.width / 2
      const slitSeparation = (this.params.slitDistance / 200) * 100
      
      for (let i = 0; i < this.params.photonRate; i++) {
        if (Math.random() < 0.3) {
          this.photons.push(this.createPhoton())
        }
      }
      
      for (let i = this.photons.length - 1; i >= 0; i--) {
        const p = this.photons[i]
        
        p.trail.push({ x: p.x, y: p.y })
        if (p.trail.length > 20) {
          p.trail.shift()
        }
        
        if (p.stage === 0) {
          const dx = p.targetSlitX - p.x
          const dy = p.targetSlitY - p.y
          const dist = Math.sqrt(dx * dx + dy * dy)
          
          if (dist < p.speed) {
            p.stage = 1
            const lambda = this.params.wavelength * 1e-9
            const d = this.params.slitDistance * 1e-6
            const L = this.params.screenDistance
            
            let hitX
            let attempts = 0
            do {
              hitX = slitCenter + (Math.random() - 0.5) * this.canvas.width * 0.8
              const screenX = (hitX - slitCenter) * 1e-3
              const delta = d * screenX / L
              const prob = Math.pow(Math.cos(Math.PI * delta / lambda), 2)
              attempts++
              if (Math.random() < prob || attempts > 100) {
                break
              }
            } while (true)
            
            p.targetScreenX = hitX
            p.targetScreenY = screenY
          } else {
            p.x += (dx / dist) * p.speed
            p.y += (dy / dist) * p.speed
          }
        } else if (p.stage === 1) {
          const dx = p.targetScreenX - p.x
          const dy = p.targetScreenY - p.y
          const dist = Math.sqrt(dx * dx + dy * dy)
          
          if (dist < p.speed) {
            this.screenHits.push({
              x: p.targetScreenX,
              y: screenY,
              intensity: 1,
              age: 0
            })
            this.photons.splice(i, 1)
          } else {
            p.x += (dx / dist) * p.speed
            p.y += (dy / dist) * p.speed
          }
        }
      }
      
      for (let i = this.screenHits.length - 1; i >= 0; i--) {
        this.screenHits[i].age++
        if (this.screenHits[i].age > 500) {
          this.screenHits.splice(i, 1)
        }
      }
    },
    drawPhotons(color) {
      for (const p of this.photons) {
        if (p.trail.length > 1) {
          this.ctx.beginPath()
          this.ctx.moveTo(p.trail[0].x, p.trail[0].y)
          for (let i = 1; i < p.trail.length; i++) {
            const alpha = i / p.trail.length * 0.5
            this.ctx.strokeStyle = `rgba(${color.r}, ${color.g}, ${color.b}, ${alpha})`
            this.ctx.lineWidth = 2
            this.ctx.lineTo(p.trail[i].x, p.trail[i].y)
          }
          this.ctx.stroke()
        }
        
        this.ctx.fillStyle = `rgba(${color.r}, ${color.g}, ${color.b}, 1)`
        this.ctx.beginPath()
        this.ctx.arc(p.x, p.y, 4, 0, Math.PI * 2)
        this.ctx.fill()
        
        this.ctx.fillStyle = `rgba(255, 255, 255, 0.8)`
        this.ctx.beginPath()
        this.ctx.arc(p.x, p.y, 2, 0, Math.PI * 2)
        this.ctx.fill()
      }
      
      for (const hit of this.screenHits) {
        const alpha = Math.max(0, 1 - hit.age / 500)
        this.ctx.fillStyle = `rgba(${color.r}, ${color.g}, ${color.b}, ${alpha})`
        this.ctx.beginPath()
        this.ctx.arc(hit.x, hit.y - 100 + (Math.random() - 0.5) * 100, 3, 0, Math.PI * 2)
        this.ctx.fill()
      }
    },
    drawLightSource(color) {
      const sourceX = this.canvas.width / 2
      const sourceY = 20
      
      const gradient = this.ctx.createRadialGradient(sourceX, sourceY, 0, sourceX, sourceY, 50)
      gradient.addColorStop(0, `rgba(${color.r}, ${color.g}, ${color.b}, 0.8)`)
      gradient.addColorStop(0.5, `rgba(${color.r}, ${color.g}, ${color.b}, 0.3)`)
      gradient.addColorStop(1, 'rgba(0, 0, 0, 0)')
      
      this.ctx.fillStyle = gradient
      this.ctx.beginPath()
      this.ctx.arc(sourceX, sourceY, 50, 0, Math.PI * 2)
      this.ctx.fill()
      
      this.ctx.fillStyle = `rgba(${color.r}, ${color.g}, ${color.b}, 1)`
      this.ctx.beginPath()
      this.ctx.arc(sourceX, sourceY, 10, 0, Math.PI * 2)
      this.ctx.fill()
      
      this.ctx.fillStyle = '#fff'
      this.ctx.beginPath()
      this.ctx.arc(sourceX, sourceY, 5, 0, Math.PI * 2)
      this.ctx.fill()
    },
    drawLabels(color) {
      this.ctx.fillStyle = '#fff'
      this.ctx.font = '14px Microsoft YaHei'
      this.ctx.textAlign = 'center'
      
      this.ctx.fillText('光源', this.canvas.width / 2, 50)
      this.ctx.fillText('双缝', this.canvas.width / 2, 130)
      this.ctx.fillText('干涉屏幕', this.canvas.width / 2, this.canvas.height - 40)
      
      this.ctx.strokeStyle = `rgba(${color.r}, ${color.g}, ${color.b}, 0.3)`
      this.ctx.lineWidth = 1
      this.ctx.setLineDash([5, 5])
      
      const slitY = 100
      const screenY = this.canvas.height - 80
      const slitCenter = this.canvas.width / 2
      const slitSeparation = (this.params.slitDistance / 200) * 100
      
      for (let i = -2; i <= 2; i++) {
        if (i === 0) continue
        const x = slitCenter + i * 80
        this.ctx.beginPath()
        this.ctx.moveTo(slitCenter - slitSeparation, slitY)
        this.ctx.lineTo(x, screenY)
        this.ctx.stroke()
        
        this.ctx.beginPath()
        this.ctx.moveTo(slitCenter + slitSeparation, slitY)
        this.ctx.lineTo(x, screenY)
        this.ctx.stroke()
      }
      
      this.ctx.setLineDash([])
    },
    draw() {
      this.ctx.fillStyle = '#000'
      this.ctx.fillRect(0, 0, this.canvas.width, this.canvas.height)

      const color = this.wavelengthToRGB(this.params.wavelength)

      const slitY = 100
      const slitCenter = this.canvas.width / 2
      const slitSeparation = (this.params.slitDistance / 200) * 100
      const slitHeight = 20
      const slitWidthPix = (this.params.slitWidth / 50) * 30

      this.drawLightSource(color)

      this.ctx.fillStyle = '#333'
      this.ctx.fillRect(0, slitY - 5, this.canvas.width, 10)
      
      this.ctx.fillStyle = `rgba(${color.r}, ${color.g}, ${color.b}, 0.8)`
      this.ctx.fillRect(slitCenter - slitSeparation - slitWidthPix / 2, slitY - slitHeight / 2, slitWidthPix, slitHeight)
      this.ctx.fillRect(slitCenter + slitSeparation - slitWidthPix / 2, slitY - slitHeight / 2, slitWidthPix, slitHeight)

      const screenY = this.canvas.height - 80
      
      const imageData = this.ctx.createImageData(this.canvas.width, 200)
      const data = imageData.data
      
      for (let x = 0; x < this.canvas.width; x++) {
        const intensity = this.calculateIntensity(x, screenY)
        const r = Math.min(255, Math.round(color.r * intensity))
        const g = Math.min(255, Math.round(color.g * intensity))
        const b = Math.min(255, Math.round(color.b * intensity))
        
        for (let y = 0; y < 200; y++) {
          const idx = (y * this.canvas.width + x) * 4
          data[idx] = r
          data[idx + 1] = g
          data[idx + 2] = b
          data[idx + 3] = 255
        }
      }
      
      this.ctx.putImageData(imageData, 0, screenY - 100)

      this.ctx.strokeStyle = '#666'
      this.ctx.lineWidth = 2
      this.ctx.beginPath()
      this.ctx.moveTo(0, screenY)
      this.ctx.lineTo(this.canvas.width, screenY)
      this.ctx.stroke()

      if (this.params.animating) {
        this.updatePhotons()
      }
      
      this.drawPhotons(color)

      if (this.params.animating) {
        const waveAmplitude = 15
        const waveLength = 30
        
        for (let x = 0; x < this.canvas.width; x += 2) {
          const dist1 = Math.sqrt(Math.pow(x - (slitCenter - slitSeparation), 2) + Math.pow(screenY - slitY, 2))
          const dist2 = Math.sqrt(Math.pow(x - (slitCenter + slitSeparation), 2) + Math.pow(screenY - slitY, 2))
          
          const wave1 = Math.sin(dist1 / waveLength + this.params.time * 3) * waveAmplitude
          const wave2 = Math.sin(dist2 / waveLength + this.params.time * 3) * waveAmplitude
          const combined = wave1 + wave2
          
          const intensity = this.calculateIntensity(x, screenY)
          this.ctx.fillStyle = `rgba(${color.r}, ${color.g}, ${color.b}, ${intensity * 0.4})`
          this.ctx.beginPath()
          this.ctx.arc(x, screenY - 120 + combined, 1.5, 0, Math.PI * 2)
          this.ctx.fill()
        }
      }

      this.drawLabels(color)
    },
    updateParams() {
      this.draw()
    },
    animate() {
      if (this.params.animating) {
        this.params.time += 0.1
        this.draw()
        this.animationId = requestAnimationFrame(this.animate)
      }
    },
    toggleAnimation() {
      this.params.animating = !this.params.animating
      if (this.params.animating) {
        this.animate()
      } else if (this.animationId) {
        cancelAnimationFrame(this.animationId)
      }
    },
    reset() {
      this.params.animating = false
      this.params.time = 0
      this.photons = []
      this.screenHits = []
      this.params.wavelength = 550
      this.params.slitDistance = 50
      this.params.slitWidth = 10
      this.params.screenDistance = 2
      this.params.intensity = 1
      if (this.animationId) {
        cancelAnimationFrame(this.animationId)
      }
      this.draw()
    },
    selectColor(wavelength) {
      this.params.wavelength = wavelength
      this.draw()
    }
  }
}
</script>

<style scoped>
.high-experiment {
  width: 100%;
  min-height: 400px;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 20px 0;
}

.double-slit-container {
  display: flex;
  gap: 30px;
  align-items: flex-start;
  width: 100%;
  max-width: 1100px;
}

.canvas-container {
  flex: 1;
  min-width: 600px;
  background: rgba(0, 0, 0, 0.3);
  border-radius: 15px;
  padding: 20px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
}

canvas {
  display: block;
  width: 100%;
  border-radius: 10px;
  background: #000;
}

.controls {
  width: 300px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 15px;
  padding: 25px;
  backdrop-filter: blur(10px);
}

.controls h3 {
  margin-bottom: 20px;
  font-size: 1.2em;
  border-bottom: 2px solid rgba(100, 200, 255, 0.3);
  padding-bottom: 10px;
  color: #64c8ff;
}

.control-group {
  margin-bottom: 20px;
}

.control-group label {
  display: block;
  margin-bottom: 8px;
  font-size: 0.95em;
  color: #aaa;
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
  margin-top: 5px;
}

.color-picker {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.color-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 3px solid transparent;
  cursor: pointer;
  transition: all 0.3s;
}

.color-btn:hover {
  transform: scale(1.1);
}

.color-btn.active {
  border-color: #fff;
  box-shadow: 0 0 15px currentColor;
}

.animation-controls {
  display: flex;
  gap: 10px;
  margin-top: 20px;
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

@media (max-width: 768px) {
  .double-slit-container {
    flex-direction: column;
    align-items: center;
  }
  
  .canvas-container {
    min-width: 300px;
    width: 100%;
  }
  
  .controls {
    width: 100%;
    max-width: 300px;
  }
}
</style>