<script setup lang="ts">
defineProps({
    work: {
        type: Object,
        required: true,
    },
})
</script>

<template>
    <article class="work__entry">
        <img v-if="work.logo" class="work__logo" :src="work.logo" :alt="work.company + ' logo'" />
        <p class="work__company">{{ work.company }}</p>
        <h4 class="work__role">{{ work.role }}</h4>
        <p class="work__meta">
            <span>{{ work.period }}</span>
            <span>{{ work.location }}</span>
        </p>
        <p class="work__description">{{ work.description }}</p>
    </article>
</template>

<style scoped>
.work__entry {
    padding-bottom: 5rem;
}
.work__logo {
    display: block;
    height: 48px;
    max-width: 140px;
    object-fit: contain;
    object-position: left center;
    margin-bottom: 1.5rem;
    filter: grayscale(100%);
}
.work__company {
    font-family: var(--font-mono);
    font-size: 0.95rem;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--vt-c-text-dark-2);
    padding: 0;
}
.work__role {
    font-size: 2.4rem;
    font-weight: 500;
    line-height: 1.2;
    padding: 1rem 0;
}
.work__meta {
    display: flex;
    gap: 2rem;
    padding: 0.5rem 0 1.2rem;
}
.work__description {
    max-width: 700px;
    color: var(--vt-c-text-dark-2);
    line-height: 1.7;
    padding-bottom: 0;
}
@media screen and (max-width: 700px) {
    .work__role {
        font-size: 1.8rem;
    }
    .work__logo {
        height: 40px;
        margin-bottom: 1.2rem;
    }
    .work__entry {
        padding-bottom: 3.5rem;
    }
}
</style>