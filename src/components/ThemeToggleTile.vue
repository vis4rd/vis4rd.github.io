<script setup lang="ts">
    import { Icon } from "@iconify/vue";
    import { useColorMode } from "@vueuse/core";
    import { computed } from "vue";
    import { Button } from "@/components/ui/button";

    // Keeps `data-theme` on <html> in sync, persists the choice and follows OS changes in "auto".
    const { store } = useColorMode({ attribute: "data-theme", storageKey: "themeMode" });

    const next = { auto: "dark", dark: "light", light: "auto" } as const;
    const modes = {
        auto: {
            icon: "tabler:device-desktop-spark",
            title: "Theme: System (follows OS). Click to switch to Dark",
        },
        dark: { icon: "tabler:sun", title: "Theme: Dark. Click to switch to Light" },
        light: { icon: "tabler:moon", title: "Theme: Light. Click to switch to System" },
    };
    const current = computed(() => modes[store.value]);
</script>

<!-- Icon search: https://icon-sets.iconify.design/tabler/ -->

<template>
    <Button
        variant="outline"
        size="icon"
        class="size-[45px]"
        :title="current.title"
        :aria-label="current.title"
        @click="store = next[store]">
        <Icon :icon="current.icon" class="size-6" />
    </Button>
</template>
