<template>
<div id="preview" :class="{ hidden: !visible }">
<h2>简谱预览</h2>
<div class="preview-content">
<h3 id="preview-title">{{ currentMusic.name }}</h3>
<div class="preview-image">
<img id="preview-img" :src="getImageUrl(currentMusic.img)" v-if="currentMusic.img">
</div>
<div class="preview-audio">
<audio id="preview-audio" :src="getAudioUrl(currentMusic.audio)" controls v-if="currentMusic.audio">
</audio>
</div>
<button id="close-preview" @click="handleClosePreview">关闭预览</button>
</div>
</div>
</template>

<script>
export default {
props: {
visible: {
type: Boolean,
default: false
},
currentMusic: {
type: Object,
default: () => ({})
}
},
watch: {
visible(newVal) {
if (!newVal) {
const audioElement = document.getElementById('preview-audio');
if (audioElement) {
    audioElement.pause();
    audioElement.currentTime = 0;
}
}
}
},
methods: {
handleClosePreview() {
this.$emit('close-preview');
},
getImageUrl(fileName) {
if (!fileName) return '';
try {
return require('../assets/music/' + fileName);
} catch (error) {
console.error('图片资源加载失败:', error);
return '';
}
},
getAudioUrl(fileName) {
if (!fileName) return '';
try {
return require('../assets/video/' + fileName);
} catch (error) {
console.error('音频资源加载失败:', error);
return '';
}
}
}
}
</script>

<style>
.hidden {
  display: none;
}
.preview-content {
    text-align: center;
}
#preview-title {
    font-size: 1.8rem;
    color: #4a5568;
    margin-bottom: 20px;
}
.preview-image {
    margin: 30px 0;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    border-radius: 8px;
    overflow: hidden;
}
#preview-img {
    max-width: 100%;
    height: auto;
}
.preview-audio {
    margin: 30px auto;
    max-width: 500px;
}
#preview-audio {
    width: 100%;
    margin-bottom: 20px;
}
#close-preview {
    padding: 10px 25px;
    background-color: #667eea;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 1rem;
    transition: background-color 0.7s ease;
}
#close-preview:hover {
    background-color: #5a67d8;
}
</style>