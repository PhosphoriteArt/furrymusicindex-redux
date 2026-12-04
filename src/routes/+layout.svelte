<script lang="ts">
	import '@fortawesome/fontawesome-free/css/all.min.css';
	import './layout.css';
	import type { LayoutProps } from './$types';
	import Nav from '#lib/Nav.svelte';
	import { asset } from '$app/paths';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="apple-touch-icon" sizes="180x180" href={asset('apple-touch-icon.png')} />
	<link rel="icon" type="image/png" sizes="32x32" href={asset('favicon-32x32.png')} />
	<link rel="icon" type="image/png" sizes="16x16" href={asset('favicon-16x16.png')} />
	<link rel="manifest" href={asset('site.webmanifest')} />
</svelte:head>

<Nav />

{@render children()}
