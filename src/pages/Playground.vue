<script setup lang="ts">
    import { Icon } from "@iconify/vue";
    import { Button } from "@/components/ui/button";
    import { Card } from "@/components/ui/card";
</script>

<template>
    <Card class="px-8">
        <h1>Playground :)</h1>
        Header part Main part
        <mark>Marked text</mark>
        <em>Em text</em>
        <strong>Strong text</strong>
        <sub>Subscripted text</sub>
        <sup>Superscripted text</sup>
        <s>S text</s>
        <output>Output text</output>
        <meter min="0" max="10" value="6" />
        <kbd>Keyboard key</kbd>
        <dialog>Oof</dialog>
        <aside>Aside content</aside>
        <Button variant="outline" size="icon" class="size-auto p-2">
            <Icon icon="tabler:home" class="size-6" />
        </Button>
    </Card>
</template>
