<template>
<div class="header">
<h1>简谱架</h1>
</div>
</template>

<script>
export default {}
</script>

<style>
.header {
text-align: center;
padding: 10px 0;
background: linear-gradient(135deg, #667eea, #764ba2, #a993be, #667eea);
background-size: 400% 400%;
color: white;
border-radius: 20px;
margin-bottom: 30px;
box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
animation: gradientFlow 14s ease infinite;
transition: all 0.3s ease;
}
@keyframes gradientFlow {
0% {
background-position: 0% 50%;
}
50% {
background-position: 100% 50%;
}
100% {
background-position: 0% 50%;
}
}
.header:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 12px rgba(0, 0, 0, 0.3);
  animation: gradientFlow 7s ease infinite;
}
.header h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}
</style>