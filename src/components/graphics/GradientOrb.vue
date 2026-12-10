<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

type Orb = {
	borderRadius: string
	angle: number
	mid: number
}

const props = withDefaults(defineProps<{
	count?: number
	mobileCount?: number
	compact?: boolean
	interval?: number
}>(), {
	count: 30,
	mobileCount: 6,
	compact: false,
	interval: 2000,
})

// Keep in sync with the mobile breakpoint in the <style> block below.
const mobileQuery = window.matchMedia('(max-width: 750px)')
const isMobile = ref(mobileQuery.matches)
const onBreakpointChange = (e: MediaQueryListEvent) => { isMobile.value = e.matches }

// The compact heading orb always uses `count`; only the hero scales down.
const activeCount = computed(() =>
	props.compact ? props.count : (isMobile.value ? props.mobileCount : props.count)
)

// Transition runs slightly longer than the tick so the next morph begins
// before the previous one has fully settled, which avoids stop-start motion.
const duration = computed(() => Math.round(props.interval * 1.4))

function randomRadius(): string {
	const corners: number = 4
	let property: string = ""
	for (let j = 0; j < corners; j++) {
		property += (Math.random() < 0.5 ? "100" : "0") + "% "
	}
	return property.trim()
}

function createOrbs(): Orb[] {
	return Array.from({ length: activeCount.value }, () => ({
		borderRadius: randomRadius(),
		angle: Math.random() * 360,
		mid: 40 + Math.random() * 20,
	}))
}

// Mutate in place (rather than replacing the array) so each element keeps
// its identity and the browser transitions from its current values.
function evolveOrbs() {
	for (const orb of orbs.value) {
		orb.borderRadius = randomRadius()
		orb.angle += 90 + Math.random() * 180
		orb.mid = 40 + Math.random() * 20
	}
}

const orbs = ref<Orb[]>(createOrbs())
let timer: ReturnType<typeof setInterval> | undefined = undefined

// Rebuild when crossing the breakpoint (rotation, resizing, devtools).
watch(activeCount, () => {
	orbs.value = createOrbs()
})

onMounted(() => {
	mobileQuery.addEventListener('change', onBreakpointChange)
	if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
	timer = setInterval(evolveOrbs, props.interval)
})

onBeforeUnmount(() => {
	clearInterval(timer)
	mobileQuery.removeEventListener('change', onBreakpointChange)
})
</script>

<template>
	<Transition name="orb-animate" appear>
		<div
			class="orb__grid"
			:class="{ 'orb__grid--compact': compact }"
			:style="{ '--orb-duration': duration + 'ms' }"
		>
			<div
				v-for="(orb, i) in orbs"
				:key="i"
				:style="{
					borderRadius: orb.borderRadius,
					'--angle': orb.angle + 'deg',
					'--mid': orb.mid + '%',
				}"
			></div>
		</div>
	</Transition>
</template>

<style scoped>
@property --angle {
	syntax: '<angle>';
	inherits: false;
	initial-value: 0deg;
}
@property --mid {
	syntax: '<percentage>';
	inherits: false;
	initial-value: 50%;
}
.orb__grid {
	--orb-duration: 4200ms;
	--orb-ease: cubic-bezier(0.87, 0, 0.13, 1);
	display: grid;
	position: absolute;
	grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); 
	grid-template-rows: repeat(auto-fill, minmax(200px, 1fr));
	height: 100vh;
	height: 100svh; /* matches the visible viewport on mobile browsers */
	width: 45%;
	top: 0;
	right: 0;
	z-index: -1;
	pointer-events: none;
}
.orb__grid > div {
	display: flex;
	justify-content: center;
	align-items: center;
	height: 100%;
	width: 100%;
	box-sizing: border-box;
	background: linear-gradient(var(--angle), #12c2e9 0%, #c471ed var(--mid), #f64f59 100%);
	transition:
		border-radius var(--orb-duration) var(--orb-ease),
		--angle var(--orb-duration) var(--orb-ease),
		--mid var(--orb-duration) var(--orb-ease);
	will-change: border-radius;
}

/* Small inline version used next to section headings (3 x 2 cells). */
.orb__grid--compact {
	position: relative;
	grid-template-columns: repeat(2, 1fr);
	grid-template-rows: repeat(2, 1fr);
	width: 2.7rem;
	height: 2.7rem;
	top: auto;
	right: auto;
	z-index: 0;
	flex-shrink: 0;
}

.orb-animate-enter-active, .orb-animate-leave-active  {
  transition: all 2s cubic-bezier(0.215, 0.610, 0.355, 1);
}
.orb-animate-enter-from, .orb-animate-leave-to {
  opacity: 0;
  transform: scale(1.1);
}

/* Hero orb on phones: a 3 x 2 cluster of square cells pinned to the bottom
   of the landing section, fading out towards the text. */
@media screen and (max-width: 750px) {
	.orb__grid:not(.orb__grid--compact) {
		--orb-cell: min(33.334vw, 180px, 22vh); /* 22vh keeps it small in landscape */
		width: 100%;
		right: 0;
		grid-template-columns: repeat(3, var(--orb-cell));
		grid-template-rows: repeat(2, var(--orb-cell));
		justify-content: end;  /* hug the right edge, like the desktop layout */
		align-content: end;    /* sit at the bottom of the hero */
		-webkit-mask-image: linear-gradient(to bottom, transparent 0%, #000 55%);
		mask-image: linear-gradient(to bottom, transparent 0%, #000 55%);
	}
}

@media (prefers-reduced-motion: reduce) {
	.orb__grid > div {
		transition: none;
	}
}
</style>