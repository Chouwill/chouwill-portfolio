<script>
import feather from 'feather-icons';
import ContactForm from '@/components/contact/ContactForm.vue';
import ContactDetails from '@/components/contact/ContactDetails.vue';

export default {
	components: {
		ContactForm,
		ContactDetails,
	},
		data: () => {
			return {
				contacts: [
					{
						id: 1,
						name: 'GitHub',
						icon: 'github',
						url: 'https://github.com/Chouwill',
					},
					{
						id: 2,
						name: 'GitHub: https://github.com/Chouwill',
						icon: 'link',
						url: 'https://github.com/Chouwill',
					},
				],
			};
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
	<div
		class="container mx-auto flex flex-col-reverse md:flex-row py-5 md:py-10 md:mt-10"
	>
		<!-- Contact form -->
		<ContactForm />

		<!-- Contact details -->
		<ContactDetails :contacts="contacts" />
	</div>
</template>
