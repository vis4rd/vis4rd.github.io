<script setup lang="ts">
    import ProjectTab from "@/components/tabs/ProjectTab.vue";
    import AsyncImage from "@/components/AsyncImage.vue";
</script>

<template>
    <div class="projects">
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
                <Transition name="fade-in-image" mode="out-in">
                    <Suspense>
                        <template #fallback>
                            <p>Loading image...</p>
                        </template>
                        <AsyncImage src="/assets/gif2slack.png" />
                    </Suspense>
                </Transition>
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
                <Transition name="fade-in-image" mode="out-in">
                    <Suspense>
                        <template #fallback>
                            <p>Loading image...</p>
                        </template>
                        <AsyncImage
                            src="https://global.discourse-cdn.com/eveonline/original/3X/6/3/63db795497646f2b913665554a383ae50621fed7.jpeg" />
                    </Suspense>
                </Transition>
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
            <template #libraries>Vite, Google Fonts, Iconify</template>
            <template #content>
                <Transition name="fade-in-image" mode="out-in">
                    <Suspense>
                        <template #fallback>
                            <p>Loading image...</p>
                        </template>
                        <AsyncImage src="/assets/visard.png" />
                    </Suspense>
                </Transition>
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
                <Transition name="fade-in-image" mode="out-in">
                    <Suspense>
                        <template #fallback>
                            <p>Loading image...</p>
                        </template>
                        <AsyncImage src="/assets/monoshot.png" />
                    </Suspense>
                </Transition>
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
                <Transition name="fade-in-image" mode="out-in">
                    <Suspense>
                        <template #fallback>
                            <p>Loading image...</p>
                        </template>
                        <AsyncImage src="/assets/agh-ust.jpg" />
                    </Suspense>
                </Transition>
            </template>
        </ProjectTab>
    </div>
</template>

<style scoped>
    .projects {
        display: flex;
        flex-direction: column;
        align-items: center;

        width: 100%;
        height: 100%;

        margin: 0;
        padding: 0;
    }

    .fade-in-image-enter-active,
    .fade-in-image-leave-active {
        transition: opacity 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    }
    .fade-in-image-enter-from,
    .fade-in-image-leave-to {
        opacity: 0;
    }
    .fade-in-image-enter-to,
    .fade-in-image-leave-from {
        opacity: 1;
    }
</style>
