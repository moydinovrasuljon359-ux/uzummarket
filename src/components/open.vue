
<template>
  <div class="min-h-screen bg-[#0a0a0a] text-white font-sans selection:bg-emerald-500/30">
    <main class="relative max-w-7xl mx-auto px-6 py-12 lg:py-20 flex flex-col lg:flex-row items-center justify-between gap-12">
      
      <div class="relative w-full lg:w-3/5 group">
        <div class="absolute inset-0 bg-gradient-to-r from-emerald-900/20 to-transparent rounded-3xl -z-10"></div>
        
        <div class="relative flex items-end justify-center">
          <img src="https://pngimg.com/uploads/washing_machine/washing_machine_PNG15585.png" alt="Artel Washing Machine" 
            class="w-[950px] h-[560px] max-w-md drop-shadow-[0_20px_50px_rgba(16,185,129,0.3)] transition-transform duration-500 group-hover:scale-105 mt-[60px]"/>
        </div>

        <div class="hidden lg:block absolute left-0 bottom-0 w-32 space-y-4 opacity-50">
        </div>
      </div>

      <router-link to="/birrrrr">
        <div class="w-full lg:w-2/5 space-y-8 text-center lg:text-left">
        <div class="space-y-4">
          <div class="flex flex-col items-center lg:items-start gap-4">
            <div class="w-20 h-20 bg-emerald-500/10 rounded-2xl flex items-center justify-center border border-emerald-500/20">
               <svg class="w-12 h-12 text-emerald-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M3 6l3 12h12l3-12H3z" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M12 12c1.5 0 3-1 3-3s-1.5-3-3-3-3 1-3 3 1.5 3 3 3z" />
               </svg>
            </div>
            
            <h1 class="text-4xl md:text-6xl font-black tracking-tighter leading-tight">
              <span class="text-emerald-400 block uppercase italic">Gipoallergen</span>
              <span class="text-white uppercase">Kir Yuvish</span>
            </h1>
          </div>
        </div>

        <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4">
          <button class="px-8 py-3 bg-white/10 hover:bg-white/20 border border-white/20 rounded-full font-medium transition-all backdrop-blur-sm">
            Videoni ko'rish
          </button>
          
          <button class="px-8 py-3 bg-emerald-500 hover:bg-emerald-600 ml-[200px] mt-[-70px] text-black font-bold rounded-full shadow-[0_0_20px_rgba(16,185,129,0.4)] transition-all transform ">
            Batafsil
          </button>
        </div>
      </div>
      </router-link>

    </main>

  </div>
  
</template>



