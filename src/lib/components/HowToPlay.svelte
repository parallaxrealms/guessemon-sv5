<script lang="ts">
	import { CircleHelp, X } from 'lucide-svelte';

	let dialog: HTMLDialogElement;

	function onDialogClick(event: MouseEvent) {
		if (event.target === dialog) dialog.close();
	}
</script>

<button
	onclick={() => dialog.showModal()}
	class="h-8 w-8 my-auto"
	aria-label="About Guessemon"
>
	<CircleHelp strokeWidth="1.25" />
</button>

<dialog
	bind:this={dialog}
	onclick={onDialogClick}
	aria-labelledby="about-title"
	class="about-dialog w-11/12 max-w-md rounded-md border-2 border-purple-500 bg-surface-50 p-0 text-left text-surface-900 dark:bg-surface-900 dark:text-surface-50"
>
	<div class="relative p-6">
		<button
			onclick={() => dialog.close()}
			class="absolute right-3 top-3 h-6 w-6 opacity-70 hover:opacity-100"
			aria-label="Close"
		>
			<X strokeWidth="1.5" />
		</button>

		<h2 id="about-title" class="mb-3 text-xl font-semibold text-purple-500">About Guessemon</h2>

		<p class="mb-3">
			My first hand-coded Svelte project I made to learn in 2024. Wordle meets Pokémon!
		</p>
		<p class="mb-3">
			Challenges players to guess the name of a randomly selected Pokémon. On page load, a random
			Pokémon is fetched from PokéAPI, and its name is set as the answer to the word puzzle.
		</p>
		<p class="mb-5">
			Three leagues to play based on your knowledge of the Pokémon Generations.
		</p>

		<p>
			View more of my work at
			<a
				href="https://www.parallaxandpixel.com"
				target="_blank"
				rel="noopener"
				class="font-semibold text-purple-500 underline hover:text-purple-400"
			>
				parallaxandpixel.com
			</a>
		</p>
	</div>
</dialog>

<style>
	.about-dialog::backdrop {
		background-color: rgba(0, 0, 0, 0.6);
	}
</style>
