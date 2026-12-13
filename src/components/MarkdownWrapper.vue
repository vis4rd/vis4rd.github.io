<script setup lang="ts">
    import { Button } from "@/components/ui/button";
    import { Card } from "@/components/ui/card";
    import "highlight.js/styles/github-dark.css";
    import type { MarkdownFrontmatter } from "../types/MarkdownFrontmatter";

    const props = defineProps<{
        frontmatter: MarkdownFrontmatter;
    }>();

    function backToTop() {
        window.scrollTo({ top: 0, behavior: "smooth" });
    }
</script>

<template>
    <link
        rel="stylesheet"
        href="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.11.1/katex.min.css" />
    <div class="flex w-full flex-col items-center">
        <Card class="px-8">
            <div class="w-full">
                <h1>{{ props.frontmatter.title }}</h1>
                <h3>{{ props.frontmatter.date }}</h3>
            </div>
        </Card>
        <Card class="px-8">
            <slot></slot>
        </Card>
        <div
            class="my-4 flex w-[70%] max-w-[960px] flex-row-reverse items-center justify-start gap-4">
            <Button
                variant="outline"
                class="h-auto p-4 text-base font-normal text-link hover:bg-transparent hover:text-link-hover"
                title="Scroll to the top of this page."
                @click="backToTop">
                Back to top
            </Button>
            <Button
                as-child
                variant="outline"
                class="h-auto p-4 text-base font-normal text-link hover:bg-transparent hover:text-link-hover">
                <router-link to="/blog" title="Get back to all blog articles.">
                    Back to blog list
                </router-link>
            </Button>
        </div>
    </div>
</template>

<style scoped>
    :slotted(.markdown-body) {
        width: 100%;
    }

    h1,
    h2,
    h3,
    h4,
    h5,
    h6,
    :slotted(h1),
    :slotted(h2),
    :slotted(h3),
    :slotted(h4),
    :slotted(h5),
    :slotted(h6) {
        margin: 0;
        padding: 0;
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
    }

    /* CODE HIGHLIGHTING */
    :slotted(code.hljs) {
        /* code blocks */
        font-size: 1rem;

        border-style: solid;
        border-width: 1px;
        border-radius: var(--radius);
        border-color: var(--border);
    }

    :slotted(code:not(.hljs)) {
        /* inline code */
        color: var(--code);
        font-family: consolas, monospace;
    }

    :slotted(code:not(.hljs)),
    :slotted(h1 code),
    :slotted(h2 code),
    :slotted(h3 code),
    :slotted(h4 code),
    :slotted(h5 code),
    :slotted(h6 code) {
        /* adjust code font size in headers and inline code */
        font-size: 0.9em;
    }

    /* HEADER LINKS */
    :slotted(.header_anchor) {
        color: var(--heading);
    }

    :slotted(.header_anchor:hover) {
        text-decoration: underline;
    }

    :slotted(.header_anchor:hover::after) {
        content: " (#)";
        font-size: calc(max(0.4em, 0.8rem));
        color: var(--link);
    }

    /* TABLES */
    :slotted(table) {
        border-collapse: separate; /* preflight sets collapse, which breaks rounded corners */
        border-spacing: 0; /* remove space between cells (workaround for border-collapse) */
        text-align: center;

        margin: 1rem;
        margin-left: 0;
        margin-right: 0;
    }

    :slotted(th) {
        /* header row cells */
        border-style: solid;
        border-width: 1px;
        border-color: var(--border);
        border-bottom: none;
        padding: 10px;
    }

    :slotted(th:first-child) {
        /* top left cell */
        border-top-left-radius: 6px;
    }

    :slotted(th:last-child) {
        /* top right cell */
        border-top-right-radius: 6px;
    }

    :slotted(th:not(:first-child)) {
        /* header row cells starting from the second one */
        border-left: none;
    }

    :slotted(td) {
        /* regular row cells */
        border-style: solid;
        border-width: 1px;
        border-color: var(--border);
        padding: 5px;
    }

    :slotted(td:not(:first-child)) {
        /* regular row cells starting from the second one */
        border-left: none;
    }

    :slotted(tr:not(:last-child) td) {
        /* regular row cells not in the last row */
        border-bottom: none;
    }

    :slotted(tr:last-child td:first-child) {
        /* bottom left cell */
        border-bottom-left-radius: 6px;
    }

    :slotted(tr:last-child td:last-child) {
        /* bottom right cell */
        border-bottom-right-radius: 6px;
    }

    /* BLOCK QUOTES */
    :slotted(blockquote) {
        border-radius: var(--radius);

        border-left-style: solid;
        border-left-width: 4px;
        border-left-color: var(--border);

        padding: 0.5rem;
        margin: 0;
        margin-top: 0.4rem;
        margin-bottom: 0.4rem;
        background-color: var(--blockquote);
    }

    :slotted(blockquote p) {
        /* paragraph inside blockquote */
        margin-top: 1rem;
        margin-bottom: 1rem;
    }

    :slotted(blockquote p:first-child) {
        /* first paragraph inside blockquote */
        margin-top: 0;
    }

    :slotted(blockquote p:last-child),
    :slotted(blockquote :not(p):last-child) {
        /* last paragraph inside blockquote */
        /* last element inside blockquote that is not a paragraph */
        margin-bottom: 0;
    }

    :slotted(blockquote p:has(+ :not(p))) {
        /* paragraph (inside blockquote) which next sibling is not a paragraph */
        margin-top: 0;
        margin-bottom: 0;
    }

    /* TASK LIST */
    :slotted(ul.contains-task-list) {
        list-style-type: none;
        padding: 0;
    }

    :slotted(ul.contains-task-list ul.contains-task-list) {
        margin-left: 1.5rem;
    }

    :slotted(input[type="checkbox"].task-list-item-checkbox) {
        display: none;
    }

    :slotted(li.task-list-item) {
        display: grid;
        grid-template-columns: 1.5rem max-content;
        margin: 0;
        padding: 0;
        align-items: center;
    }

    :slotted(li.task-list-item::before) {
        content: "";
        width: 1.15rem;
        height: 1.15rem;

        -moz-box-sizing: border-box;
        -webkit-box-sizing: border-box;
        box-sizing: border-box;

        border-style: solid;
        border-width: 1px;
        border-color: var(--border);
        border-radius: 4px;
    }

    :slotted(
        li.task-list-item:has(input[type="checkbox"].task-list-item-checkbox:checked)::before
    ) {
        display: flex;
        align-items: center;
        justify-content: center;

        padding-top: 4px;
        content: "✔";
        color: var(--background);
        border-color: var(--border);
        background-color: var(--border);
    }
</style>
