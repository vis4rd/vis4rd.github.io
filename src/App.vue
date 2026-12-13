<script setup lang="ts">
    import NavigationBarSection from "@/components/sections/NavigationBarSection.vue";
    import FooterSection from "@/components/sections/FooterSection.vue";
</script>

<template>
    <div class="flex w-full max-w-[1000px] flex-col">
        <header class="flex w-full justify-center">
            <NavigationBarSection />
        </header>

        <main class="flex w-full justify-center">
            <router-view />
        </main>

        <footer class="flex w-full justify-center pb-4">
            <FooterSection />
        </footer>
    </div>
</template>
