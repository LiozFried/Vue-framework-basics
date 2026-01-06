<template>
    <section class="animal-list">
        <table>
            <thead>
                <tr>
                    <th>Animal Type</th>
                    <th>Count</th>
                    <th>Link</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="animal in animalInfos" :key="animal.type">
                    <td>{{ animal.type }}</td>
                    <td>{{ animal.count }}</td>
                    <td>
                        <a :href="`https://www.google.com/search?q=${animal.type}`" target="_blank">
                            Search {{ animal.type }}
                        </a>
                    </td>
                </tr>
            </tbody>
        </table>
    </section>
</template>

<script>
export default {
    props: {
        animalInfos: {
            type: Array,
            required: true,
        }
    }
}

</script>

<style scoped>
.animal-list {
    padding: 1rem;
}

table {
    width: 100%;
    margin-top: 1rem;
    border-collapse: collapse;
}

th, td {
    border: 1px solid lightgreen;
    padding: 0.3rem;
    padding-right: 0.5rem;
    text-align: left;
}

th {
    background-color: rgb(69, 167, 69);
}

a {
    color: #42b983;
    text-decoration: none;
    font-weight: bold;
}
</style>