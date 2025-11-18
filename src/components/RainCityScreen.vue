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

.wrapper {
    position: relative;
    height: 100vh;
    background-image: url('/images/city.jpg');
    background-position: 50% 75%;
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