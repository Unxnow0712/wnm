<template>
  <div class="min-h-screen bg-slate-100 text-utama font-sans">
    
    <nav class="sticky top-0 z-50 bg-white p-4">
      <div class="max-w-7xl mx-auto flex justify-between items-center">
        <div class="flex items-center">
          <img src="/logo.png" alt="WNM Logo" class="h-10 w-auto object-contain" />
        </div>

        <div class="flex gap-8">
          <router-link
            to="/"
            class="hover:text-cyan-400 transition-colors font-bold px-4 py-2 rounded-lg hover:bg-slate-100"
            >Home</router-link
          >
          <router-link
            to="/login"
            class="hover:text-purple-400 transition-colors font-bold px-4 py-2 rounded-lg hover:bg-slate-100"
            >Login</router-link
          >
        </div>
      </div>
    </nav>

    <main class="max-w-4xl mx-auto mt-1 p-4">
      <router-view></router-view>
    </main>
  </div>
</template>
