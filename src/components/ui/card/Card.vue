<script setup lang="ts">
    import type { HTMLAttributes } from "vue";
    import { cn } from "@/lib/utils";

    const props = defineProps<{
        class?: HTMLAttributes["class"];
    }>();
</script>

<template>
    <div
        data-slot="card"
        :class="
            cn(
                'bg-card text-card-foreground flex w-full flex-col items-center rounded-lg border py-2 my-1',
                props.class
            )
        ">
        <slot />
    </div>
</template>
