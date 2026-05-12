<template>
  <div class="primary-experiment">
    <div class="circuit-container">
      <div class="circuit">
        <div class="battery">
          <div class="battery-positive">+</div>
          <div class="battery-negative">-</div>
        </div>
        <div class="wire" :class="{ active: isCircuitClosed }"></div>
        <div class="bulb" :class="{ on: isCircuitClosed }">
          <div class="bulb-light" v-if="isCircuitClosed"></div>
        </div>
        <div class="wire" :class="{ active: isCircuitClosed }"></div>
        <div class="switch" :class="{ closed: isCircuitClosed }" @click="toggleSwitch">
          <div class="switch-handle"></div>
        </div>
        <div class="wire" :class="{ active: isCircuitClosed }"></div>
      </div>
      
      <div class="controls">
        <button class="btn" @click="toggleSwitch">
          {{ isCircuitClosed ? '断开电路' : '闭合电路' }}
        </button>
        <div class="current-indicator" v-if="isCircuitClosed">
          <div class="current-arrow"></div>
          <span>电流流动方向</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'PrimarySchoolExperiment',
  data() {
    return {
      isCircuitClosed: false
    }
  },
  methods: {
    toggleSwitch() {
      this.isCircuitClosed = !this.isCircuitClosed
    }
  }
}
</script>

<style scoped>
.primary-experiment {
  width: 100%;
  min-height: 400px;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 20px 0;
}

.circuit-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 30px;
}

.circuit {
  position: relative;
  width: 600px;
  height: 200px;
  border: 2px solid rgba(100, 200, 255, 0.3);
  border-radius: 10px;
  padding: 30px;
  background: rgba(0, 0, 0, 0.3);
}

.battery {
  position: absolute;
  top: 50%;
  left: 30px;
  transform: translateY(-50%);
  width: 80px;
  height: 40px;
  background: #333;
  border-radius: 5px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 10px;
  border: 2px solid #64c8ff;
}

.battery-positive {
  font-size: 1.5em;
  font-weight: bold;
  color: #64c8ff;
}

.battery-negative {
  font-size: 1.5em;
  font-weight: bold;
  color: #ff6b6b;
}

.wire {
  position: absolute;
  height: 4px;
  background: #666;
  transition: all 0.3s ease;
}

.wire.active {
  background: linear-gradient(90deg, #64c8ff, #4169e1);
  box-shadow: 0 0 10px rgba(100, 200, 255, 0.8);
}

.wire:nth-child(2) {
  top: 50%;
  left: 120px;
  width: 150px;
  transform: translateY(-50%);
}

.wire:nth-child(4) {
  top: 50%;
  left: 350px;
  width: 100px;
  transform: translateY(-50%);
}

.wire:nth-child(6) {
  top: 50%;
  right: 30px;
  width: 100px;
  transform: translateY(-50%);
}

.bulb {
  position: absolute;
  top: 50%;
  left: 280px;
  transform: translateY(-50%);
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: #333;
  border: 3px solid #64c8ff;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: all 0.3s ease;
}

.bulb.on {
  background: #444;
  box-shadow: 0 0 20px rgba(255, 255, 0, 0.5);
}

.bulb-light {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: rgba(255, 255, 0, 0.8);
  box-shadow: 0 0 15px rgba(255, 255, 0, 0.8);
  animation: pulse 1s infinite alternate;
}

@keyframes pulse {
  from {
    opacity: 0.7;
  }
  to {
    opacity: 1;
  }
}

.switch {
  position: absolute;
  top: 50%;
  right: 140px;
  transform: translateY(-50%);
  width: 60px;
  height: 30px;
  background: #333;
  border-radius: 15px;
  border: 2px solid #64c8ff;
  display: flex;
  align-items: center;
  padding: 0 5px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.switch.closed {
  background: rgba(100, 200, 255, 0.2);
}

.switch-handle {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #64c8ff;
  transition: all 0.3s ease;
  box-shadow: 0 0 10px rgba(100, 200, 255, 0.5);
}

.switch.closed .switch-handle {
  transform: translateX(30px);
}

.controls {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.btn {
  padding: 12px 30px;
  border: none;
  border-radius: 25px;
  background: linear-gradient(135deg, #64c8ff, #4169e1);
  color: #fff;
  font-size: 1em;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(100, 200, 255, 0.4);
}

.current-indicator {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #64c8ff;
  font-weight: bold;
}

.current-arrow {
  width: 0;
  height: 0;
  border-left: 10px solid transparent;
  border-right: 10px solid transparent;
  border-bottom: 20px solid #64c8ff;
  animation: arrow-pulse 1s infinite alternate;
}

@keyframes arrow-pulse {
  from {
    opacity: 0.7;
    transform: translateY(0);
  }
  to {
    opacity: 1;
    transform: translateY(-5px);
  }
}

@media (max-width: 768px) {
  .circuit {
    width: 400px;
  }
  
  .wire:nth-child(2) {
    width: 80px;
  }
  
  .wire:nth-child(4) {
    width: 60px;
  }
  
  .wire:nth-child(6) {
    width: 60px;
  }
  
  .bulb {
    left: 180px;
  }
  
  .switch {
    right: 100px;
  }
}
</style>