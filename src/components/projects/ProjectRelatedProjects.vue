<script>
export default {
	props: ['relatedProject'],
};
</script>

<template>
	<div
		class="mt-10 pt-10 sm:pt-14 sm:mt-20 border-t-2 border-primary-light dark:border-secondary-dark"
	>
		<p
			class="font-general-regular text-primary-dark dark:text-primary-light text-3xl font-bold mb-10 sm:mb-14 text-left"
		>
			{{ relatedProject.relatedProjectsHeading }}
		</p>

		<div class="grid grid-cols-1 sm:grid-cols-3 gap-10">
			<router-link
				v-for="item in relatedProject.relatedProjects"
				:key="item.id"
				:to="`/projects/${item.id}`"
				class="rounded-xl cursor-pointer overflow-hidden shadow-md hover:shadow-xl transition-shadow"
			>
				<img
					:src="item.img"
					class="rounded-xl w-full h-48 object-cover"
					:alt="item.title"
				/>
				<p
					class="mt-3 text-center font-general-medium text-ternary-dark dark:text-ternary-light"
				>
					{{ item.title }}
				</p>
			</router-link>
		</div>
	</div>
</template>
