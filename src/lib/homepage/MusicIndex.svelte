<script lang="ts">
	import type { MusicEntry } from '#lib';
	import ArtistCard from '#lib/ArtistCard.svelte';

	interface Props {
		music: MusicEntry[];
	}

	const { music }: Props = $props();
</script>

{#if music.length === 0}
	<div class="p-4">No music found with that search, try again?</div>
{/if}

{#each music as entry, i (entry.name)}
	<ArtistCard {entry} initialLoaded={i < 4} />
	<hr class="text-[#505050]" />
{/each}
