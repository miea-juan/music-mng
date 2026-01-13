<template>
<div class="nav" :class="{ 'fixed': isFixed }">
<ul>
<li><a href="#list">简谱列表</a></li>
<li><a href="#add" @click.stop="$emit('show-add')">添加简谱</a></li>
<li><a href="#preview">简谱预览</a></li>
</ul>
</div>
</template>

<script>
export default {
data() {
return {
isFixed: false,
navOffsetTop: 0
}
},
mounted() {
this.navOffsetTop = this.$el.offsetTop;
window.addEventListener('scroll', this.handleScroll);
},
methods: {
handleScroll() {
this.isFixed = window.scrollY > this.navOffsetTop;
}
}
}
</script>

<style>
.nav {
background-color: white;
padding: 15px;
border-radius: 8px;
margin-bottom: 30px;
box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
transition: all 1s ;
position: relative;
width: 100%;
opacity: 1;
}
.nav ul {
list-style: none;
display: flex;
justify-content: center;
}
.nav ul li {
margin: 0 20px;
}
.nav ul li a {
text-decoration: none;
color: #667eea;
font-size: 1.1rem;
font-weight: 800;
padding: 8px 16px;
border-radius: 4px;
transition: all 0.3s ease;
}
.nav ul li a:hover {
background-color: #667eea;
color: white;
transform: translateY(-2px);
}
.nav.fixed {
position: fixed; 
top: 0;
left: 0;
width: 100%;
z-index: 1000;
margin-bottom: 0;
padding: 5px;
border-radius: 0;
box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
opacity: 0.6;
transition: all 0.5s;
animation: slideDown 0.3s ease-out forwards;
}
.nav.fixed ul li a {
color: #9299b3;
}
@keyframes slideDown {
from {
transform: translateY(-100%);
opacity: 0;
}
to {
transform: translateY(0);
opacity: 0.98;
}
}
</style>