<script>
import feather from 'feather-icons';

export default {
	props: ['project'],
	mounted() {
		feather.replace();
	},
	updated() {
		feather.replace();
	},
};
</script>

<template>
	<router-link
		:to="`/projects/${project.id}`"
		class="rounded-xl shadow-lg hover:shadow-xl cursor-pointer mb-10 sm:mb-0 bg-secondary-light dark:bg-ternary-dark overflow-hidden block"
		aria-label="Single Project"
	>
		<div class="relative">
			<img
				:src="project.img"
				:alt="project.title"
				class="rounded-t-xl border-none w-full h-48 object-cover"
			/>
			<div class="absolute top-2 right-2 flex gap-2">
				<a
					v-if="project.demo"
					:href="project.demo"
					target="_blank"
					rel="noopener noreferrer"
					class="bg-indigo-500 hover:bg-indigo-600 text-white p-2 rounded-lg shadow-md opacity-90 hover:opacity-100 transition-opacity"
					@click.stop
					aria-label="View Demo"
					title="查看 DEMO"
				>
					<i data-feather="external-link" class="w-4 h-4"></i>
				</a>
				<a
					v-if="project.github"
					:href="project.github"
					target="_blank"
					rel="noopener noreferrer"
					class="bg-gray-700 hover:bg-gray-800 text-white p-2 rounded-lg shadow-md opacity-90 hover:opacity-100 transition-opacity"
					@click.stop
					aria-label="View GitHub"
					title="查看 GitHub"
				>
					<i data-feather="github" class="w-4 h-4"></i>
				</a>
			</div>
		</div>
		<div class="text-center px-4 py-6">
			<p
				class="font-general-semibold text-xl text-ternary-dark dark:text-ternary-light font-semibold mb-2"
			>
				{{ project.title }}
			</p>
			<span
				class="font-general-medium text-lg text-ternary-dark dark:text-ternary-light"
				>{{ project.category }}</span
			>
		</div>
	</router-link>
</template>

<style lang="scss" scoped></style>
