<template>
  <div class="image-card">

    <div class="image-wrap" :style="wrapStyle">

      <!-- Shimmer skeleton while loading -->
      <div v-if="loading" class="skeleton"></div>

      <!-- Error state -->
      <div v-else-if="error" class="error-state">
        <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24"
          fill="none" stroke="currentColor" stroke-width="1.5"
          stroke-linecap="round" stroke-linejoin="round">
          <rect x="3" y="3" width="18" height="18" rx="2"/>
          <circle cx="8.5" cy="8.5" r="1.5"/>
          <polyline points="21 15 16 10 5 21"/>
        </svg>
        <span>Couldn't load</span>
      </div>

      <!-- The actual image -->
      <img
        v-show="!loading && !error"
        :src="src"
        :alt="alt"
        class="image"
        :class="{ 'image--ready': imageReady }"
        @load="onLoad"
        @error="onError"
      />

      <!-- Hover overlay with caption -->
      <div v-if="caption && !loading && !error && imageReady" class="overlay">
        <div class="overlay-inner">
          <span class="overlay-label">{{ label }}</span>
          <p class="overlay-caption">{{ caption }}</p>
        </div>
      </div>

    </div>

    <!-- Below-image meta row -->
    <div class="meta">
      <span class="meta-label">{{ label }}</span>
      <span v-if="loading" class="meta-status">Loading…</span>
      <span v-else-if="error" class="meta-status meta-status--error">Failed</span>
      <span v-else class="meta-status meta-status--done">✓ Loaded</span>
    </div>

  </div>
</template>

<script>
export default {
  name: 'AppImage',

  props: {
    src:          { type: String, required: true },
    alt:          { type: String, default: 'Image' },
    caption:      { type: String, default: '' },
    label:        { type: String, default: '' },
    width:        { type: String, default: '100%' },
    height:       { type: String, default: '280px' },
    borderRadius: { type: String, default: '12px' }
  },

  data() {
    return { loading: true, error: false, imageReady: false }
  },

  computed: {
    wrapStyle() {
      return { width: this.width, height: this.height, borderRadius: this.borderRadius }
    }
  },

  methods: {
    onLoad() {
      this.loading = false
      setTimeout(() => { this.imageReady = true }, 60)
    },
    onError() {
      this.loading = false
      this.error = true
    }
  }
}
</script>

<style scoped>
.image-card {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.image-wrap {
  position: relative;
  overflow: hidden;
  flex-shrink: 0;
  background: #161616;
}

/* Shimmer */
.skeleton {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    105deg,
    #1a1a1a 0%,
    #1a1a1a 35%,
    #2e2e2e 50%,
    #1a1a1a 65%,
    #1a1a1a 100%
  );
  background-size: 300% 100%;
  animation: shimmer 2s ease-in-out infinite;
}

@keyframes shimmer {
  0%   { background-position: 120% 0; }
  100% { background-position: -120% 0; }
}

/* Error */
.error-state {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  background: #161616;
  color: #444;
  font-size: 0.75rem;
  letter-spacing: 0.08em;
}

/* Image */
.image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  opacity: 0;
  transition: opacity 0.7s ease;
}

.image--ready { opacity: 1; }

/* Hover overlay */
.overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    rgba(0,0,0,0.82) 0%,
    rgba(0,0,0,0.2) 55%,
    transparent 100%
  );
  opacity: 0;
  transition: opacity 0.35s ease;
  display: flex;
  align-items: flex-end;
}

.image-wrap:hover .overlay { opacity: 1; }

.overlay-inner {
  padding: 20px 22px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.overlay-label {
  font-size: 0.6rem;
  font-weight: 500;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: #c9a84c;
}

.overlay-caption {
  font-size: 0.88rem;
  font-weight: 300;
  color: #e8e4da;
  line-height: 1.55;
  margin: 0;
}

/* Meta row */
.meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 2px;
}

.meta-label {
  font-size: 0.7rem;
  font-weight: 400;
  letter-spacing: 0.06em;
  color: #666;
}

.meta-status {
  font-size: 0.62rem;
  letter-spacing: 0.1em;
  color: #444;
}

.meta-status--error { color: #7a3030; }
.meta-status--done  { color: #3a7a3a; }
</style>
