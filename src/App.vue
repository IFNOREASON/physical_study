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
        <h2>{{ currentStageData.name }}</h2>
        
        <div class="level-selector">
          <div class="level-item" v-for="level in currentStageData.levels" :key="level.id" 
               @click="selectLevel(level.id)" 
               :class="{ active: currentLevel === level.id }">
            {{ level.name }}
          </div>
        </div>
        
        <div v-if="currentLevelData" class="experiment-content">
          <div v-if="currentLevelData.subjects" class="subject-selector">
            <div class="subject-item" v-for="subject in currentLevelData.subjects" :key="subject.id" 
                 @click="selectSubject(subject.id)" 
                 :class="{ active: currentSubject === subject.id }">
              {{ subject.name }}
            </div>
          </div>
          
          <!-- 实验列表 -->
          <div v-if="currentLevelExperiments.length > 0" class="experiment-list">
            <h3>实验列表</h3>
            <div class="experiment-list-items">
              <div class="experiment-list-item" 
                   v-for="experiment in currentLevelExperiments" 
                   :key="experiment.id"
                   @click="selectExperiment(experiment.id)"
                   :class="{ active: currentExperimentId === experiment.id }">
                {{ experiment.name }}
              </div>
            </div>
          </div>
          
          <div v-if="currentExperiment" class="experiment-details">
            <div class="experiment-section">
              <h3>📚 原理说明</h3>
              <div class="principle-content">
                {{ currentExperiment.principle }}
              </div>
              <div v-if="currentExperiment.formula" class="formula">
                {{ currentExperiment.formula }}
              </div>
            </div>
            
            <div class="experiment-section">
              <h3>🔬 可视化演示</h3>
              <div class="visualization-container">
                <component :is="currentExperiment.component" />
              </div>
            </div>
            
            <div class="experiment-section">
              <h3>📝 例题与解题步骤</h3>
              <div class="example-content">
                <div class="example-question">
                  {{ currentExperiment.example.question }}
                </div>
                <div class="example-steps">
                  <div v-for="(step, index) in currentExperiment.example.steps" :key="index" class="step">
                    <div class="step-number">{{ index + 1 }}</div>
                    <div class="step-content">{{ step }}</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div v-else-if="currentLevelExperiments.length === 0" class="empty-state">
            <p>该等级暂无实验</p>
          </div>
          <div v-else class="empty-state">
            <p>请选择一个实验</p>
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
import Camera3DModel from './components/Camera3DModel.vue'
import CameraExplodedView from './components/CameraExplodedView.vue'
import CameraImagingPrinciple from './components/CameraImagingPrinciple.vue'

export default {
  name: 'App',
  components: {
    PrimarySchoolExperiment,
    MiddleSchoolExperiment,
    HighSchoolExperiment,
    UniversityExperiment,
    Camera3DModel,
    CameraExplodedView,
    CameraImagingPrinciple
  },
  data() {
    return {
      currentStage: 'primary',
      currentLevel: 'basic',
      currentSubject: null,
      currentExperimentId: null,
      stages: [
        { id: 'primary', name: '小学' },
        { id: 'middle', name: '初中' },
        { id: 'high', name: '高中' },
        { id: 'university', name: '大学' }
      ],
      stageData: {
        primary: {
          name: '小学物理实验',
          levels: [
            {
              id: 'basic',
              name: '基础实验',
              experiments: [
                {
                  id: 'circuit',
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
              ]
            },
            {
              id: 'intermediate',
              name: '中等实验',
              experiments: []
            },
            {
              id: 'advanced',
              name: '高等实验',
              experiments: []
            }
          ]
        },
        middle: {
          name: '初中物理实验',
          levels: [
            {
              id: 'basic',
              name: '基础实验',
              experiments: [
                {
                  id: 'reflection',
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
              ]
            },
            {
              id: 'intermediate',
              name: '中等实验',
              experiments: []
            },
            {
              id: 'advanced',
              name: '高等实验',
              experiments: []
            }
          ]
        },
        high: {
          name: '高中物理实验',
          levels: [
            {
              id: 'basic',
              name: '基础实验',
              experiments: [
                {
                  id: 'interference',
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
              ]
            },
            {
              id: 'intermediate',
              name: '中等实验',
              experiments: []
            },
            {
              id: 'advanced',
              name: '高等实验',
              experiments: []
            }
          ]
        },
        university: {
          name: '大学物理实验',
          levels: [
            {
              id: 'basic',
              name: '基础实验',
              experiments: [
                {
                  id: 'induction',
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
              ]
            },
            {
              id: 'intermediate',
              name: '中等实验',
              experiments: []
            },
            {
              id: 'advanced',
              name: '高等实验',
              subjects: [
                {
                  id: 'camera',
                  name: '相机原理',
                  experiments: [
                    {
                      id: 'camera3d',
                      name: '单相机三维模型展示',
                      principle: '相机是一种利用光学原理捕获图像的设备，由镜头、快门、感光元件等部分组成。通过镜头将光线聚焦到感光元件上，形成倒立的实像。',
                      formula: '成像公式：1/f = 1/u + 1/v',
                      component: 'Camera3DModel',
                      example: {
                        question: '一个相机的焦距为50mm，拍摄距离为2m，求像距。',
                        steps: [
                          '已知：f=50mm=0.05m，u=2m',
                          '根据成像公式：1/f = 1/u + 1/v',
                          '代入数值：1/0.05 = 1/2 + 1/v',
                          '计算：20 = 0.5 + 1/v',
                          '1/v = 19.5',
                          'v ≈ 0.0513m = 51.3mm',
                          '答案：像距约为51.3毫米。'
                        ]
                      }
                    },
                    {
                      id: 'cameraExploded',
                      name: '相机爆炸图效果',
                      principle: '相机爆炸图展示了相机的内部结构和各个组件的相对位置，帮助理解相机的工作原理。',
                      formula: '',
                      component: 'CameraExplodedView',
                      example: {
                        question: '相机主要由哪些组件组成？',
                        steps: [
                          '1. 镜头系统：负责聚焦光线',
                          '2. 快门：控制曝光时间',
                          '3. 感光元件：将光信号转换为电信号',
                          '4. 图像处理芯片：处理图像数据',
                          '5. 存储系统：保存图像',
                          '6. 取景器：用于构图',
                          '7. 控制系统：调节相机参数'
                        ]
                      }
                    },
                    {
                      id: 'cameraImaging',
                      name: '单相机成像原理',
                      principle: '相机成像原理基于几何光学，通过镜头将物体发出的光线聚焦到感光元件上，形成倒立的实像。成像的大小和清晰度与焦距、物距等因素有关。',
                      formula: '放大率：m = v/u = h/h',
                      component: 'CameraImagingPrinciple',
                      example: {
                        question: '一个物体高10cm，距离相机镜头50cm，镜头焦距为5cm，求像的高度。',
                        steps: [
                          '已知：h=10cm，u=50cm，f=5cm',
                          '首先求像距v：1/f = 1/u + 1/v',
                          '1/5 = 1/50 + 1/v',
                          '1/v = 1/5 - 1/50 = 9/50',
                          'v = 50/9 ≈ 5.56cm',
                          '放大率m = v/u = 5.56/50 ≈ 0.111',
                          '像的高度h = m×h = 0.111×10 ≈ 1.11cm',
                          '答案：像的高度约为1.11厘米。'
                        ]
                      }
                    }
                  ]
                }
              ]
            }
          ]
        }
      }
    }
  },
  computed: {
    currentStageData() {
      return this.stageData[this.currentStage]
    },
    currentLevelData() {
      if (!this.currentStageData) return null
      return this.currentStageData.levels.find(level => level.id === this.currentLevel)
    },
    currentLevelExperiments() {
      if (!this.currentLevelData) return []
      
      if (this.currentLevelData.subjects && this.currentSubject) {
        const subject = this.currentLevelData.subjects.find(subj => subj.id === this.currentSubject)
        return subject ? subject.experiments || [] : []
      }
      
      return this.currentLevelData.experiments || []
    },
    currentExperiment() {
      if (!this.currentLevelData || !this.currentExperimentId) return null
      
      const experiments = this.currentLevelExperiments
      return experiments.find(exp => exp.id === this.currentExperimentId)
    }
  },
  methods: {
    selectStage(stageId) {
      this.currentStage = stageId
      this.currentLevel = 'basic'
      this.currentSubject = null
      this.currentExperimentId = null
      
      // 自动选择第一个等级的第一个实验
      setTimeout(() => {
        this.selectLevel('basic')
      }, 0)
    },
    selectLevel(levelId) {
      this.currentLevel = levelId
      this.currentSubject = null
      this.currentExperimentId = null
      
      // 检查是否有子分类，如果有，自动选择第一个子分类
      const levelData = this.currentLevelData
      if (levelData && levelData.subjects && levelData.subjects.length > 0) {
        this.selectSubject(levelData.subjects[0].id)
      } else if (levelData && levelData.experiments && levelData.experiments.length > 0) {
        // 如果没有子分类但有实验，自动选择第一个实验
        this.currentExperimentId = levelData.experiments[0].id
      }
    },
    selectSubject(subjectId) {
      this.currentSubject = subjectId
      // 自动选择第一个实验
      const levelData = this.currentLevelData
      if (levelData && levelData.subjects) {
        const subject = levelData.subjects.find(subj => subj.id === subjectId)
        if (subject && subject.experiments && subject.experiments.length > 0) {
          this.currentExperimentId = subject.experiments[0].id
        } else {
          this.currentExperimentId = null
        }
      } else {
        this.currentExperimentId = null
      }
    },
    selectExperiment(experimentId) {
      this.currentExperimentId = experimentId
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

.level-selector {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin: 20px 0;
  flex-wrap: wrap;
}

.level-item {
  padding: 8px 16px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.1);
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: bold;
  font-size: 0.9em;
}

.level-item:hover {
  background: rgba(100, 200, 255, 0.2);
  transform: translateY(-2px);
}

.level-item.active {
  background: linear-gradient(135deg, #64c8ff, #4169e1);
  color: #fff;
  box-shadow: 0 5px 20px rgba(100, 200, 255, 0.4);
}

.subject-selector {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin: 20px 0;
  flex-wrap: wrap;
}

.subject-item {
  padding: 8px 16px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.1);
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: bold;
  font-size: 0.9em;
}

.subject-item:hover {
  background: rgba(100, 200, 255, 0.2);
  transform: translateY(-2px);
}

.subject-item.active {
  background: linear-gradient(135deg, #64c8ff, #4169e1);
  color: #fff;
  box-shadow: 0 5px 20px rgba(100, 200, 255, 0.4);
}

.experiment-details {
  margin-top: 20px;
}

.experiment-list {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 20px;
  margin: 20px 0;
}

.experiment-list h3 {
  color: #64c8ff;
  margin-bottom: 15px;
  font-size: 1.2em;
  border-bottom: 2px solid rgba(100, 200, 255, 0.2);
  padding-bottom: 10px;
}

.experiment-list-items {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 10px;
}

.experiment-list-item {
  padding: 12px 16px;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.1);
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: bold;
  text-align: center;
}

.experiment-list-item:hover {
  background: rgba(100, 200, 255, 0.2);
  transform: translateY(-2px);
}

.experiment-list-item.active {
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