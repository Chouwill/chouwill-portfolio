<script>
export default {
	setup() {
		return {
			bios: [
				{
					id: 1,
					bio:
						'我是轉職為前端工程師的周暐洺，原從事行政工作，因對網頁互動與資料邏輯設計充滿熱情，開始自學前端技術，並投入實戰專案建置。熟悉 Vue 3、Composition API、Pinia 狀態管理與 API 串接，具備獨立開發 SPA 應用、整合資料流程與拆解 UI 元件的能力。',
				},
				{
					id: 2,
					bio:
						'在專案中，我曾實作會員登入、多條件查詢、表單資料編輯、報表顯示與購物流程等功能，並使用 Element UI 與 PrimeVue 進行 UI 元件整合與樣式調整。熟悉 props / emit、資料傳遞與元件模組設計，亦具備 Git 團隊協作經驗。',
				},
				{
					id: 3,
					bio:
						'我重視程式的可讀性與維護性，擅長條理清楚地拆解需求、組織資料結構，並主動優化重複邏輯與 UI 行為，提升使用者操作體驗與開發效率。目前希望加入技術分享氛圍良好、流程成熟的開發團隊，能穩定投入專案實作與元件設計，為團隊貢獻清晰邏輯與模組化的前端程式碼，並持續精進中大型系統的開發經驗。',
				},
			],
		};
	},
};
</script>

<template>
	<div class="block sm:flex sm:gap-10 mt-10 sm:mt-20">
		<!-- About profile image -->
		<div class="w-full sm:w-1/4 mb-7 sm:mb-0">
			<img
				src="@/assets/images/profile.jpeg"
				class="rounded-xl w-96"
				alt=""
			/>
		</div>

		<!-- About details -->
		<div class="w-full sm:w-3/4 text-left">
			<p
				v-for="bio in bios"
				:key="bio.id"
				class="font-general-regular mb-4 text-ternary-dark dark:text-ternary-light text-lg"
			>
				{{ bio.bio }}
			</p>
		</div>
	</div>
</template>
