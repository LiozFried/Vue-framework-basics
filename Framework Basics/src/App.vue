<script>
import AnimalList from './cmps/AnimalList.vue'

export default {
    components: {
        AnimalList
    },

    data() {
        return {
            animals: [
                { type: 'Malayan Tiger', count: 787 },
                { type: 'Mountain Gorilla', count: 212 },
                { type: 'Fin Whale', count: 28 },
            ]
        }
    }
}
</script>

<template>
    <main>
        <AnimalList :animal-infos="animals" />
    </main>
</template>

<style>
main {
    font-family: sans-serif;
    max-width: 800px;
    margin: 0 auto;
    padding: 2rem;
}
</style>
