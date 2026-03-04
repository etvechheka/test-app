<template>
    <AppHeader/>
    <div class="banner">
        <img src="~/assets/index-banner-bg.png" alt="">
    </div>
    <div class="py-15 bg-[#140836] bg-[url('~/assets/popular-game-bg.png')] bg-cover bg-center">
        <div class="flex justify-center items-center flex-col max-w-2xl mx-auto">
            <h1 class="text-white font-bold lg:text-5xl md:text-3xl text-2xl text-center mb-2">Popular Game</h1>
            <span class="text-md text-gray-400 text-center">Unparalleled slots to give lovers of the gambling world an exciting gaming experience par excellence</span>
        </div>
        <div class="grid px-2 md:px-[20px] lg:px-[120px] lg:grid-cols-6 md:grid-cols-3 grid-cols-2 gap-4 my-5">
            <div v-for="item in data?.games" :key="item.id">
                <NuxtImg :src="item.image" class="w-full"/>
            </div>
        </div>
    </div>
</template>
<script setup lang="ts">
    import AppHeader from '~/components/AppHeader.vue';
    const { data } = await useFetch('/api/mock');
</script>
<style lang="scss" scoped>

</style>