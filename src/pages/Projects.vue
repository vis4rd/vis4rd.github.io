<script setup lang="ts">
    import ProjectTab from "@/components/tabs/ProjectTab.vue";
    import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar";
</script>

<template>
    <div class="flex w-full flex-col items-center">
        <ProjectTab>
            <template #title>gif2slack</template>
            <template #date>2026</template>
            <template #href>
                <a href="https://github.com/vis4rd/gif2slack" target="_blank"
                    >https://github.com/vis4rd/gif2slack</a
                >
            </template>
            <template #languages>Vue3, Typescript</template>
            <template #libraries>(vibe coded)</template>
            <template #content>
                <Avatar class="h-40 w-full rounded-none rounded-r-lg">
                    <AvatarImage
                        class="animate-in object-cover duration-300 fade-in"
                        src="/assets/gif2slack.png" />
                    <AvatarFallback class="rounded-none bg-transparent"
                        >Loading image...</AvatarFallback
                    >
                </Avatar>
            </template>
        </ProjectTab>

        <ProjectTab>
            <template #title>Homelab</template>
            <template #date>2026 - now</template>
            <template #href>
                <a href="https://github.com/vis4rd/homelab" target="_blank"
                    >https://github.com/vis4rd/homelab</a
                >
            </template>
            <template #languages>Dockefiles</template>
            <template #libraries>Reverse Proxy, local DNS</template>
            <template #content>
                <Avatar class="h-40 w-full rounded-none rounded-r-lg">
                    <AvatarImage
                        class="animate-in object-cover duration-300 fade-in"
                        src="https://global.discourse-cdn.com/eveonline/original/3X/6/3/63db795497646f2b913665554a383ae50621fed7.jpeg" />
                    <AvatarFallback class="rounded-none bg-transparent"
                        >Loading image...</AvatarFallback
                    >
                </Avatar>
            </template>
        </ProjectTab>

        <ProjectTab>
            <template #title>This website</template>
            <template #date>2023</template>
            <template #href>
                <a href="https://github.com/vis4rd/vis4rd.github.io" target="_blank"
                    >https://github.com/vis4rd/vis4rd.github.io</a
                >
            </template>
            <template #languages>Vue3</template>
            <template #libraries>Vite, Tailwind, shadcn-vue, Google Fonts, Iconify</template>
            <template #content>
                <Avatar class="h-40 w-full rounded-none rounded-r-lg">
                    <AvatarImage
                        class="animate-in object-cover duration-300 fade-in"
                        src="/assets/visard.png" />
                    <AvatarFallback class="rounded-none bg-transparent"
                        >Loading image...</AvatarFallback
                    >
                </Avatar>
            </template>
        </ProjectTab>

        <ProjectTab>
            <template #title>Pydocstyle Gitlab CQ report</template>
            <template #date>2023</template>
            <template #href>
                <a href="https://github.com/vis4rd/pydocstyle-gitlab-code-quality" target="_blank">
                    https://github.com/vis4rd/pydocstyle-gitlab-code-quality
                </a>
            </template>
            <template #languages>Python 3.7-3.12</template>
            <template #libraries>Black, isort, mypy, pylint, pydocstyle</template>
            <template #content>
                It is a simple script which converts default pydocstyle output into Gitlab Code
                Quality report. This report displays all errors and warnings in Gitlab UI, in
                example after Merge Request pipeline is finished.
            </template>
        </ProjectTab>

        <ProjectTab>
            <template #title>Monoshot game</template>
            <template #date>2022</template>
            <template #href>
                <a href="https://github.com/vis4rd/monoshot/tree/dev" target="_blank"
                    >https://github.com/vis4rd/monoshot/tree/dev</a
                >
            </template>
            <template #languages>C++, GLSL, CMake</template>
            <template #libraries>OpenGL, GLFW, ImGui, EnTT</template>
            <template #content>
                <Avatar class="h-40 w-full rounded-none rounded-r-lg">
                    <AvatarImage
                        class="animate-in object-cover duration-300 fade-in"
                        src="/assets/monoshot.png" />
                    <AvatarFallback class="rounded-none bg-transparent"
                        >Loading image...</AvatarFallback
                    >
                </Avatar>
            </template>
        </ProjectTab>

        <ProjectTab>
            <template #title>University labs and projects</template>
            <template #date>2019 - 2025</template>
            <template #href>
                <a
                    href="https://github.com/orgs/Aleksander-Kluczka-AGH/repositories"
                    target="_blank"
                    >My GitHub organization</a
                >
            </template>
            <template #languages>12+ programming languages</template>
            <template #libraries>20+ libraries and frameworks</template>
            <template #content>
                <Avatar class="h-40 w-full rounded-none rounded-r-lg">
                    <AvatarImage
                        class="animate-in object-cover duration-300 fade-in"
                        src="/assets/agh-ust.jpg" />
                    <AvatarFallback class="rounded-none bg-transparent"
                        >Loading image...</AvatarFallback
                    >
                </Avatar>
            </template>
        </ProjectTab>
    </div>
</template>
