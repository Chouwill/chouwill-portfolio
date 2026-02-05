<script>
export default {
	props: ['contacts'],
};
</script>

<template>
	<div class="w-full md:w-1/2">
		<div class="text-left max-w-xl px-6">
			<h2
				class="font-general-medium text-2xl text-primary-dark dark:text-primary-light mt-12 mb-8"
			>
				聯絡資訊
			</h2>
			<ul class="font-general-regular">
				<li class="flex" v-for="contact in contacts" :key="contact.id">
					<i
						:data-feather="contact.icon"
						class="w-5 text-gray-500 dark:text-gray-400 mr-4"
					></i>
					<a
						:href="contact.url || '#'"
						target="_blank"
						rel="noopener noreferrer"
						class="text-lg mb-4 text-ternary-dark dark:text-ternary-light hover:underline cursor-pointer hover:text-indigo-600 dark:hover:text-indigo-400 duration-300"
						aria-label="Contact Link"
					>
						{{ contact.name }}
					</a>
				</li>
			</ul>
		</div>
	</div>
</template>

<style lang="scss" scoped></style>
