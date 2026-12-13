<script setup lang="ts">
    import IconInfo from "@/components/IconInfo.vue";
    import { Card, CardContent, CardTitle } from "@/components/ui/card";
</script>

<template>
    <Card class="flex-row p-0 text-base">
        <div class="w-full flex-[0.5] overflow-x-hidden py-2 pl-8">
            <CardTitle class="m-0 truncate text-[2em] leading-normal font-bold text-heading">
                <slot name="title">Title</slot>
            </CardTitle>
            <IconInfo icon="tabler:calendar">
                <slot name="date">Date</slot>
            </IconInfo>
            <IconInfo icon="tabler:link">
                <slot name="href">Link to repository</slot>
            </IconInfo>
            <IconInfo icon="tabler:code">
                <slot name="languages">Languages</slot>
            </IconInfo>
            <IconInfo icon="tabler:tools">
                <slot name="libraries">Libraries</slot>
            </IconInfo>
        </div>
        <CardContent class="content flex w-full flex-[0.5] items-center justify-center px-0">
            <slot name="content"></slot>
        </CardContent>
    </Card>
</template>

<style scoped>
    /* Text-only content (no image avatar) */
    .content:not(:has([data-slot="avatar"])) {
        text-align: justify;
        text-justify: distribute;

        padding-right: 2rem;
        padding-left: 1rem;
    }

    @media (max-width: 960px) {
        .content:not(:has([data-slot="avatar"])) {
            text-justify: auto;
        }
    }
</style>
