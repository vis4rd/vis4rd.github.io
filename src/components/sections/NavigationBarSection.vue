<script setup lang="ts">
    import { useRoute } from "vue-router";
    import { Card } from "@/components/ui/card";
    import ThemeToggleTile from "@/components/ThemeToggleTile.vue";

    const links = [
        { to: "/home", label: "home/" },
        { to: "/projects", label: "projects/" },
        { to: "/experience", label: "experience/" },
        { to: "/blog", label: "blog/" },
    ];

    const route = useRoute();
</script>

<template>
    <div class="my-1 flex w-full gap-2">
        <Card class="my-0 flex-1">
            <nav class="flex w-full justify-center gap-4 px-2">
                <router-link
                    v-for="link in links"
                    :key="link.to"
                    :to="link.to"
                    exact-active-class="text-link-active! pointer-events-none"
                    :title="route.path === link.to ? 'You are currently here!' : ''">
                    {{ link.label }}
                </router-link>
            </nav>
        </Card>
        <ThemeToggleTile />
    </div>
</template>
