<script setup lang="ts">
    import { Card } from "@/components/ui/card";
    import { Separator } from "@/components/ui/separator";
</script>

<template>
    <Card class="px-8">
        <div>
            <h1>Page not found (404).</h1>

            <Separator class="my-2" />
            <div class="flex flex-col items-center">
                <img
                    class="m-4 border-2 border-dotted p-[3px] text-center text-[0.85rem]"
                    src="/assets/ohno-anyway.jpg"
                    alt="Even loading images does not work :(. Here should be 'Oh no! Anyway' image."
                    width="300" />
            </div>
            <Separator class="my-2" />

            <p>
                The page you are looking for does not exist. However, you might find something by
                searching through the <router-link to="/">home page</router-link>.
            </p>
        </div>
    </Card>
</template>
