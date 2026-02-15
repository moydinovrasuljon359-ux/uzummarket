<script setup lang="ts">
import TheWelcome from '../components/TheWelcome.vue'
</script>

<template>
  <nav class="w-[1910px] h-[32px] bg-[#f0f0f0] ">
   <span class="flex items-center justify-center ml-[-1100px]">  <i class="bi bi-geo-alt-fill"></i>Tashkent <i class="bi bi-chevron-down"></i></span>
   <span class="flex items-center justify-center ml-[-800px] mt-[-25px]">Topshiriq punkitlari</span>
   <span class="flex items-center justify-center ml-[150px] mt-[-25px] text-blue-600">sotuvchi bolish</span>
   <span class="flex items-center justify-center ml-[450px] mt-[-25px] text-blue-600">topshiriq punkiti</span>
   <span class="flex items-center justify-center ml-[1100px] mt-[-25px]">ozbekcha</span>
   <span class="flex items-center justify-center ml-[720px] mt-[-24px]">savol-jvb</span>
   <span class="flex items-center justify-center ml-[900px] mt-[-24px]">buyurtma</span>
  </nav>
  <button class="w-[120px] h-[40px] bg-blue-400 rounded-[5px] ml-[600px] mt-[20px]">katalog</button>
  <input class="w-[527px] h-[40px] ml-[10px] border rounded-[5px]" type="text" placeholder="Qidirish...">
  <span class="m-[20px]"> <i class="bi bi-person m-[5px]"></i>kirish</span> 
  <span class="m-[10px]"> <i class="bi bi-heart m-[5px]"></i>sarlavha</span> 
  <span class="m-[20px]"> <i class="bi bi-basket3 m-[5px]"></i>savat</span> 
  <img class="ml-[340px] mt-[-40px]" src="" alt="">
    <a class="m-[30px] ml-[350px]" href="#"> hafta tovarlari</a>
    <a  class="m-[30px]" href="#">baxorgi koleksiya</a>
    <a  class="m-[30px]" href="#">sizning gozligingiz</a>
    <a  class="m-[30px]" href="#">hobi va ijod</a>
    <a  class="m-[30px]" href="#">smatfon</a>
    <a  class="m-[30px]" href="#">ramazonga tayorgalik</a>
    <a  class="m-[20px]" href="#">turizim,baliq ovi</a>
    <a  class="m-[30px]" href="#">yana</a>
    
  <img class="w-[15px] h-[15px] ml-[330px] mt-[-18px]" src="https://static.uzum.uz/baner/tovarnednew1612.png" alt="">
  <img class="w-[15px] h-[15px] ml-[490px] mt-[-17px]" src="https://static.uzum.uz/banners/feshn202.png" alt="">
  <img class="w-[15px] h-[15px] ml-[670px] mt-[-16px]" src="https://static.uzum.uz/baner/krasotanew1812.png" alt="">
  <img class="w-[15px] h-[15px] ml-[860px] mt-[-15px]" src="https://static.uzum.uz/baner/hobbi2110.png" alt="">
  <img class="w-[15px] h-[15px] ml-[1000px] mt-[-15px]" src="https://static.uzum.uz/baner/smart2010.png" alt="">
  <img class="w-[15px] h-[15px] ml-[1120px] mt-[-14px]" src="https://static.uzum.uz/banners/ramazan.png" alt="">
  <img class="rounded-[10px] w-[1220px] h-[413px] ml-[340px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
  <button class="m-[10px] w-[300px] h-[60px] bg-[#efefef] rounded-[10px] ml-[330px]">onalar va bolalar</button>
  <button class="m-[10px] w-[300px] h-[60px] bg-[#efefef] rounded-[10px]"> arzon narxlar</button>
  <button class="m-[10px] w-[300px] h-[60px] bg-[#efefef] rounded-[10px]">zamonaviy bozor</button>
  <button class="m-[10px] w-[290px] h-[60px] bg-[#efefef] rounded-[10px]">foydali fevral</button>
  <img class="w-[40px] h-[40px] ml-[370px] mt-[-60px]" src="https://static.uzum.uz/static/promo_images/756b6f56-9d2d-414c-a9d3-37d40d1c808b" alt="">
  <img class="w-[40px] h-[40px] ml-[710px] mt-[-40px]" src="https://static.uzum.uz/static/promo_images/a266cae1-db3a-4b40-a984-cf9220d9b2e8" alt="">
  <img class="w-[40px] h-[40px] ml-[1010px] mt-[-40px]" src="https://static.uzum.uz/static/promo_images/c1ade4dd-8de3-475e-9632-7ab0586ddcd9" alt="">
  <img class="w-[40px] h-[40px] ml-[1340px] mt-[-40px]" src="https://static.uzum.uz/static/promo_images/edae098a-e6d3-4304-aeaf-7ccacc3ae9aa" alt="">
 <div>
   <router-link to="/birrrrr">
    <div class="ml-[340px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
   </router-link>
  <div class="ml-[600px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[865px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1125px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1380px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
 </div>
 <div>
   <div class="ml-[340px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[600px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[865px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1125px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1380px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
 </div>
 <div>
   <div class="ml-[340px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[600px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[865px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1125px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1380px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
 </div>
  <div>
   <div class="ml-[340px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[600px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[865px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1125px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1380px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
 </div>
  <div>
   <div class="ml-[340px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[600px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[865px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1125px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1380px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
 </div>
  <div>
   <div class="ml-[340px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[600px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[865px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1125px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1380px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
 </div>
  <div>
   <div class="ml-[340px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[600px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[865px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1125px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
  <div class="ml-[1380px] mt-[-497px]">
    <img class="w-[232px] h-[309px] rounded-[10px] ml-[-10px] mt-[20px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
    <span>347 681 <i class="bi bi-window-desktop text-blue-600"></i></span>
    <h1 class="text-[#e4e4e7] ">365 980</h1>
    <h1 class="bg-yellow-400 w-[135px] h-[18px]  flex items-center justify-center rounded-[5px]">25 923 so'm/oyiga</h1>
    <h1 class=" text-[14px]">kukmara qopqog'i bilan <br> yopishmaydigan palov uchun qozon</h1>
    <button class="w-[224px] h-[52px] mt-[10px] bg-blue-600 rounded-[15px]">ertaga</button>
  </div>
 </div>

  <div class="w-[1897px] h-[715px] mt-[200px]"> 
    <p class="text-black ml-[220px] mt-[15px] text-[25px]">Покупайте в приложении, <br>так ещё удобнее </p>  
      <img class="ml-[210px] mt-[50px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
      <img class="ml-[210px] mt-[30px]" src="https://images.uzum.uz/d65gqhjq345uoeq1eoi0/t_product_540_high.jpg" alt="">
        <p class="ml-[210px] mt-[10px] text-black"> Наведите камеру на QR-код, <br>
чтобы скачать приложение</p>
          <p class="m-[10px] mt-[200px] text-black"> Статистика 
Пользовательское соглашение</p>
           <p class="text-black ml-[600px] mt-[-650px]"> Категории</p>
           <p class="ml-[600px] text-[balck]"> 
Досуг и развлечения <br>
Мебель  <br>
Бытовая техника <br>
Гигиена <br>
Электроника <br>
Одежда и обувь <br>
Товары для дома <br>
Аптека <br>
Красота и уход <br>
Хобби и творчество <br>
Дача и сад <br>
Книги <br>
Товары для школы и офиса <br>
Спортивные товары <br>
Товары для животных <br>
Строительство и ремонт <br>
Детские товары <br>
Ювелирные украшения</p>


      <p class="text-balck ml-[900px] mt-[-455px]"> Покупателям</p>
           <p class="ml-[900px] text-[balck]"> 

Как выбрать товар <br>
Оплата и доставка <br>
Покупайте как юрлицо <br>
О сервисе <br>
Возвраты <br>
 <br>
 <br>
<b class="text-[balck]">Продавцам </b> <br>
Красота и уход <br>
Хобби и творчество <br>
Дача и сад <br>
Книги <br>
Товары для школы и офиса <br>
Спортивные товары <br>
</p>

   <p class="text-balck ml-[1200px] mt-[-360px]">Сотрудничество </p>
           <p class="ml-[1200px] text-[balck]"> 

Новости компании  <br>
Реферальная программа  <br>
Производителям  <br>
Пункт выдачи заказов  <br>
Маркет нанимает<br>
 <br>
 <br>
 <br>
<b class="text-[balck]">Мы в соцсетях </b> <br>
Вконтакте <br>
</p>

      </div>
</template>
