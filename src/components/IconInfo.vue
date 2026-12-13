<script setup lang="ts">
    import { Icon } from "@iconify/vue";

    defineProps<{ icon: string }>();
</script>

<!-- Icon search: https://icon-sets.iconify.design/tabler/ -->

<template>
    <span class="flex items-start gap-1.5 pr-[0.2rem] pl-[0.1rem]">
        <Icon class="min-w-fit" :icon="icon" :width="22" :height="22" />
        <div class="truncate"><slot>Icon text</slot></div>
    </span>
</template>
