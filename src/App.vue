<template>
  <div id="app-container">
    <header class="app-header">
      <div class="header-content">
        <div class="logo-section">
          <div class="logo-icon">◆</div>
          <div>
            <h1>GenLab</h1>
            <p class="subtitle">AWS Resource Access Platform</p>
          </div>
        </div>
      </div>
    </header>

    <main class="main-content">
      <div class="controls-panel">
        <div class="panel-header">
          <h2>Generate Content</h2>
          <p class="panel-subtitle">Select a model and enter your prompt</p>
        </div>

        <div class="form-group">
          <label for="model-select" class="form-label">
            <span class="label-text">AI Model</span>
            <span class="label-badge">Required</span>
          </label>
          <select id="model-select" v-model="selectedModel" class="form-input select-input">
            <option value="">Select a model...</option>
            <option value="stable-diffusion">Stable Diffusion v2.1</option>
            <option value="dall-e">DALL-E 3</option>
            <option value="midjourney">Midjourney</option>
            <option value="claude">Claude Vision</option>
          </select>
        </div>

        <div class="form-group">
          <label for="prompt" class="form-label">
            <span class="label-text">Prompt</span>
            <span class="char-count">{{ userPrompt.length }}/1000</span>
          </label>
          <textarea
            id="prompt"
            v-model="userPrompt"
            placeholder="Describe in detail what you want to generate..."
            maxlength="1000"
            class="form-input textarea-input"
            rows="6"
          ></textarea>
          <p class="form-hint">Be specific and descriptive for better results</p>
        </div>

        <button 
          @click="generateImage" 
          :disabled="isLoading || !selectedModel"
          class="generate-button"
        >
          <span v-if="!isLoading" class="button-icon">→</span>
          <span v-else class="button-spinner">⟳</span>
          {{ isLoading ? 'Generating...' : 'Generate Image' }}
        </button>
      </div>

      <div class="display-panel">
        <div class="panel-header">
          <h2>Generated Result</h2>
          <p class="panel-subtitle" v-if="generatedImage">Ready to download</p>
          <p class="panel-subtitle" v-else>Your generated image will appear here</p>
        </div>
        <div class="image-container">
          <img v-if="generatedImage" :src="generatedImage" alt="Generated result" class="generated-image" />
          <div v-else class="image-placeholder">
            <div class="placeholder-icon">🎨</div>
            <p>Generated image will appear here</p>
          </div>
        </div>
      </div>
    </main>

    <footer class="status-footer">
      <div class="status-content">
        <span :class="['status-indicator', { 'status-loading': isLoading }]"></span>
        <span class="status-text">{{ statusMessage }}</span>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      selectedModel: '',
      userPrompt: '',
      generatedImage: null,
      isLoading: false,
      statusMessage: 'Ready',
    }
  },
  methods: {
    async generateImage() {
      if (!this.selectedModel || !this.userPrompt.trim()) {
        this.statusMessage = 'Error: Please select a model and enter a prompt'
        return
      }

      this.isLoading = true
      this.statusMessage = 'Generating image...'

      try {
        // TODO: Replace with actual AWS API call
        await new Promise(resolve => setTimeout(resolve, 2000))
        this.generatedImage = 'https://via.placeholder.com/600x400?text=Generated+Image'
        this.statusMessage = 'Image generated successfully!'
      } catch (error) {
        this.statusMessage = `Error: ${error.message}`
        console.error('Error generating image:', error)
      } finally {
        this.isLoading = false
      }
    },
  },
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', sans-serif;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
}

.app-header {
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
  color: white;
  padding: 28px 40px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
  border-bottom: 3px solid #00d4ff;
}

.header-content {
  max-width: 1400px;
  margin: 0 auto;
}

.logo-section {
  display: flex;
  align-items: center;
  gap: 16px;
}

.logo-icon {
  font-size: 32px;
  font-weight: bold;
  color: #00d4ff;
}

.app-header h1 {
  font-size: 32px;
  font-weight: 700;
  letter-spacing: -0.5px;
}

.subtitle {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.8);
  margin-top: 4px;
  font-weight: 400;
}

.main-content {
  flex: 1;
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 28px;
  padding: 40px;
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
}

.controls-panel,
.display-panel {
  background: white;
  border-radius: 12px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.08);
  padding: 32px;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.panel-header {
  border-bottom: 2px solid #f0f4f8;
  padding-bottom: 20px;
}

.panel-header h2 {
  font-size: 20px;
  font-weight: 600;
  color: #1e3c72;
  margin-bottom: 6px;
}

.panel-subtitle {
  font-size: 13px;
  color: #7a8fa3;
  font-weight: 400;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.form-label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 14px;
  font-weight: 600;
  color: #2c3e50;
}

.label-badge {
  font-size: 11px;
  background: #ffe6e6;
  color: #d63031;
  padding: 3px 8px;
  border-radius: 4px;
  font-weight: 600;
}

.char-count {
  font-size: 12px;
  color: #95a5a6;
  font-weight: 400;
}

.form-input {
  padding: 12px 14px;
  border: 2px solid #e8ecf1;
  border-radius: 8px;
  font-size: 14px;
  font-family: inherit;
  transition: all 0.3s ease;
  background: #f8fafb;
}

.select-input {
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%232c3e50' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 12px center;
  padding-right: 36px;
  cursor: pointer;
}

.form-input:focus {
  outline: none;
  border-color: #00d4ff;
  background: white;
  box-shadow: 0 0 0 3px rgba(0, 212, 255, 0.1);
}

.textarea-input {
  resize: vertical;
  min-height: 140px;
  line-height: 1.5;
}

.form-hint {
  font-size: 12px;
  color: #95a5a6;
  margin-top: -6px;
}

.generate-button {
  padding: 14px 24px;
  background: linear-gradient(135deg, #00d4ff 0%, #0099cc 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 8px;
  box-shadow: 0 4px 12px rgba(0, 212, 255, 0.3);
}

.generate-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(0, 212, 255, 0.4);
  background: linear-gradient(135deg, #00e6ff 0%, #00aadd 100%);
}

.generate-button:active:not(:disabled) {
  transform: translateY(0);
}

.generate-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

.button-icon {
  font-size: 16px;
}

.button-spinner {
  display: inline-block;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.image-container {
  flex: 1;
  border: 2px dashed #e8ecf1;
  border-radius: 8px;
  overflow: hidden;
  background: linear-gradient(135deg, #f8fafb 0%, #f0f4f8 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 400px;
  transition: all 0.3s ease;
}

.generated-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  padding: 12px;
}

.image-placeholder {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  color: #95a5a6;
}

.placeholder-icon {
  font-size: 48px;
  opacity: 0.5;
}

.status-footer {
  background: #2c3e50;
  color: white;
  padding: 14px 40px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  position: sticky;
  bottom: 0;
}

.status-content {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 12px;
}

.status-indicator {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #27ae60;
  display: inline-block;
}

.status-indicator.status-loading {
  background: #f39c12;
  animation: pulse 1.5s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

.status-text {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.9);
}

@media (max-width: 1024px) {
  .main-content {
    grid-template-columns: 1fr;
    gap: 20px;
    padding: 24px;
  }
}

@media (max-width: 768px) {
  .app-header {
    padding: 20px 20px;
  }

  .header-content h1 {
    font-size: 24px;
  }

  .controls-panel,
  .display-panel {
    padding: 20px;
  }

  .panel-header h2 {
    font-size: 18px;
  }

  .status-footer {
    padding: 12px 20px;
  }
}
</style>
