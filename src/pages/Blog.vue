<script setup lang="ts">
    import BlogTab from "@/components/tabs/BlogTab.vue";
    import { Card } from "@/components/ui/card";

    const blogs = import.meta.glob("/src/pages/blog/*.md");
</script>

<template>
    <div class="flex w-full flex-col items-center">
        <Suspense v-for="(_, path) in blogs" :key="path">
            <BlogTab :source_file="path" />
        </Suspense>
        <Card v-if="Object.keys(blogs).length === 0" class="px-8">
            There are no blogs here just yet. Come back soon!
        </Card>
    </div>
</template>
