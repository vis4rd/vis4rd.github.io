<script setup lang="ts">
    import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar";
    import { Card } from "@/components/ui/card";
</script>

<template>
    <Card class="flex-row gap-8 border-0 p-0">
        <Avatar
            class="box-content size-[200px] rounded-lg border-2 border-l border-dotted p-[3px] [border-bottom-style:solid] [border-left-style:solid]"
            title="This is my profile picture!">
            <AvatarImage
                src="https://avatars.githubusercontent.com/u/67486508?v=4"
                alt="Where is my profile pic? >:(" />
            <AvatarFallback class="rounded-none bg-transparent text-center text-[0.85rem]">
                Loading profile picture...
            </AvatarFallback>
        </Avatar>
        <div
            class="w-3/5 self-center py-2 [&>p]:my-[0.7rem] [&>p]:text-justify [&>p:last-child]:mb-0">
            <h1 class="m-0 inline text-[larger]">Hi, I'm visard!</h1>

            <p>
                I somewhat know my way around OpenGL, web development and blockchain. Outside of
                technical stuff I play football, swim and tinker with my homelab.
            </p>

            <p>Here I share my projects and (one day) blog posts. Enjoy!</p>
        </div>
    </Card>
</template>
