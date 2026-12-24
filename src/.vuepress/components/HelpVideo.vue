<template>
  <figure class="px-help-video">
    <video
      controls
      playsinline
      preload="none"
      :poster="poster"
      :aria-label="caption"
    >
      <source v-if="webm" :src="webm" type="video/webm" />
      <source v-if="mp4" :src="mp4" type="video/mp4" />
      <track
        v-if="vtt"
        kind="captions"
        :src="vtt"
        :srclang="locale"
        :label="locale.toUpperCase()"
        default
      />
    </video>
    <figcaption v-if="caption">{{ caption }}</figcaption>
  </figure>
</template>

<script>
export default {
  name: 'HelpVideo',
  props: {
    poster: { type: String, default: '' },
    mp4: { type: String, required: true },
    webm: { type: String, default: '' },
    vtt: { type: String, default: '' },
    locale: { type: String, default: 'en' },
    caption: { type: String, default: '' },
  },
};
</script>

<style scoped>
.px-help-video {
  margin: 1.25rem 0;
  border: 1px solid rgba(128, 128, 128, 0.25);
  border-radius: 8px;
  overflow: hidden;
}

.px-help-video video {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  background: #0f172a;
}

.px-help-video figcaption {
  padding: 0.6rem 0.85rem;
  font-size: 0.875rem;
  opacity: 0.85;
}
</style>
