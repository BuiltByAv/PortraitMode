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
            <p class="placeholder-title">No image yet</p>
            <p class="placeholder-hint">Select a model and enter a prompt to get started</p>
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
