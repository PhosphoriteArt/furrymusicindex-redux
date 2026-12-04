<script lang="ts">
	import Filter from './Filter.svelte';
	import SearchBox from './SearchBox.svelte';

	interface Props {
		tags: string[];
		allTags: string[];
		search: string;
	}

	let { tags = $bindable(), search = $bindable(), allTags }: Props = $props();
	let filterOpen = $state(false);
</script>

<div class="my-8 flex flex-col items-stretch">
	<SearchBox bind:tags bind:filterOpen bind:search />

	{#if filterOpen}
		<Filter bind:tags {allTags} />
	{/if}

	<hr class="mt-8 text-[#505050]" />
</div>
