<script setup lang="ts">
    import { Icon } from "@iconify/vue";
    import AboutMeSection from "@/components/sections/AboutMeSection.vue";
    import { Button } from "@/components/ui/button";
    import { Card } from "@/components/ui/card";

    const socials = [
        {
            icon: "tabler:brand-github",
            href: "https://github.com/vis4rd",
            title: "My GitHub profile",
        },
        {
            icon: "tabler:brand-linkedin",
            href: "https://www.linkedin.com/in/aleksander-kluczka/?locale=en_US",
            title: "My Linked-In profile",
        },
        {
            icon: "tabler:mail",
            href: "mailto:aleksanderkluczka@proton.me",
            title: "Send me an e-mail",
        },
    ];
</script>

<!-- Icon search: https://icon-sets.iconify.design/tabler/ -->

<template>
    <div class="flex w-full flex-col items-center">
        <AboutMeSection />
        <div class="my-1 flex w-full gap-2">
            <Card class="my-0 w-auto px-2">My socials:</Card>
            <Button
                v-for="social in socials"
                :key="social.href"
                as="a"
                variant="outline"
                size="icon"
                class="size-[45px]"
                :href="social.href"
                :title="social.title"
                target="_blank">
                <Icon :icon="social.icon" class="size-6" />
            </Button>
        </div>
    </div>
</template>
