<template>
<div class="app">
<AppHeader></AppHeader>
<AppNav @show-add="handleShowAdd"></AppNav>
<div class="main">
<AppMainAdd v-if="addVisible" :visible="addVisible" @close-add="handleCloseAdd" @add-music="handleAddMusic"></AppMainAdd>
<AppMainEdit v-if="editVisible" :visible="editVisible" :current-music="currentEditMusic" @close-edit="handleCloseEdit" @update-music="handleUpdateMusic"></AppMainEdit>
<AppMainList :music-data="musicdata" @preview-music="handlePreviewMusic" @edit-music="handleEditMusic" @delete-music="handleDeleteMusic"></AppMainList>
<AppMainPreview :visible="previewVisible" :current-music="currentPreviewMusic" @close-preview="closePreview"></AppMainPreview>
</div>
<AppFooter></AppFooter>
</div>
</template>

<script>
import AppHeader from './components/AppHeader.vue';
import AppNav from './components/AppNav.vue';
import AppMainList from './components/AppMainList.vue';
import AppMainPreview from './components/AppMainPreview.vue';
import AppMainAdd from './components/AppMainAdd.vue';
import AppMainEdit from './components/AppMainEdit.vue';
import AppFooter from './components/AppFooter.vue';
export default {
components:{
AppHeader,
AppNav,
AppMainList,
AppMainPreview,
AppMainAdd,
AppMainEdit,
AppFooter
},
data(){
return{
previewVisible: false,
currentPreviewMusic: {},
musicdata: [],
addVisible: false,
editVisible: false,
currentEditMusic: {}
}
},
mounted() {
this.loadMusicData();
},
methods: {
loadMusicData() {
const savedMusicData = localStorage.getItem('musicdata');
if (savedMusicData) {
this.musicdata = JSON.parse(savedMusicData);
} else {
this.musicdata = [];
this.saveMusicData();
}
},
saveMusicData() {
localStorage.setItem('musicdata', JSON.stringify(this.musicdata));
},
handlePreviewMusic(music) {
this.currentPreviewMusic = music;
this.previewVisible = true;
},
closePreview() {
this.previewVisible = false;
},
handleDeleteMusic(item) {
if (confirm('确定要删除音乐《' + item.name + '》吗？')) {
this.musicdata = this.musicdata.filter(music => music.id !== item.id);
this.saveMusicData();
this.closePreview();
}
},
handleAddMusic(music) {
this.musicdata.push(music);
this.saveMusicData();
this.addVisible = false;
this.closePreview();
},
handleShowAdd() {
this.addVisible = true;
},
handleCloseAdd() {
this.addVisible = false;
},
handleEditMusic(music) {
this.currentEditMusic = music;
this.editVisible = true;
},
handleCloseEdit() {
this.editVisible = false;
this.currentEditMusic = {};
},
handleUpdateMusic(updatedMusic) {
const index = this.musicdata.findIndex(music => music.id === updatedMusic.id);
if (index !== -1) {
this.musicdata.splice(index, 1, updatedMusic);
this.saveMusicData();
this.closePreview();
}
this.handleCloseEdit();
}
}
}
</script>

<style>
.app{
max-width: 1200px;
margin: 0 auto;
padding: 20px;
}
.main {
background-color: white;
border-radius: 8px;
padding: 30px;
box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
</style>