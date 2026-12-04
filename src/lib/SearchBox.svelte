<script lang="ts">
	interface Props {
		search: string;
		filterOpen: boolean;
		tags: string[];
	}

	let { search = $bindable(), filterOpen = $bindable(), tags = $bindable() }: Props = $props();
</script>

<div class="flex items-center">
	<button
		title="open/close filter"
		class="mr-2 h-8 w-8 rounded-xl bg-neutral-700 hover:bg-neutral-600 cursor-pointer"
		class:hover:bg-neutral-600={!filterOpen}
		class:bg-neutral-700={!filterOpen}
		class:hover:bg-green-600={filterOpen}
		class:bg-green-700={filterOpen}
		onclick={() => (filterOpen = !filterOpen)}
	>
		<i class="fa-solid fa-filter"></i>
	</button>
	{#if tags.length > 0}
		<button
			title="clear filter"
			class="mx-2 h-8 w-8 rounded-xl bg-neutral-700 hover:bg-red-700 cursor-pointer"
			onclick={() => {
				tags = [];
			}}
		>
			<i class="fa-solid fa-filter-circle-xmark"></i>
		</button>
	{/if}
	<input placeholder="Search by artist name or tag..." bind:value={search} class="w-auto grow border-2 border-white p-1" type="" />
</div>
