<template>
<div id="edit" class="add-modal-overlay" @click="closeEdit">
<div class="add-modal-content" @click.stop>
<div class="section-header">
<h2>编辑简谱</h2>
<button class="close-btn" @click="closeEdit">×</button>
</div>
<div class="add-form">
<div class="form-group">
<label for="music-name">修改名称:</label>
<input type="text" id="music-name" v-model="editMusic.name" placeholder="请输入音乐名称">
</div>
<div class="form-group">
<label for="music-img">选择修改的图片:</label>
<input type="file" id="music-img" accept="image/*" @change="handleImageSelect">
<span v-if="editMusic.img" class="file-name">{{ editMusic.img }}</span>
</div>
<div class="form-group">
<label for="music-audio">选择修改的音频:</label>
<input type="file" id="music-audio" accept="audio/*" @change="handleAudioSelect">
<span v-if="editMusic.audio" class="file-name">{{ editMusic.audio }}</span>
</div>
<button class="add-btn" @click="updateMusic">保存修改</button>
</div>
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
data() {
return {
editMusic: {
name: '',
img: '',
audio: ''
},
editingId: null,
editingIndex: null,
editingOriginal: null
}
},
watch: {
currentMusic: {
handler(newMusic) {
if (newMusic && newMusic.id) {
this.editingId = newMusic.id;
this.editMusic.name = newMusic.name;
this.editMusic.img = newMusic.img;
this.editMusic.audio = newMusic.audio;
this.editingOriginal = JSON.parse(JSON.stringify(newMusic));
}
},
immediate: true
}
},
methods: {
closeEdit() {
this.$emit('close-edit');
},
handleImageSelect(event) {
const file = event.target.files[0];
if (file) {
this.editMusic.img = file.name;
}
},
handleAudioSelect(event) {
const file = event.target.files[0];
if (file) {
this.editMusic.audio = file.name;
}
},
updateMusic() {
if (!this.editMusic.name) {
alert('请输入音乐名称');
return;
}
if (!this.editMusic.img) {
alert('请选择图片文件');
return;
}
const updatedMusic = {
id: this.editingId,
name: this.editMusic.name,
img: this.editMusic.img,
audio: this.editMusic.audio
};
this.$emit('update-music', updatedMusic);
this.closeEdit();
}
}
}
</script>

<style>
.add-modal-overlay {
position: fixed;
top: 0;
left: 0;
right: 0;
bottom: 0;
background-color: rgba(0, 0, 0, 0.5);
display: flex;
align-items: center;
justify-content: center;
z-index: 1000;
}
.add-modal-content {
background-color: white;
border-radius: 8px;
box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
width: 90%;
max-width: 500px;
max-height: 90vh;
overflow-y: auto;
animation: modalSlideIn 0.3s ease-out;
}
@keyframes modalSlideIn {
from {
opacity: 0;
transform: translateY(-50px) scale(0.9);
}
to {
opacity: 1;
transform: translateY(0) scale(1);
}
}
.section-header {
display: flex;
justify-content: space-between;
align-items: center;
padding: 20px;
border-bottom: 1px solid #e2e8f0;
margin: 0;
}
.section-header h2 {
color: #4a5568;
font-size: 1.5rem;
margin: 0;
}
.close-btn {
background-color: #e2e8f0;
color: #4a5568;
border: none;
border-radius: 50%;
width: 30px;
height: 30px;
font-size: 1.5rem;
cursor: pointer;
display: flex;
align-items: center;
justify-content: center;
transition: background-color 0.3s ease;
padding: 0;
line-height: 1;
}
.close-btn:hover {
background-color: #cbd5e0;
}
.add-form {
padding: 30px;
}
.form-group {
margin-bottom: 20px;
}
.form-group label {
display: block;
margin-bottom: 8px;
color: #4a5568;
font-weight: 500;
}
.form-group input {
width: 100%;
padding: 12px;
border: 1px solid #e2e8f0;
border-radius: 4px;
font-size: 1rem;
box-sizing: border-box;
transition: border-color 0.3s ease;
}
.form-group input[type="file"] {
padding: 8px;
cursor: pointer;
background-color: #f7fafc;
}
.form-group input[type="file"]:hover {
background-color: #edf2f7;
}
.file-name {
display: block;
margin-top: 8px;
padding: 8px;
background-color: #f7fafc;
border-radius: 4px;
font-size: 0.9rem;
color: #4a5568;
border: 1px solid #e2e8f0;
overflow: hidden;
text-overflow: ellipsis;
white-space: nowrap;
}
.form-group input:focus {
outline: none;
border-color: #667eea;
box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}
.add-btn {
padding: 12px 24px;
background-color: #48bb78;
color: white;
border: none;
border-radius: 4px;
cursor: pointer;
font-size: 1rem;
transition: background-color 0.3s ease;
width: 100%;
}
.add-btn:hover {
background-color: #38a169;
}
@media (max-width: 600px) {
.add-modal-content {
width: 95%;
margin: 20px;
}
.add-form {
padding: 20px;
}
}
</style>