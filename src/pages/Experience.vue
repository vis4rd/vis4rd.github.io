<script setup lang="ts">
    import ExperienceTab from "@/components/tabs/ExperienceTab.vue";
</script>

<template>
    <div class="flex w-full flex-col items-center">
        <ExperienceTab>
            <template #company>
                <a href="https://www.splunk.com/" target="_blank">Splunk (by Cisco)</a>
            </template>
            <template #job_title>Software Engineer</template>
            <template #date>2026.12 - present</template>
        </ExperienceTab>
        <ExperienceTab
            :languages="['C++20', 'Python 3.14', 'TTCN3']"
            :tools="['CMake', 'Git', 'Jira', 'Gerrit', 'GitLab', 'GDB', 'Docker']">
            <template #company>
                <a href="https://www.nokia.com/networks/" target="_blank">Nokia</a>
            </template>
            <template #job_title>C++ Software Engineer</template>
            <template #date>2023.07 - 2026.11</template>
        </ExperienceTab>
        <ExperienceTab
            :languages="['C++17', 'Python 3.11', 'TTCN3']"
            :tools="['CMake', 'Git', 'Jira', 'Gerrit', 'GitLab', 'GDB', 'Docker']">
            <template #company>
                <a href="https://www.nokia.com/networks/" target="_blank">Nokia</a>
            </template>
            <template #job_title>C++ Working Student</template>
            <template #date>2022.04 - 2023.06</template>
        </ExperienceTab>
        <ExperienceTab
            :languages="['Rust', 'Anchor', 'Go']"
            :tools="['blockchain', 'cryptography', 'dApps', 'web3', 'neural networks']">
            <template #company>
                <a href="https://www.agh.edu.pl/en/" target="_blank">AGH UST</a>
            </template>
            <template #job_title>Master of Science in Applied Computer Science</template>
            <template #date>2019.10 - 2025.09</template>
            <template #description>
                <p>
                    I defended my master thesis at AGH UST in Applied Computer Science. Feel free to
                    check out my journey on
                    <a href="https://github.com/Aleksander-Kluczka-AGH" target="_blank">my GitHub</a
                    >.
                </p>
            </template>
        </ExperienceTab>
    </div>
</template>
