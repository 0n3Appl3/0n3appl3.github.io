<script setup lang="ts">
defineProps({
    education: {
        type: Object,
        required: true,
    },
})
</script>

<template>
    <article class="education__entry">
        <p class="education__school">{{ education.school }}</p>
        <h4 class="education__degree">{{ education.degree }}</h4>
        <p class="education__period">{{ education.period }}</p>
        <p v-if="education.note" class="education__note">{{ education.note }}</p>
    </article>
</template>

<style scoped>
.education__entry {
    padding-bottom: 2.5rem;
}
.education__school {
    font-family: var(--font-mono);
    font-size: 0.9rem;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--vt-c-text-dark-2);
    padding: 0;
}
.education__degree {
    font-size: 1.6rem;
    font-weight: 500;
    line-height: 1.3;
    padding: 0.6rem 0;
}
.education__period {
    padding: 0 0 0.8rem;
}
.education__note {
    max-width: 700px;
    color: var(--vt-c-text-dark-2);
    line-height: 1.7;
    padding-bottom: 0;
}
@media screen and (max-width: 700px) {
    .education__degree {
        font-size: 1.3rem;
    }
}
</style>