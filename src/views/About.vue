<script>
import AboutMe from '@/components/about/AboutMe';
import AboutCounter from '@/components/about/AboutCounter';
import AboutExperience from '@/components/about/AboutExperience.vue';
import AboutSkills from '@/components/about/AboutSkills.vue';
import feather from 'feather-icons';

export default {
	name: 'About',
	components: {
		AboutMe,
		AboutCounter,
		AboutExperience,
		AboutSkills,
	},
	data: () => {
		return {};
	},
	mounted() {
		feather.replace();
	},
	updated() {
		feather.replace();
	},
	methods: {},
};
</script>

<template>
	<div>
		<!-- About me -->
		<div class="container mx-auto">
			<AboutMe />
		</div>

		<!-- About counter -->
		<AboutCounter />

		<!-- Skills -->
		<div class="container mx-auto mt-10 sm:mt-20">
			<AboutSkills />
		</div>

		<!-- Work Experience & Education -->
		<div class="container mx-auto mt-10 sm:mt-20">
			<AboutExperience />
		</div>
	</div>
</template>

<style scoped></style>
