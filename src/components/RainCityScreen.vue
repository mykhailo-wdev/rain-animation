<template>
    <main>
        <section class="wrapper">
            <div class="rain"></div>
        </section>
    </main>
</template>

<script setup lang="ts">

</script>

<style lang="scss" scoped>
@use '../assets/styles/variables' as *;

@keyframes neon {
    0%, 100% {
        filter: hue-rotate(0);
    }
    50% {
        filter: hue-rotate(360deg);
    }
}

.wrapper {
    position: relative;
    height: 100vh;
    background-image: url('/images/city.jpg');
    background-position: 50% 75%;
    animation: neon 3s linear infinite;
}

.rain {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-image: url('/images/rain.png');
}

</style>