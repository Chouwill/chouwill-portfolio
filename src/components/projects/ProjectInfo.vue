<script>
import feather from 'feather-icons';

export default {
	props: ['projectInfo'],

	mounted() {
		feather.replace();
	},
	updated() {
		feather.replace();
	},
};
</script>

<template>
	<div class="block sm:flex gap-0 sm:gap-10 mt-14">
		<!-- Single project left section details -->
		<div class="w-full sm:w-1/3 text-left">
			<!-- Single project client details -->
			<div class="mb-7">
				<p
					class="font-general-medium text-2xl text-secondary-dark dark:text-secondary-light mb-2"
				>
					{{ projectInfo.clientHeading }}
				</p>
				<ul class="leading-loose">
					<li
						v-for="info in projectInfo.companyInfos"
						:key="info.id"
						class="font-general-regular text-ternary-dark dark:text-ternary-light"
					>
						<span>{{ info.title }}: </span>
						<a
							v-if="info.title === 'DEMO' || info.title === 'GitHub'"
							:href="info.details"
							target="_blank"
							rel="noopener noreferrer"
							class="hover:underline cursor-pointer text-indigo-600 dark:text-indigo-400 hover:text-indigo-800 dark:hover:text-indigo-300"
							aria-label="Project Link"
						>
							{{ info.details }}
						</a>
						<span v-else>{{ info.details }}</span>
					</li>
				</ul>
			</div>

			<!-- Single project objectives -->
			<div class="mb-7">
				<p
					class="font-general-medium text-2xl text-ternary-dark dark:text-ternary-light mb-2"
				>
					{{ projectInfo.objectivesHeading }}
				</p>
				<p
					class="font-general-regular text-primary-dark dark:text-ternary-light"
				>
					{{ projectInfo.objectivesDetails }}
				</p>
			</div>

			<!-- Single project technologies -->
			<div class="mb-7" v-if="projectInfo.technologies && projectInfo.technologies[0].techs.length > 0">
				<p
					class="font-general-medium text-2xl text-ternary-dark dark:text-ternary-light mb-2"
				>
					{{ projectInfo.technologies[0].title }}
				</p>
				<div class="flex flex-wrap gap-2">
					<span
						v-for="tech in projectInfo.technologies[0].techs"
						:key="tech"
						class="px-3 py-1 bg-indigo-100 dark:bg-indigo-900 text-indigo-700 dark:text-indigo-300 text-sm rounded-md border border-indigo-200 dark:border-indigo-800"
					>
						{{ tech }}
					</span>
				</div>
			</div>

			<!-- Single project social sharing -->
			<div>
				<p
					class="font-general-medium text-2xl text-ternary-dark dark:text-ternary-light mb-2"
				>
					{{ projectInfo.socialSharingsHeading }}
				</p>
				<div class="flex items-center gap-3 mt-5">
					<a
						v-for="social in projectInfo.socialSharings"
						:key="social.id"
						:href="social.url"
						target="__blank"
						aria-label="Share Project"
						class="bg-ternary-light dark:bg-ternary-dark text-gray-400 hover:text-primary-dark dark:hover:text-primary-light p-2 rounded-lg shadow-sm duration-500"
						><i
							:data-feather="social.icon"
							class="w-4 lg:w-5 h-4 lg:h-5"
						></i
					></a>
				</div>
			</div>
		</div>

		<!-- Single project right section details -->
		<div class="w-full sm:w-2/3 text-left mt-10 sm:mt-0">
			<p
				class="font-general-medium text-primary-dark dark:text-primary-light text-2xl font-bold mb-7"
			>
				{{ projectInfo.projectDetailsHeading }}
			</p>
			<ul
				v-if="projectInfo.projectDetailsHeading === '功能說明'"
				class="space-y-3"
			>
				<li
					v-for="projectDetail in projectInfo.projectDetails"
					:key="projectDetail.id"
					class="font-general-regular text-lg text-ternary-dark dark:text-ternary-light flex items-start"
				>
					<span class="text-indigo-600 dark:text-indigo-400 mr-2">•</span>
					<span>{{ projectDetail.details }}</span>
				</li>
			</ul>
			<div v-else>
				<p
					v-for="projectDetail in projectInfo.projectDetails"
					:key="projectDetail.id"
					class="font-general-regular mb-5 text-lg text-ternary-dark dark:text-ternary-light"
				>
					{{ projectDetail.details }}
				</p>
			</div>
		</div>
	</div>
</template>
