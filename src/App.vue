<template>
  <div class="app">
    <header class="header">
      <h1>物理实验可视化学习平台</h1>
      <nav class="nav">
        <div class="nav-item" v-for="stage in stages" :key="stage.id" 
             @click="selectStage(stage.id)" 
             :class="{ active: currentStage === stage.id }">
          {{ stage.name }}
        </div>
      </nav>
    </header>
    
    <main class="main-content">
      <div v-if="currentStageData" class="experiment-container">
        <h2>{{ currentStageData.experiment.name }}</h2>
        
        <div class="experiment-content">
          <div class="experiment-section">
            <h3>📚 原理说明</h3>
            <div class="principle-content">
              {{ currentStageData.experiment.principle }}
            </div>
            <div v-if="currentStageData.experiment.formula" class="formula">
              {{ currentStageData.experiment.formula }}
            </div>
          </div>
          
          <div class="experiment-section">
            <h3>🔬 可视化演示</h3>
            <div class="visualization-container">
              <component :is="currentStageData.experiment.component" />
            </div>
          </div>
          
          <div class="experiment-section">
            <h3>📝 例题与解题步骤</h3>
            <div class="example-content">
              <div class="example-question">
                {{ currentStageData.experiment.example.question }}
              </div>
              <div class="example-steps">
                <div v-for="(step, index) in currentStageData.experiment.example.steps" :key="index" class="step">
                  <div class="step-number">{{ index + 1 }}</div>
                  <div class="step-content">{{ step }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div v-else class="empty-state">
        <p>请选择一个学习阶段</p>
      </div>
    </main>
  </div>
</template>

<script>
import PrimarySchoolExperiment from './components/PrimarySchoolExperiment.vue'
import MiddleSchoolExperiment from './components/MiddleSchoolExperiment.vue'
import HighSchoolExperiment from './components/HighSchoolExperiment.vue'
import UniversityExperiment from './components/UniversityExperiment.vue'

export default {
  name: 'App',
  components: {
    PrimarySchoolExperiment,
    MiddleSchoolExperiment,
    HighSchoolExperiment,
    UniversityExperiment
  },
  data() {
    return {
      currentStage: 'primary',
      stages: [
        { id: 'primary', name: '小学' },
        { id: 'middle', name: '初中' },
        { id: 'high', name: '高中' },
        { id: 'university', name: '大学' }
      ],
      stageData: {
        primary: {
          experiment: {
            name: '简单电路实验',
            principle: '电路是由电源、导线、用电器等组成的闭合回路。当电路闭合时，电流可以流通，用电器就能工作。电流从电源的正极出发，经过用电器，回到电源的负极。',
            formula: '电流 = 电压 / 电阻 (I = U / R)',
            component: 'PrimarySchoolExperiment',
            example: {
              question: '一个电路中，电源电压为3V，电阻为6Ω，求电路中的电流。',
              steps: [
                '已知：U = 3V，R = 6Ω',
                '根据公式 I = U / R',
                '代入数值：I = 3V / 6Ω = 0.5A',
                '答案：电路中的电流为0.5安培。'
              ]
            }
          }
        },
        middle: {
          experiment: {
            name: '光的反射与折射',
            principle: '光在传播过程中遇到不同介质的界面时，会发生反射和折射现象。反射角等于入射角，折射角遵循折射定律。',
            formula: '折射定律：n₁sinθ₁ = n₂sinθ₂',
            component: 'MiddleSchoolExperiment',
            example: {
              question: '光从空气（n=1）射入玻璃（n=1.5），入射角为30°，求折射角。',
              steps: [
                '已知：n₁=1，n₂=1.5，θ₁=30°',
                '根据折射定律：n₁sinθ₁ = n₂sinθ₂',
                '代入数值：1×sin30° = 1.5×sinθ₂',
                '计算：sinθ₂ = (1×0.5) / 1.5 ≈ 0.3333',
                'θ₂ ≈ arcsin(0.3333) ≈ 19.5°',
                '答案：折射角约为19.5°。'
              ]
            }
          }
        },
        high: {
          experiment: {
            name: '双缝干涉实验',
            principle: '双缝干涉是托马斯·杨在1801年进行的著名实验，证明了光的波动性。当单色光通过两个狭缝时，从两个狭缝发出的光波会在屏幕上叠加，形成明暗相间的干涉条纹。',
            formula: '相邻明纹间距：Δy = λL / d',
            component: 'HighSchoolExperiment',
            example: {
              question: '波长为550nm的单色光通过间距为0.2mm的双缝，屏幕距离双缝2m，求相邻明纹的间距。',
              steps: [
                '已知：λ=550nm=550×10⁻⁹m，d=0.2mm=0.2×10⁻³m，L=2m',
                '根据公式：Δy = λL / d',
                '代入数值：Δy = (550×10⁻⁹m × 2m) / (0.2×10⁻³m)',
                '计算：Δy = 1100×10⁻⁹ / 0.2×10⁻³ = 5.5×10⁻³m = 5.5mm',
                '答案：相邻明纹的间距为5.5毫米。'
              ]
            }
          }
        },
        university: {
          experiment: {
            name: '电磁感应实验',
            principle: '当导体周围的磁场发生变化时，导体中会产生感应电流。感应电动势的大小与磁通量变化率成正比。',
            formula: '法拉第电磁感应定律：ε = -dΦ/dt',
            component: 'UniversityExperiment',
            example: {
              question: '一个线圈有100匝，磁通量在0.1秒内从0.01Wb增加到0.05Wb，求感应电动势的大小。',
              steps: [
                '已知：N=100，ΔΦ=0.05Wb-0.01Wb=0.04Wb，Δt=0.1s',
                '根据法拉第电磁感应定律：ε = -N×dΦ/dt',
                '代入数值：ε = -100×(0.04Wb/0.1s) = -40V',
                '感应电动势的大小为40V（负号表示方向）',
                '答案：感应电动势的大小为40伏特。'
              ]
            }
          }
        }
      }
    }
  },
  computed: {
    currentStageData() {
      return this.stageData[this.currentStage]
    }
  },
  methods: {
    selectStage(stageId) {
      this.currentStage = stageId
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Microsoft YaHei', Arial, sans-serif;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
  min-height: 100vh;
  color: #fff;
}

.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  background: rgba(0, 0, 0, 0.5);
  padding: 20px;
  backdrop-filter: blur(10px);
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.3);
}

.header h1 {
  text-align: center;
  font-size: 2em;
  margin-bottom: 20px;
  text-shadow: 0 0 20px rgba(100, 200, 255, 0.5);
}

.nav {
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
}

.nav-item {
  padding: 10px 20px;
  border-radius: 25px;
  background: rgba(255, 255, 255, 0.1);
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: bold;
}

.nav-item:hover {
  background: rgba(100, 200, 255, 0.2);
  transform: translateY(-2px);
}

.nav-item.active {
  background: linear-gradient(135deg, #64c8ff, #4169e1);
  color: #fff;
  box-shadow: 0 5px 20px rgba(100, 200, 255, 0.4);
}

.main-content {
  flex: 1;
  padding: 30px;
  display: flex;
  justify-content: center;
  align-items: flex-start;
}

.experiment-container {
  max-width: 1200px;
  width: 100%;
  background: rgba(0, 0, 0, 0.3);
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
}

.experiment-container h2 {
  text-align: center;
  margin-bottom: 30px;
  font-size: 1.8em;
  color: #64c8ff;
  text-shadow: 0 0 10px rgba(100, 200, 255, 0.3);
}

.experiment-content {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.experiment-section {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 25px;
  backdrop-filter: blur(5px);
}

.experiment-section h3 {
  margin-bottom: 15px;
  color: #64c8ff;
  font-size: 1.3em;
  border-bottom: 2px solid rgba(100, 200, 255, 0.2);
  padding-bottom: 10px;
}

.principle-content {
  line-height: 1.8;
  color: #ccc;
  font-size: 1em;
}

.formula {
  background: rgba(100, 200, 255, 0.1);
  padding: 15px;
  border-radius: 8px;
  margin: 15px 0;
  text-align: center;
  font-family: 'Times New Roman', serif;
  font-size: 1.2em;
  color: #64c8ff;
  font-weight: bold;
}

.visualization-container {
  background: rgba(0, 0, 0, 0.5);
  border-radius: 10px;
  padding: 20px;
  min-height: 400px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.example-question {
  background: rgba(255, 255, 255, 0.05);
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 20px;
  font-weight: bold;
  color: #fff;
}

.example-steps {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.step {
  display: flex;
  gap: 15px;
  align-items: flex-start;
}

.step-number {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background: linear-gradient(135deg, #64c8ff, #4169e1);
  display: flex;
  justify-content: center;
  align-items: center;
  font-weight: bold;
  flex-shrink: 0;
}

.step-content {
  flex: 1;
  line-height: 1.6;
  color: #ccc;
}

.empty-state {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 400px;
  font-size: 1.2em;
  color: #888;
}

@media (max-width: 768px) {
  .header h1 {
    font-size: 1.5em;
  }
  
  .nav {
    gap: 10px;
  }
  
  .nav-item {
    padding: 8px 15px;
    font-size: 0.9em;
  }
  
  .main-content {
    padding: 20px;
  }
  
  .experiment-container {
    padding: 20px;
  }
  
  .experiment-section {
    padding: 20px;
  }
}
</style>