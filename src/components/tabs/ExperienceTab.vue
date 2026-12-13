<script setup lang="ts">
    import { Icon } from "@iconify/vue";
    import { Badge } from "@/components/ui/badge";
    import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

    defineProps<{
        languages?: string[];
        tools?: string[];
    }>();
</script>

<!-- Icon search: https://icon-sets.iconify.design/tabler/ -->

<template>
    <!-- Timeline entry: every entry except the first draws a connector up to the previous one -->
    <div class="group/entry relative w-full first:mt-1 last:mb-1 not-first:mt-6">
        <span
            class="absolute -top-6 left-[15%] h-6 w-0 border-l border-border group-first/entry:hidden"
            aria-hidden="true" />
        <Card class="my-0 items-stretch gap-2 px-6 text-base">
            <CardHeader class="block px-0">
                <CardTitle class="m-0 text-[1.6em] leading-normal font-bold text-heading">
                    <slot name="job_title">Job title</slot>
                </CardTitle>
                <div class="flex flex-wrap gap-x-5 text-muted-foreground">
                    <span v-if="!!$slots.company" class="flex items-center gap-1.5">
                        <Icon icon="tabler:building" :width="20" :height="20" />
                        <slot name="company" />
                    </span>
                    <span v-if="!!$slots.date" class="flex items-center gap-1.5">
                        <Icon icon="tabler:calendar" :width="20" :height="20" />
                        <slot name="date" />
                    </span>
                </div>
            </CardHeader>
            <CardContent
                v-if="languages?.length || tools?.length || !!$slots.description"
                class="flex flex-col gap-2 px-0">
                <div v-if="languages?.length" class="flex flex-wrap gap-1.5">
                    <Badge v-for="item in languages" :key="item" variant="outline" class="text-sm">
                        {{ item }}
                    </Badge>
                </div>
                <div v-if="tools?.length" class="flex flex-wrap gap-1.5">
                    <Badge
                        v-for="item in tools"
                        :key="item"
                        variant="secondary"
                        class="text-sm text-foreground">
                        {{ item }}
                    </Badge>
                </div>
                <div v-if="!!$slots.description" class="[&_p]:m-0 [&_p]:mt-1">
                    <slot name="description"></slot>
                </div>
            </CardContent>
        </Card>
    </div>
</template>
