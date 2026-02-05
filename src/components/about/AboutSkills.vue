<script>
export default {
	setup() {
		return {
			skillCategories: [
				{
					id: 1,
					category: 'Web Layout',
					description: '熟悉手刻切版、並實現響應式(RWD)網頁設計能力，並搭配UI框架實現版型佈局',
					skills: ['HTML5', 'CSS/SCSS', 'RWD (Responsive Web Design)', 'Tailwind CSS'],
					tags: ['#HTML', '#CSS', '#Sass'],
				},
				{
					id: 2,
					category: 'Front End',
					description: '熟悉 ES6+ 語法並操作 DOM、事件處理，到串接後端 API，實現 SPA 單頁應用程式',
					skills: ['JavaScript(ES6+)', 'Vue', 'Vue Router', '熟悉串接RESTful API', '熟悉建立單頁應用程式（SPA）的經驗'],
					tags: ['#JavaScript', '#VueJS'],
				},
				{
					id: 3,
					category: 'Version Control',
					description: '使用 Git / GitHub 進行版本控管',
					skills: ['Git', 'GitHub / GitHub Pages', 'Sourcetree'],
					tags: ['#Git', '#GitHub'],
				},
				{
					id: 4,
					category: 'Tools',
					description: '開發與協作工具',
					skills: ['Firebase（資料庫）', 'Render(前後端部署）', 'Prettier', 'Notion', 'HackMD', 'Postman(使用API 測試工具開發)'],
					tags: [],
				},
			],
		};
	},
};
</script>

<template>
	<div class="mt-10 sm:mt-20">
		<h2
			class="font-general-semibold text-2xl sm:text-3xl text-primary-dark dark:text-primary-light mb-8"
		>
			技能專長
		</h2>
		<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
			<div
				v-for="category in skillCategories"
				:key="category.id"
				class="bg-secondary-light dark:bg-ternary-dark p-6 rounded-xl shadow-sm hover:shadow-md transition-shadow"
			>
				<h3
					class="font-general-semibold text-xl text-ternary-dark dark:text-ternary-light mb-2"
				>
					{{ category.category }}
				</h3>
				<p
					class="font-general-regular text-sm text-gray-600 dark:text-gray-400 mb-4"
				>
					{{ category.description }}
				</p>
				<div class="flex flex-wrap gap-2 mb-3">
					<span
						v-for="skill in category.skills"
						:key="skill"
						class="px-3 py-1 bg-indigo-50 dark:bg-indigo-900/30 text-indigo-700 dark:text-indigo-300 text-sm rounded-md border border-indigo-200 dark:border-indigo-800"
					>
						{{ skill }}
					</span>
				</div>
				<div v-if="category.tags.length > 0" class="flex flex-wrap gap-2">
					<span
						v-for="tag in category.tags"
						:key="tag"
						class="text-xs text-gray-500 dark:text-gray-400 font-medium"
					>
						{{ tag }}
					</span>
				</div>
			</div>
		</div>
	</div>
</template>

<style scoped></style>
