<script setup lang="ts">
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
<div class="min-h-screen p-6 bg-slate-100">
  <!-- <div class="h-80 bg-slate-200 rounded-lg flex flex-col items-center justify-center gap-5">
    <div class="w-16 h-16 bg-white rounded-xl shadow flex items-center justify-center font-semibold">
     Card
    </div>
    <div class="w-16 h-16 bg-white rounded-xl shadow flex items-center justify-center font-semibold">
     Card
    </div>
    <div class="w-16 h-16 bg-white rounded-xl shadow flex items-center justify-center font-semibold">
     Card
    </div>
  </div> -->

  
  <!-- <div class="h-14 bg-white rounded-lg shadow px-4 flex justify-between items-center ">
    <div class="font-bold">Logo</div>

    <nav class="flex items-center gap-6 text-slate-700">
      <a href="#" class="hover:text-slate-900">Home</a>
      <a href="#" class="hover:text-slate-900">Blog</a>
      <a href="#" class="hover:text-slate-900">Contact</a>
    </nav>
    
  </div> -->

  <div class="h-80 rounded-lg overflow-hidden shadow bg-white flex">
    <aside class="w-64 bg-slate-800 text-white p-4">
      <div class="font-bold mb-4">Menu</div>
      <ul class="flex flex-col gap-3 text-slate-200">
        <li class="bg-slate-700/60 rounded px-3 py-2">Dashboard</li>
        <li class="bg-slate-700/60 rounded px-3 py-2">Orders</li>
        <li class="bg-slate-700/60 rounded px-3 py-2">Products</li>
        <li class="bg-slate-700/60 rounded px-3 py-2">Customers</li>
        <li class="bg-slate-700/60 rounded px-3 py-2">Settings</li>
      </ul>

    </aside>

    <main class="flex-1 p-6">
      <h2 class="text-lg font-semibold">Content</h2>
      <p class="text-slate-600">Nguyen Van A</p>
    </main>
  </div>
</div>
  <!-- <HelloWorld /> -->
</template>
