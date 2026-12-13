<script setup lang="ts">
    import IconInfo from "@/components/IconInfo.vue";
    import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

    const placeholder = "Remove template tag if you want to remove the whole line with icon.";
</script>

<template>
    <Card class="px-8 text-base">
        <CardHeader class="block w-full px-0">
            <CardTitle class="m-0 text-[2em] leading-normal font-bold text-heading">
                <slot name="job_title">Job title</slot>
            </CardTitle>
        </CardHeader>
        <CardContent class="flex w-full px-0">
            <div class="w-fit min-w-2/5">
                <IconInfo icon="tabler:building" v-if="!!$slots.company">
                    <slot name="company">Company</slot>
                </IconInfo>
                <IconInfo icon="tabler:calendar" v-if="!!$slots.date">
                    <slot name="date">
                        <span class="text-red-600">{{ placeholder }}</span>
                    </slot>
                </IconInfo>
                <IconInfo icon="tabler:code" v-if="!!$slots.languages">
                    <slot name="languages">
                        <span class="text-red-600">{{ placeholder }}</span>
                    </slot>
                </IconInfo>
                <IconInfo icon="tabler:books" v-if="!!$slots.libraries">
                    <slot name="libraries">
                        <span class="text-red-600">{{ placeholder }}</span>
                    </slot>
                </IconInfo>
                <IconInfo icon="tabler:tool" v-if="!!$slots.tools">
                    <slot name="tools">
                        <span class="text-red-600">{{ placeholder }}</span>
                    </slot>
                </IconInfo>
            </div>

            <div class="w-full pl-4">
                <slot name="description"></slot>
            </div>
        </CardContent>
    </Card>
</template>
