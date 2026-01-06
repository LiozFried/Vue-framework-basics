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
        <AnimalList :animalInfos="animals" />
    </main>
</template>

<style></style>
