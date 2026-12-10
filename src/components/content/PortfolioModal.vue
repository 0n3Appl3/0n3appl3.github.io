<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import PortfolioTag from './PortfolioTag.vue';
defineProps({
    project: {
        type: Object,
        required: true,
    },
})

const emit = defineEmits(['close'])

const dialog = ref<HTMLElement | null>(null)
const closeButton = ref<HTMLButtonElement | null>(null)

let previouslyFocused: HTMLElement | null = null
let previousOverflow = ''
let previousPaddingRight = ''

const openLink = (link: string) => {
    window.open(link, '_blank', 'noopener')
}

// Close on Escape and keep keyboard focus inside the dialog.
const onKeydown = (event: KeyboardEvent) => {
    if (event.key === 'Escape') {
        emit('close')
        return
    }
    if (event.key !== 'Tab' || !dialog.value) return

    const focusable = dialog.value.querySelectorAll<HTMLElement>(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    )
    if (focusable.length === 0) return

    const first = focusable[0]
    const last = focusable[focusable.length - 1]
    if (event.shiftKey && document.activeElement === first) {
        event.preventDefault()
        last.focus()
    } else if (!event.shiftKey && document.activeElement === last) {
        event.preventDefault()
        first.focus()
    }
}

onMounted(() => {
    previouslyFocused = document.activeElement as HTMLElement | null

    // Lock page scroll behind the modal without the page shifting sideways.
    const scrollbarWidth = window.innerWidth - document.documentElement.clientWidth
    previousOverflow = document.body.style.overflow
    previousPaddingRight = document.body.style.paddingRight
    document.body.style.overflow = 'hidden'
    if (scrollbarWidth > 0) {
        document.body.style.paddingRight = scrollbarWidth + 'px'
    }

    document.addEventListener('keydown', onKeydown)
    closeButton.value?.focus()
})

onBeforeUnmount(() => {
    document.removeEventListener('keydown', onKeydown)
    document.body.style.overflow = previousOverflow
    document.body.style.paddingRight = previousPaddingRight
    previouslyFocused?.focus?.()
})
</script>

<template>
    <div class="modal" @click.self="emit('close')">
        <div
            ref="dialog"
            class="modal__content"
            role="dialog"
            aria-modal="true"
            aria-labelledby="modal-title"
            tabindex="-1"
        >
            <button ref="closeButton" class="modal__close-button" type="button" @click="emit('close')">
                Close <i class="bi bi-x-lg"></i>
            </button>

            <div class="modal__media">
                <img :src="project.thumbnail" :alt="project.title" />
            </div>
            <div class="modal__scroll">
                <div class="modal__body">
                    <h2 id="modal-title" class="modal__title">{{ project.title }}</h2>
                    <div class="modal__tags">
                        <PortfolioTag v-for="tool in project.tools" :tag="tool" />
                    </div>
                    <p>{{ project.description }}</p>
                    <div class="modal__actions" v-if="project.link || project.video">
                        <button type="button" v-if="project.link" @click="openLink(project.link)">
                            View Project <i class="bi bi-arrow-up-right"></i>
                        </button>
                        <button type="button" v-if="project.video" @click="openLink(project.video)">
                            Watch Demo <i class="bi bi-play-circle"></i>
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
/* Overlay: centred card on desktop, bottom sheet on mobile. */
.modal {
    position: fixed;
    inset: 0;
    z-index: 999;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1.5rem;
    background-color: rgba(0, 0, 0, 0.7);
    backdrop-filter: blur(4px);
    -webkit-backdrop-filter: blur(4px);
    overscroll-behavior: contain;
}
.modal__content {
    position: relative;
    display: flex;
    flex-direction: column;
    width: 100%;
    max-width: 800px;
    max-height: 90vh;
    max-height: min(90dvh, 880px);
    background-color: var(--color-background);
    border: 1px solid var(--color-border);
    border-radius: 1rem;
    overflow: hidden;
    outline: none;
}
/* Only the inside of the card scrolls, so the close button never moves. */
.modal__scroll {
    flex: 1 1 auto;
    min-height: 0;
    overflow-y: auto;
    overscroll-behavior: contain;
    -webkit-overflow-scrolling: touch;
    scrollbar-width: thin;
    scrollbar-color: var(--vt-c-divider-dark-1) transparent;
}
/* The image sits above the scroll area so a desktop scrollbar never cuts it short. */
.modal__media {
    position: relative;
    flex: 0 0 auto;
    width: 100%;
    aspect-ratio: 16 / 9;
    max-height: 40vh;
    overflow: hidden;
    background-color: var(--color-background-soft);
}
.modal__media::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(to bottom, transparent 60%, var(--color-background) 100%);
    pointer-events: none;
}
.modal__media img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
}
.modal__body {
    padding: 0.5rem 2rem 2rem;
}
.modal__title {
    font-size: 2rem;
    font-weight: 500;
    line-height: 1.2;
}
.modal__body p {
    padding-top: 1.5rem;
}
.modal__tags {
    padding-top: 1.2rem;
}
.modal__actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    padding-top: 2rem;
}

/* Close button stays pinned top-right over the image. */
.modal__close-button {
    position: absolute;
    top: 1rem;
    right: 1rem;
    z-index: 2;
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.45rem 1rem;
    border: none;
    border-radius: 2rem;
    background-color: var(--color-close-modal-button);
    color: #eee;
    font-size: 0.8rem;
    font-weight: bold;
    cursor: pointer;
    transition: transform 0.15s ease-in-out, filter 0.15s ease-in-out;
}
.modal__close-button:hover {
    filter: brightness(1.15);
}
.modal__close-button:active {
    transform: scale(0.92);
}

.modal__actions button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.4rem;
    font-size: 0.9rem;
    padding: 0.6rem 1.3rem;
    border-radius: 0.5rem;
    border: 2px solid var(--color-text);
    background-color: var(--color-text);
    color: var(--color-background);
    cursor: pointer;
    transition: all 0.15s ease-in-out;
}
.modal__actions button:active {
    scale: 0.95;
}
.modal__actions button i {
    font-size: 0.8rem;
}
@media (hover: hover) and (pointer: fine) {
    .modal__actions button:hover {
        background-color: var(--color-background);
        color: var(--color-text);
    }
}

button:focus-visible {
    outline: 2px solid #12c2e9;
    outline-offset: 3px;
}

/* Tablet */
@media screen and (max-width: 900px) {
    .modal__body {
        padding: 0.5rem 1.5rem 1.5rem;
    }
}

/* Phone: bottom sheet, full width, safe-area aware. */
@media screen and (max-width: 600px) {
    .modal {
        align-items: flex-end;
        padding: 0;
    }
    .modal__content {
        max-width: 100%;
        max-height: 92vh;
        max-height: 92dvh;
        border-radius: 1rem 1rem 0 0;
        border-bottom: none;
    }
    .modal__media {
        max-height: 28vh;
        max-height: 28dvh;
    }
    .modal__close-button {
        top: 0.75rem;
        right: 0.75rem;
        padding: 0.55rem 1rem;
    }
    .modal__title {
        font-size: 1.6rem;
    }
    .modal__body {
        padding: 0.25rem 1.25rem calc(1.5rem + env(safe-area-inset-bottom, 0px));
    }
    .modal__body p {
        padding-top: 1.2rem;
    }
    .modal__actions {
        flex-direction: column;
        padding-top: 1.5rem;
    }
    .modal__actions button {
        width: 100%;
        padding: 0.8rem 1.3rem;
        font-size: 1rem;
    }
}

/* Short landscape screens: shrink the image so the text gets the space. */
@media screen and (max-height: 500px) {
    .modal {
        padding: 0.75rem;
    }
    .modal__content {
        max-height: 100%;
        border-radius: 0.75rem;
    }
    .modal__media {
        aspect-ratio: auto;
        height: 30vh;
    }
}

@media (prefers-reduced-motion: reduce) {
    .modal__close-button,
    .modal__actions button {
        transition: none;
    }
}
</style>