<script>
export default {
	setup() {
		return {
			experiences: [
				{
					id: 1,
					title: '助理工程師',
					company: '宏誌科技股份有限公司',
					location: '新北市汐止區',
					period: '2025/3 ~ 2025/6',
					duration: '4個月',
					description: '參與 ERP / POS 系統開發，使用 Vue 3 + PrimeVue。實作報表多筆資料傳遞、表單驗證、Dialog 與切換邏輯。與資深工程師協作元件規劃與 Git 分支管理。',
					skills: ['VueJS', 'Sass', 'CSS', 'Git', 'JavaScript', 'HTML'],
				},
				{
					id: 2,
					title: '行政助理',
					company: '台北市就業服務處 個案管理資源站',
					location: '台北市文山區',
					period: '2023/9 ~ 2024/2',
					duration: '6個月',
					description: '訪客接待、電話接聽、文書資料登打、報表統計、公文信件收發。',
					skills: [],
				},
			],
			education: {
				school: '私立義守大學',
				major: '休閒事業管理學系',
				degree: '大學畢業',
				period: '2016/9 ~ 2021/6',
			},
		};
	},
};
</script>

<template>
	<div class="mt-10 sm:mt-20">
		<!-- Work Experience -->
		<div class="mb-12">
			<h2
				class="font-general-semibold text-2xl sm:text-3xl text-primary-dark dark:text-primary-light mb-8"
			>
				工作經驗
			</h2>
			<div class="space-y-8">
				<div
					v-for="exp in experiences"
					:key="exp.id"
					class="bg-secondary-light dark:bg-ternary-dark p-6 rounded-xl shadow-sm hover:shadow-md transition-shadow"
				>
					<div class="flex flex-col sm:flex-row sm:justify-between sm:items-start mb-4">
						<div>
							<h3
								class="font-general-semibold text-xl text-ternary-dark dark:text-ternary-light mb-1"
							>
								{{ exp.title }}
							</h3>
							<p class="text-lg text-ternary-dark dark:text-ternary-light mb-1">
								{{ exp.company }}
							</p>
							<p class="text-sm text-gray-500 dark:text-gray-400">
								{{ exp.location }}
							</p>
						</div>
						<div class="text-right mt-2 sm:mt-0">
							<p class="text-sm font-general-medium text-indigo-600 dark:text-indigo-400">
								{{ exp.period }}
							</p>
							<p class="text-xs text-gray-500 dark:text-gray-400">
								{{ exp.duration }}
							</p>
						</div>
					</div>
					<p
						class="font-general-regular text-ternary-dark dark:text-ternary-light mb-4"
					>
						{{ exp.description }}
					</p>
					<div v-if="exp.skills.length > 0" class="flex flex-wrap gap-2">
						<span
							v-for="skill in exp.skills"
							:key="skill"
							class="px-3 py-1 bg-indigo-100 dark:bg-indigo-900 text-indigo-700 dark:text-indigo-300 text-sm rounded-full"
						>
							{{ skill }}
						</span>
					</div>
				</div>
			</div>
		</div>

		<!-- Education -->
		<div>
			<h2
				class="font-general-semibold text-2xl sm:text-3xl text-primary-dark dark:text-primary-light mb-8"
			>
				學歷
			</h2>
			<div
				class="bg-secondary-light dark:bg-ternary-dark p-6 rounded-xl shadow-sm"
			>
				<h3
					class="font-general-semibold text-xl text-ternary-dark dark:text-ternary-light mb-1"
				>
					{{ education.school }}
				</h3>
				<p class="text-lg text-ternary-dark dark:text-ternary-light mb-1">
					{{ education.major }} {{ education.degree }}
				</p>
				<p class="text-sm text-gray-500 dark:text-gray-400">
					{{ education.period }}
				</p>
			</div>
		</div>
	</div>
</template>

<style scoped></style>
