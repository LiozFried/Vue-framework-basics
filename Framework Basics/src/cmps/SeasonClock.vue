<template>
    <section class="season-clock" :class="{ dark: isDark }" @click="toggleDark">
        <h2>{{ seasonName }}</h2>
        <img :src="seasonImg" alt="season icon">

        <div class="clock-details">
            <p>{{ monthName }}, {{ dayName }}</p>
            <p class="time">{{ time }}</p>
        </div>

        <p class="hint">Click anywhere to toggle Dark Mode</p>
    </section>
</template>

<script>
export default {
    data() {
        return {
            isDark: false,
            now: new Date(),
            intervalId: null
        }
    },
    created() {
        this.intervalId = setInterval(() => {
            this.now = new Date()
            console.log('Clock started')
        }, 1000)
    },
    unmounted() {
        clearInterval(this.intervalId)
        console.log('Clock stopped')
    },
    methods: {
        toggleDark() {
            this.isDark = !this.isDark
        }
    },
    computed: {
        monthName() {
            return this.now.toLocaleString('en-US', { month: 'long' })
        },
        dayName() {
            return this.now.toLocaleString('en-US', { weekday: 'long' })
        },
        time() {
            return this.now.toLocaleTimeString('en-US')
        },
        seasonName() {
            const month = this.now.getMonth()
            if (month >= 2 && month <= 4) return 'Spring'
            if (month >= 5 && month <= 7) return 'Summer'
            if (month >= 8 && month <= 10) return 'Autumn'
            return 'Winter'
        },
        seasonImg() {
            const season = this.seasonName.toLowerCase()
            return `/season-imgs/${season}.png`
        }
    }
}
</script>

<style scoped>
.season-clock {
    padding: 2rem;
    text-align: center;
    border-radius: 12px;
    cursor: pointer;
    background-color: #ad8d8d;
    transition: 0.3s;
    user-select: none;
}

.season-clock.dark {
    background-color: #2c3e50;
    color: white;
}

.time {
    font-family: monospace;
    font-size: 2rem;
    font-weight: bold;
}

.hint {
    font-size: 0.8rem;
    opacity: 0.6;
}
</style>