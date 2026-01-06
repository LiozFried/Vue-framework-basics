<script>
import AnimalList from './cmps/AnimalList.vue'
import SeasonClock from './cmps/SeasonClock.vue'

export default {
    components: {
        AnimalList,
        SeasonClock
    },

    data() {
        return {
            selectedCmp: 'animals',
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
        <nav class="tabs">
            <button :class="{ active: selectedCmp === 'animals' }" @click="selectedCmp = 'animals'">
                Animal List
            </button>
            <button :class="{ active: selectedCmp === 'clock' }" @click="selectedCmp = 'clock'">
                Season Clock
            </button>
        </nav>

        <hr />

        <AnimalList v-if="selectedCmp === 'animals'" :animal-infos="animals" />
        <SeasonClock v-else-if="selectedCmp === 'clock'" />
    </main>
</template>

<style>
main {
    font-family: sans-serif;
    max-width: 800px;
    margin: 0 auto;
    padding: 2rem;
}

.tabs {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
}

button {
    padding: 10px 20px;
    cursor: pointer;
}

button.active {
    background-color: #3da375;
    color: white;
    border: none;
}
</style>
