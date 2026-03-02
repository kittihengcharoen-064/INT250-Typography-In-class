<script setup>

</script>


<template>
  <div class="bg-gray-50 min-h-screen p-8 flex justify-center items-center">
    <div class="bg-white  p-10 shadow-sm border border-gray-100 rounded-lg">
      
      <div class="flex justify-end space-x-6 text-gray-500 mb-8">
        <a href="#">Vector</a> 
        <a href="#">Illustrations</a> 
        <a href="#" class="text-black">Images</a> 
        <a href="#">Icons</a> 
      </div>
      
      <div class="flex justify-between items-center mb-10">
        <div class="relative w-64">
          <input type="text" class="w-full bg-gray-100 rounded px-3 py-2 outline-none" placeholder="Search">
          <span class="absolute right-3 top-2 text-gray-400">
            <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </span> 
        </div>
        <button class="bg-black text-white px-10 py-2 rounded shadow-lg">
          Upload
        </button>
      </div>

      <div class="grid grid-cols-3 gap-4 max-w-4xl">
        <div class="aspect-video max-w-2xl">
          <img src="https://images.unsplash.com/photo-1770490085047-1460359929e7?q=80&w=1974&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" class="w-full h-full object-cover">
        </div>
        <div class="aspect-video">
          <img src="https://images.unsplash.com/photo-1481277542470-605612bd2d61?w=400" class="w-full h-full object-cover">
        </div>
        <div class="aspect-video ">
          <img src="https://plus.unsplash.com/premium_photo-1661726457110-c43a88d74567?q=80&w=2070&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" class="w-full h-full object-cover">
        </div>
        <div class="aspect-video ">
          <img src="https://images.unsplash.com/photo-1616683693504-3ea7e9ad6fec?q=80&w=987&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" class="w-full h-full object-cover">
        </div>
        <div class="aspect-video   ">
          <img src="https://images.unsplash.com/photo-1477959858617-67f85cf4f1df?w=400" class="w-full h-full object-cover">
        </div>
        <div class="aspect-video  ">
          <img src="https://images.unsplash.com/photo-1505118380757-91f5f5632de0?w=400" class="w-full h-full object-cover">
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped>

</style>