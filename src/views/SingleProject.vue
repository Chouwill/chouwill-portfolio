<script>
import feather from 'feather-icons';
import ProjectHeader from '../components/projects/ProjectHeader.vue';
import ProjectGallery from '../components/projects/ProjectGallery.vue';
import ProjectInfo from '../components/projects/ProjectInfo.vue';
import ProjectRelatedProjects from '../components/projects/ProjectRelatedProjects.vue';
import projects from '../data/projects';

export default {
	name: 'SingleProject',
	components: {
		ProjectHeader,
		ProjectGallery,
		ProjectInfo,
		ProjectRelatedProjects,
	},
	data: () => {
		return {
			project: null,
			relatedProjects: [],
		};
	},
	computed: {
		singleProjectHeader() {
			if (!this.project) return {};
			return {
				singleProjectTitle: this.project.title,
				singleProjectDate: '',
				singleProjectTag: this.project.category,
			};
		},
		projectImages() {
			if (!this.project) return [];
			return [
				{
					id: 1,
					title: this.project.title,
					img: this.project.img,
				},
			];
		},
		projectInfo() {
			if (!this.project) return {};
			return {
				clientHeading: '專案資訊',
				companyInfos: [
					{
						id: 1,
						title: '專案名稱',
						details: this.project.title,
					},
					{
						id: 2,
						title: '類別',
						details: this.project.category,
					},
					...(this.project.lineId
						? [
							{
								id: 3,
								title: 'LINE ID',
								details: this.project.lineId,
							},
						]
						: []),
					...(this.project.demo
						? [
							{
								id: 4,
								title: 'DEMO',
								details: this.project.demo,
							},
						]
						: []),
					...(this.project.github
						? [
							{
								id: 5,
								title: 'GitHub',
								details: this.project.github,
							},
						]
						: []),
				],
				objectivesHeading: '專案簡介',
				objectivesDetails: this.project.description || '',
				technologies: [
					{
						title: '技術與工具',
						techs: this.project.technologies || [],
					},
				],
				projectDetailsHeading: this.project.features ? '功能說明' : '專案說明',
				projectDetails: this.project.details
					? this.project.details.map((detail, index) => ({
						id: index + 1,
						details: detail,
					}))
					: this.project.features
					? this.project.features.map((feature, index) => ({
						id: index + 1,
						details: feature,
					}))
					: this.project.description
					? [
						{
							id: 1,
							details: this.project.description,
						},
					]
					: [],
				socialSharingsHeading: '專案連結',
				socialSharings: [
					...(this.project.demo
						? [
							{
								id: 1,
								name: 'DEMO',
								icon: 'external-link',
								url: this.project.demo,
							},
						]
						: []),
					...(this.project.github
						? [
							{
								id: 2,
								name: 'GitHub',
								icon: 'github',
								url: this.project.github,
							},
						]
						: []),
				],
			};
		},
		relatedProject() {
			return {
				relatedProjectsHeading: '其他專案',
				relatedProjects: this.relatedProjects.map((p) => ({
					id: p.id,
					title: p.title,
					img: p.img,
				})),
			};
		},
	},
	mounted() {
		this.loadProject();
		feather.replace();
	},
	updated() {
		feather.replace();
	},
	watch: {
		'$route.params.id'() {
			this.loadProject();
		},
	},
	methods: {
		loadProject() {
			const projectId = parseInt(this.$route.params.id);
			this.project = projects.find((p) => p.id === projectId);
			this.relatedProjects = projects.filter((p) => p.id !== projectId).slice(0, 3);
			
			if (this.project) {
				document.title = `周暐洺 - ${this.project.title}`;
			}
		},
	},
};
</script>

<template>
	<div class="container mx-auto mt-10 sm:mt-20">
		<!-- Project header -->
		<ProjectHeader :singleProjectHeader="singleProjectHeader" />

		<!-- Project gallery -->
		<ProjectGallery :projectImages="projectImages" />

		<!-- Project information -->
		<ProjectInfo :projectInfo="projectInfo" />

		<!-- Project related projects -->
		<ProjectRelatedProjects :relatedProject="relatedProject" />
	</div>
</template>

<style scoped></style>
