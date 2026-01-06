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

<style></style>