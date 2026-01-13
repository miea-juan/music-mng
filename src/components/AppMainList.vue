<template>
<div id="list" class="section">
<h2>简谱列表</h2>
<div class="search">
<input type="text" id="serach-input" v-model="searchQuery" placeholder="搜索你要的谱子" autocomplete="off">
<button id="clear-btn" @click="clearSearch">清空搜索</button>
</div>
<div v-if="filteredMusicData.length > 0" class="music-list">
<div v-for="item in filteredMusicData" :key="item.id" class="music-card">
<h3>{{ item.name }}</h3>
<div class="card-actions">
<button class="btn preview-btn" :data-id="item.id" @click="previewMusic(item)">预览</button>
<button class="btn edit-btn" :data-id="item.id" @click="editMusic(item)">编辑</button>
<button class="btn delete-btn" :data-id="item.id" @click="deleteMusic(item)">删除</button>
</div>
</div>
</div>
<p v-else class="no-results">{{ searchQuery ? '没有找到匹配的简谱' : '列表为空，请点击添加简谱' }}</p>
</div>
</template>

<script>
export default {
props: {
musicData: {
type: Array,
default: () => []
}
},
data() {
return {
searchQuery: ''
}
},
computed: {
filteredMusicData() {
if (!this.searchQuery) {
return this.musicData;
}
return this.musicData.filter(music => 
music.name.toLowerCase().includes(this.searchQuery.toLowerCase())
);
}
},
methods: {
clearSearch() {
this.searchQuery = '';
},
previewMusic(item) {
this.$emit('preview-music', item);
},
editMusic(item) {
this.$emit('edit-music', item);
},
deleteMusic(item) {
this.$emit('delete-music', item);
}
}
}
</script>

<style>
.search{
margin-bottom: 20px;
display: flex;
gap: 10px;
}
.search input {
flex: 1;
padding: 12px;
border: 1px solid #e2e8f0;
border-radius: 4px;
font-size: 1rem;
}
.search button {
padding: 12px 24px;
background-color: #95a1d6;
color: white;
border: none;
border-radius: 4px;
cursor: pointer;
transition: background-color 1s ease;
}
.search button:hover {
background-color: #838de9;
}
.search button:active{
background-color: #fff;
}
.music-list {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 20px;
}
.music-card {
    background-color: #f8f9fa;
    border-radius: 8px;
    padding: 20px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.music-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
}
.music-card h3 {
    color: #4a5568;
    margin-bottom: 15px;
    font-size: 1.3rem;
}
.card-actions {
    display: flex;
    gap: 10px;
    margin-top: 15px;
}
.btn {
    padding: 8px 16px;
    border: none;
    border-radius: 4px;
    font-size: 0.9rem;
    text-align: center;
}
.preview-btn {
    background-color: #667eea;
    color: white;
}
.preview-btn:hover {
    background-color: #5a67d8;
}
.edit-btn {
    background-color: #ed8936;
    color: white;
}
.edit-btn:hover {
    background-color: #dd6b20;
}
.delete-btn {
    background-color: #f05252;
    color: white;
}
.delete-btn:hover {
    background-color: #e53e3e;
}
.no-results{
    text-align: center;
    font-size: 1.5rem;
    color: #8e95a1;
}
</style>