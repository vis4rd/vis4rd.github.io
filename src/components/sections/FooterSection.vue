<script setup lang="ts">
    import { Card } from "@/components/ui/card";

    const commit = __COMMIT_HASH__;
</script>

<template>
    <div class="flex w-full flex-col gap-1">
        <Card class="border-dashed px-8 text-center text-muted-foreground">
            <div>
                Made by <a href="https://github.com/vis4rd" target="_blank">me</a>.
                <br />
                Icons by <a href="https://iconify.design/" target="_blank">Iconify</a>. Fonts by
                <a href="https://fonts.google.com/" target="_blank">Google Fonts</a>.
            </div>
        </Card>
        <a
            v-if="commit"
            :href="`https://github.com/vis4rd/vis4rd.github.io/commit/${commit}`"
            target="_blank"
            class="self-end px-1 font-mono text-xs text-muted-foreground opacity-40 transition-opacity hover:opacity-100"
            title="Version of this page">
            {{ commit }}
        </a>
    </div>
</template>
