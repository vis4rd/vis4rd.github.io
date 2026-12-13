<script setup lang="ts">
    import { Card } from "@/components/ui/card";
    import matter from "gray-matter";
    import type { MarkdownFrontmatter } from "../../types/MarkdownFrontmatter.ts";

    const props = defineProps({
        source_file: {
            type: String,
            required: true,
        },
    });

    function getSourceFilePathByEnvironment(): string {
        if (import.meta.env.DEV) {
            // Running in development server
            return props.source_file;
        } else if (import.meta.env.PROD) {
            // Running in production build
            return `/assets/${props.source_file.slice(11)}`;
        } else {
            return props.source_file;
        }
    }

    const source_file: string = getSourceFilePathByEnvironment();

    async function get_blog_frontmatter(): Promise<MarkdownFrontmatter> {
        try {
            const response = await fetch(source_file, {
                mode: "same-origin",
            });
            const raw_data = await response.text();
            const data = matter(raw_data).data;
            return data as MarkdownFrontmatter;
        } catch (error) {
            console.error(error);
            return {} as MarkdownFrontmatter;
        }
    }

    const blog_frontmatter = await get_blog_frontmatter();
</script>

<template>
    <Card class="p-0">
        <router-link
            class="flex w-full flex-col items-center text-base [&_h1,&_h2,&_h3]:m-0"
            :to="props.source_file.slice(10, -3)">
            <img
                class="max-h-[200px] w-full rounded-t-lg border-b object-cover"
                :src="blog_frontmatter.thumbnail" />
            <div class="flex w-full justify-between">
                <div class="px-8 pt-2 pb-4">
                    <h1>{{ blog_frontmatter.title }}</h1>
                    <h3>{{ blog_frontmatter.subtitle }}</h3>
                </div>
                <div class="self-stretch px-8 pt-2 pb-4">
                    <h2>{{ blog_frontmatter.date }}</h2>
                </div>
            </div>
        </router-link>
    </Card>
</template>
