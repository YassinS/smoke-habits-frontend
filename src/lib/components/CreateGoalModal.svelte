<script lang="ts">
	import { createEventDispatcher } from 'svelte';
	import Modal from './Modal.svelte';
	import NumberStepper from './NumberStepper.svelte';
	import CigaretteSpacing from './CigaretteSpacing.svelte';
	import {
		createReductionGoal,
		type CreateReductionGoalRequest,
		type ReductionStrategy
	} from '$lib/api';
	import { onMount } from 'svelte';

	export let open = false;

	const dispatch = createEventDispatcher<{ created: void; close: void }>();

	let targetCigarettesPerDay = 5;
	let durationInDays = 30;
	let strategy: ReductionStrategy = 'LINEAR';
	let customStartingCigarettes = 20;

	let loading = false;
	let error = '';
	let loadingStrategies = true;

	const strategyDescriptions: Record<ReductionStrategy, string> = {
		LINEAR: 'Steady daily reduction - consistent and predictable progress',
		STEPPED: 'Weekly plateaus - easier to adjust to each new level',
		GRADUAL: 'Slow start, faster finish - builds momentum over time'
	};

	onMount(async () => {
		loadingStrategies = false;
	});

	function parseErrorMessage(err: unknown): string {
		if (!err) return 'An error occurred';

		// If it's an Error object
		if (err instanceof Error) {
			try {
				// Try to parse the message as JSON
				const parsed = JSON.parse(err.message);
				if (parsed && typeof parsed.message === 'string') {
					return parsed.message;
				}
			} catch {
				// If not JSON, return the message as-is
				return err.message;
			}
		}

		// If it's a string, try to parse as JSON
		if (typeof err === 'string') {
			try {
				const parsed = JSON.parse(err);
				if (parsed && typeof parsed.message === 'string') {
					return parsed.message;
				}
			} catch {
				return err;
			}
		}

		return String(err);
	}

	async function handleSubmit() {
		error = '';
		loading = true;

		try {
			const request: CreateReductionGoalRequest = {
				targetCigarettesPerDay,
				durationInDays,
				strategy,
				customStartingCigarettesPerDay: customStartingCigarettes
			};

			await createReductionGoal(request);
			dispatch('created');
			close();
		} catch (err) {
			error = parseErrorMessage(err) || 'Failed to create reduction goal';
		} finally {
			loading = false;
		}
	}

	function close() {
		open = false;
		dispatch('close');
	}
</script>

<Modal {open} on:close={close}>
	<div
		class="max-h-[85vh] w-full max-w-lg overflow-y-auto rounded-xl bg-linear-to-br from-gray-900 to-gray-800 p-6 shadow-2xl"
		on:click|stopPropagation
		role="none"
	>
		<h2 class="text-2xl font-bold text-white">Create Reduction Goal</h2>
		<p class="mt-2 text-sm text-gray-400">
			Please set your custom starting point for your reduction goal
		</p>

		<form on:submit|preventDefault={handleSubmit} class="mt-6 space-y-6">
			<!-- Starting Cigarettes (Required) -->
			<NumberStepper
				bind:value={customStartingCigarettes}
				min={1}
				max={100}
				step={1}
				color="green"
				label="Starting Cigarettes per Day"
				description="How many cigarettes do you currently smoke per day?"
				disabled={loading}
			/>

			<!-- Target Cigarettes -->
			<NumberStepper
				bind:value={targetCigarettesPerDay}
				min={0}
				max={30}
				step={1}
				color="blue"
				label="Target Cigarettes per Day"
				description="Your goal: reduce to this amount per day"
				disabled={loading}
			/>

			<!-- Duration -->
			<div>
				<NumberStepper
					bind:value={durationInDays}
					min={7}
					max={365}
					step={1}
					color="purple"
					label="Duration (days)"
					description="How long do you want your reduction plan to be?"
					disabled={loading}
				/>
				<p class="mt-2 text-xs text-gray-500">
					~{Math.round(durationInDays / 7)} weeks | ~{Math.round(durationInDays / 30)} months
				</p>
			</div>

			<!-- Cigarette Spacing Info -->
			<div>
				<p class="mb-3 text-sm font-medium text-gray-300">Your Daily Schedule</p>
				<div class="space-y-2">
					<CigaretteSpacing value={customStartingCigarettes} label="Currently" />
					<CigaretteSpacing value={targetCigarettesPerDay} label="Your Goal" />
				</div>
			</div>

			<!-- Strategy Selection -->
			<div>
				<span class="block text-sm font-medium text-white">Reduction Strategy</span>
				{#if loadingStrategies}
					<div class="mt-2 animate-pulse rounded-lg bg-white/5 p-4">Loading strategies...</div>
				{:else}
					<div class="mt-3 space-y-3">
						{#each Object.entries(strategyDescriptions) as [strategyKey, description] (strategyKey)}
							{@const isSelected = strategy === strategyKey}
							<label
								class="group relative flex cursor-pointer flex-col gap-3 rounded-xl border-2 p-4 transition-all duration-200 {strategyKey ===
								'LINEAR'
									? isSelected
										? 'border-blue-500 bg-blue-500/10'
										: 'border-white/10 bg-white/5 hover:border-white/20'
									: strategyKey === 'STEPPED'
										? isSelected
											? 'border-purple-500 bg-purple-500/10'
											: 'border-white/10 bg-white/5 hover:border-white/20'
										: isSelected
											? 'border-amber-500 bg-amber-500/10'
											: 'border-white/10 bg-white/5 hover:border-white/20'}"
							>
								<input
									type="radio"
									name="strategy"
									value={strategyKey}
									bind:group={strategy}
									class="absolute opacity-0"
									disabled={loading}
								/>

								<!-- Selection Checkmark -->
								{#if isSelected}
									<div
										class="absolute top-3 right-3 flex h-6 w-6 items-center justify-center rounded-full {strategyKey ===
										'LINEAR'
											? 'bg-blue-500'
											: strategyKey === 'STEPPED'
												? 'bg-purple-500'
												: 'bg-amber-500'}"
									>
										<svg
											xmlns="http://www.w3.org/2000/svg"
											fill="currentColor"
											viewBox="0 0 20 20"
											class="h-4 w-4 text-white"
										>
											<path
												fill-rule="evenodd"
												d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"
												clip-rule="evenodd"
											/>
										</svg>
									</div>
								{/if}

								<!-- Title and Badge -->
								<div class="flex items-center gap-2 pr-8">
									<div class="text-lg font-bold text-white">{strategyKey}</div>
									<span
										class="inline-flex items-center gap-1 rounded-full px-2.5 py-0.5 text-xs font-semibold {isSelected
											? strategyKey === 'LINEAR'
												? 'bg-blue-600 text-white'
												: strategyKey === 'STEPPED'
													? 'bg-purple-600 text-white'
													: 'bg-amber-600 text-white'
											: 'bg-white/10 text-gray-300'}"
									>
										{#if strategyKey === 'LINEAR'}
											<svg
												xmlns="http://www.w3.org/2000/svg"
												fill="none"
												viewBox="0 0 24 24"
												stroke-width="2"
												stroke="currentColor"
												class="h-3 w-3"
											>
												<path
													stroke-linecap="round"
													stroke-linejoin="round"
													d="M7 16V4m0 0L3 8m4-4l4 4"
												/>
											</svg>
											Steady
										{:else if strategyKey === 'STEPPED'}
											<svg
												xmlns="http://www.w3.org/2000/svg"
												fill="none"
												viewBox="0 0 24 24"
												stroke-width="2"
												stroke="currentColor"
												class="h-3 w-3"
											>
												<path
													stroke-linecap="round"
													stroke-linejoin="round"
													d="M13 7h8m0 0v8m0-8L3 17"
												/>
											</svg>
											Staged
										{:else if strategyKey === 'GRADUAL'}
											<svg
												xmlns="http://www.w3.org/2000/svg"
												fill="none"
												viewBox="0 0 24 24"
												stroke-width="2"
												stroke="currentColor"
												class="h-3 w-3"
											>
												<path
													stroke-linecap="round"
													stroke-linejoin="round"
													d="M13 10V3L4 14h7v7l9-11h-7z"
												/>
											</svg>
											Accelerating
										{/if}
									</span>
								</div>

								<!-- Description -->
								<p class="text-sm text-gray-400">{description}</p>

								<!-- Mini Chart Visualization -->
								<div
									class="mt-2 flex h-12 items-end justify-between gap-1.5 rounded-lg bg-white/5 p-2"
								>
									{#if strategyKey === 'LINEAR'}
										{#each [100, 85, 70, 55, 40, 25, 10] as height, i (i)}
											<div
												class="flex-1 rounded-sm bg-linear-to-t from-blue-500 to-blue-400 opacity-80 transition-opacity group-hover:opacity-100"
												style="height: {height}%"
											></div>
										{/each}
									{:else if strategyKey === 'STEPPED'}
										{#each [100, 100, 70, 70, 40, 40, 10] as height, i (i)}
											<div
												class="flex-1 rounded-sm bg-linear-to-t from-purple-500 to-purple-400 opacity-80 transition-opacity group-hover:opacity-100"
												style="height: {height}%"
											></div>
										{/each}
									{:else}
										{#each [100, 95, 85, 60, 40, 20, 10] as height, i (i)}
											<div
												class="flex-1 rounded-sm bg-linear-to-t from-amber-500 to-amber-400 opacity-80 transition-opacity group-hover:opacity-100"
												style="height: {height}%"
											></div>
										{/each}
									{/if}
								</div>

								<!-- Legend -->
								<div class="mt-1 flex justify-between text-xs text-gray-500">
									<span>Start</span>
									<span>End</span>
								</div>
							</label>
						{/each}
					</div>
				{/if}
			</div>

			<!-- Info Card -->
			<div class="rounded-lg bg-blue-500/10 p-4">
				<div class="flex items-start gap-3">
					<svg
						xmlns="http://www.w3.org/2000/svg"
						fill="none"
						viewBox="0 0 24 24"
						stroke-width="2"
						stroke="currentColor"
						class="h-5 w-5 shrink-0 text-blue-400"
					>
						<path
							stroke-linecap="round"
							stroke-linejoin="round"
							d="M11.25 11.25l.041-.02a.75.75 0 011.063.852l-.708 2.836a.75.75 0 001.063.853l.041-.021M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-9-3.75h.008v.008H12V8.25z"
						/>
					</svg>
					<div class="text-sm text-blue-200">
						<strong>Your Starting Point:</strong> Be honest about your current daily cigarette intake.
						This is your baseline for creating a realistic reduction plan.
					</div>
				</div>
			</div>

			{#if error}
				<div class="rounded-lg bg-red-500/10 p-4 text-sm text-red-300">
					{error}
				</div>
			{/if}

			<!-- Actions -->
			<div class="flex gap-3">
				<button
					type="button"
					on:click={close}
					disabled={loading}
					class="flex-1 rounded-lg border border-white/20 bg-white/5 px-4 py-3 font-medium text-white transition-colors hover:bg-white/10 disabled:opacity-50"
				>
					Cancel
				</button>
				<button
					type="submit"
					disabled={loading || loadingStrategies}
					class="flex-1 rounded-lg bg-blue-600 px-4 py-3 font-medium text-white transition-colors hover:bg-blue-700 disabled:opacity-50"
				>
					{loading ? 'Creating...' : 'Create Goal'}
				</button>
			</div>
		</form>
	</div>
</Modal>

<style>
	input[type='radio'] {
		accent-color: #3b82f6;
	}
</style>
