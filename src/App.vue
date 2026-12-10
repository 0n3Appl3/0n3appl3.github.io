<script setup lang="ts">
import { ref } from 'vue'
import NameTitle from './components/NameTitle.vue'
import NameDomain from './components/NameDomain.vue'
import ScrollToTop from './components/functionality/ScrollToTop.vue'
import GradientOrb from './components/graphics/GradientOrb.vue'
import PageCard from './components/content/PageCard.vue';
import PageContent from './components/content/PageContent.vue';
import PortfolioPreview from './components/content/PortfolioPreview.vue';
import PortfolioModal from './components/content/PortfolioModal.vue'
import ButtonLink from './components/functionality/ButtonLink.vue';
import WorkEntry from './components/content/WorkEntry.vue';
import ImageStack from './components/content/ImageStack.vue';
import SectionHeading from './components/content/SectionHeading.vue'
import EducationEntry from './components/content/EducationEntry.vue'

const clickedProject = ref({
	title: String,
	summary: String,
	description: String,
	tools: Array<String>,
	thumbnail: String,
	link: String,
	video: String,
})
const workList = ref([
	{
		company: 'Sandfield Associates',
		role: 'Intermediate Software Developer',
		period: 'Jul 2025 - Now',
		location: 'Auckland, New Zealand',
		description: 'Design, develop, and deliver software solutions that drive measurable business value for clients. Provide technical support, troubleshooting, and resolution of client requests and issues.',
		logo: '/images/sandfield_associates_logo.png',
	},
	{
		company: 'Houston Productivity Solutions',
		role: 'Junior Software Developer',
		period: 'Jul 2024 - Jun 2025',
		location: 'Hamilton, New Zealand',
		description: 'Developed specialised web application solutions for clients of varying sizes. Developed and maintained the company\'s flagship SaaS product, which is used by medical and urgent care clinics nationwide.',
		logo: '/images/houston_logo.png',
	},
])
const educationList = ref([
	{
		school: 'University of Waikato',
		degree: 'Bachelor of Engineering with Honours',
		period: 'Feb 2020 - Oct 2023',
		note: 'Graduated with First Class Honours. Software Engineering as a specified programme.',
	},
	{
		school: 'High School',
		degree: 'NCEA Level 3 Qualification',
		period: 'Jan 2015 - Nov 2019',
		note: 'Graduated with Excellence Endorsement. NCEA Technology Scholarship recipient.',
	},
])
const highlightedProjectsList = ref([
	{
		title: 'Lupoy Inventory',
		summary: 'A family inventory management system to keep track of items.',
		description: 'Lupoy Inventory is a family inventory management system designed to help us keep track of our items efficiently. It provides features such as item categorization, quantity tracking, and easy search functionality.',
		tools: ['Django', 'Python', 'PostgreSQL', 'Bootstrap', 'HTML / CSS', 'JavaScript'],
		thumbnail: '/thumbnails/lupoyinventory.png',
		video: "https://youtu.be/kR6YQquuyJU",
	},
		{
		title: 'OneEngine',
		summary: 'Custom-made Java plugin for the Noxite server.',
		description: 'OneEngine is the custom, all-in-one core plugin that powers Noxite. Instead of stitching together a dozen separate plugins, everything from land claiming to moderation, homes, chat formatting and more lives in a single, purpose-built package. It is built for a near-vanilla survival SMP experience, and it is designed to be configured, not just installed.',
		tools: ['Java', 'Paper API', 'Gradle'],
		thumbnail: '/thumbnails/appl3pvp-java-plugins.png',
		link: "https://noxite.co.nz/",
	},
	{
		title: 'TimeLimit',
		summary: 'Minecraft combat minigame with website integration.',
		description: 'TimeLimit is a Minecraft PVP combat minigame plugin with the main goal of being the last player standing. At the start of the game, each player has 20 minutes left to live and they must prolong their elimination by defeating other players. Results of the game are saved in a database and can be viewed on a website.',
		tools: ['Java', 'Spigot API', 'TypeScript', 'Node.js', 'React', 'REST API', 'MySQL'],
		thumbnail: '/thumbnails/timelimit.png',
		link: "https://timelimit.noxite.co.nz/",
		video: "https://youtu.be/izlkUMkWJxI",
	},
	{
		title: 'Tetris',
		summary: 'The popular geometric puzzle game.',
		description: 'This version of Tetris is inspired by the game I grew up with called Tetris 4000, which uses a similar block colour palette and background image.',
		tools: ['Java'],
		thumbnail: '/thumbnails/tetris.png',
		link: "https://github.com/0n3Appl3/tetris",
		video: "https://youtu.be/-yrXu8c7kp4",
	},
])
let modalOpen = ref(false)
let background = ref("none")

function updateBackground(event: { clientX: any; clientY: any }) {
	background.value = `radial-gradient(600px at ${event.clientX}px ${event.clientY}px, #9c3a4066, transparent 80%)`
}
</script>

<template>
	<!-- <div class="mouse-move-panel-pseudo" @mousemove="updateBackground"></div> -->
	<div class="mouse-move-panel" :style="{ background: background }"></div>
	<div class="clickable" @mousemove="updateBackground">
		<Transition name="modal">
			<PortfolioModal v-if="modalOpen" :project="clickedProject" @close="modalOpen = false"/>
		</Transition>
		<header id="home">
			<NameDomain/>
			<NameTitle />
		</header>
		<GradientOrb />
		<main>
			<PageContent id="about">
				<SectionHeading>About Me</SectionHeading>
				<h4>Hi, my name is Jedd. I'm a Software Engineer based in New Zealand with a Bachelor of Engineering with Honours.</h4>
				<p>A motivated and proactive Software Engineer passionate about building practical web applications that solve real-world problems and deliver value to businesses. Strong at working collaboratively, sharing ideas and contributing to solutions, while also taking ownership of development tasks, providing technical support and resolving client issues.</p>
				<p>Experienced in working with C#, React, React Native and Microsoft SQL Server, with the ability to use these technologies to develop reliable applications and effective backend solutions.</p>
				<p>Taking pride in producing quality work, with strong organisational, time management and written communication skills. Comfortable working in Agile Scrum environments, with an understanding of the importance of meeting deadlines, communicating effectively and delivering reliable results. Always keen to learn, develop technical skills and take on new challenges to continue growing as a developer.</p>
			</PageContent>
			<PageContent id="work">
				<SectionHeading>Work</SectionHeading>
				<div class="work__container">
					<WorkEntry v-for="work in workList" :work="work" />
				</div>
			</PageContent>
			<PageContent id="education">
				<SectionHeading>Education</SectionHeading>
				<div class="education__container">
					<EducationEntry v-for="education in educationList" :education="education" />
				</div>
			</PageContent>
			<PageContent id="projects">
				<SectionHeading>Projects</SectionHeading>
				<div class="preview-grid__container">
					<PortfolioPreview v-for="project in highlightedProjectsList"
									:project="project"
									@response="(p: any) => clickedProject = p"
									@click="modalOpen = true" />
				</div>
			</PageContent>
			<PageContent id="contact">
				<SectionHeading>Contact</SectionHeading>
				<h4>Have any questions or comments? Let's chat.</h4>
				<p>I am always on the lookout for new interesting opportunities. Check out my GitHub to view more projects. More information about myself on LinkedIn.</p>
				<ButtonLink text="Send Email" anchor="mailto:jedd.lupoy@gmail.com" icon="bi-envelope" open-blank-page />
			</PageContent>
		</main>
		<ScrollToTop />
	</div>
</template>

<style scoped>
.mouse-move-panel, .mouse-move-panel-pseudo {
	position: fixed;
	top: 0;
	left: 0;
	width: 100vw;
	height: 100vh;
}
.mouse-move-panel {
	z-index: -1;
}
.mouse-move-panel-pseudo {
	z-index: 1;
	pointer-events: auto;
}
.clickable {
	z-index: 2;
}
header {
	max-width: 1280px;
	margin: 0 auto;
}
span a i {
	margin-right: 0.2rem;
}
h5 i {
	margin-right: 0.5rem;
}
.work__container {
	padding-top: 3rem;
}
.education__container {
	padding-top: 2rem;
}
.image-stack__container {
	padding: 1rem;
}
.preview-grid__container {
	display: grid;
	grid-template-columns: 1fr 1fr;
	gap: 1rem;
	padding: 2rem 0;
}
.modal-enter-active, .modal-leave-active {
  transition: all 0.5s cubic-bezier(0.075, 0.82, 0.165, 1);
}
.modal-enter-from, .modal-leave-to {
  opacity: 0;
  transform: translateY(-50px);
}
@media screen and (max-width: 750px) {
	.preview-grid__container {
		display: block;
	}
	.image-stack__container {
		padding: 0;
	}
}
</style>
