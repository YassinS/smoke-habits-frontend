<script lang="ts">
	export let value: number;
	export let min: number = 0;
	export let max: number = 100;
	export let step: number = 1;
	export let label: string = '';
	export let color: 'green' | 'blue' | 'purple' = 'blue';
	export let disabled: boolean = false;
	export let description: string = '';

	let holdTimeout: ReturnType<typeof setTimeout> | null = null;
	let holdInterval: ReturnType<typeof setInterval> | null = null;

	const colorClasses = {
		green: {
			button: 'hover:bg-green-600/30 active:bg-green-600/50 focus:ring-green-500',
			border: 'border-green-500/30 hover:border-green-500/50',
			text: 'text-green-400',
			display: 'bg-green-600/20 border-green-500/30'
		},
		blue: {
			button: 'hover:bg-blue-600/30 active:bg-blue-600/50 focus:ring-blue-500',
			border: 'border-blue-500/30 hover:border-blue-500/50',
			text: 'text-blue-400',
			display: 'bg-blue-600/20 border-blue-500/30'
		},
		purple: {
			button: 'hover:bg-purple-600/30 active:bg-purple-600/50 focus:ring-purple-500',
			border: 'border-purple-500/30 hover:border-purple-500/50',
			text: 'text-purple-400',
			display: 'bg-purple-600/20 border-purple-500/30'
		}
	};

	const colors = colorClasses[color];

	function increment() {
		if (value < max) {
			value = Math.min(value + step, max);
		}
	}

	function decrement() {
		if (value > min) {
			value = Math.max(value - step, min);
		}
	}

	function startHold(direction: 'up' | 'down') {
		// First increment/decrement happens immediately
		if (direction === 'up') {
			increment();
		} else {
			decrement();
		}

		// Then wait before starting the repeat
		holdTimeout = setTimeout(() => {
			holdInterval = setInterval(() => {
				if (direction === 'up') {
					increment();
				} else {
					decrement();
				}
			}, 50);
		}, 300);
	}

	function stopHold() {
		if (holdTimeout) clearTimeout(holdTimeout);
		if (holdInterval) clearInterval(holdInterval);
	}

	function handleKeyDown(e: KeyboardEvent) {
		if (e.key === 'ArrowUp') {
			e.preventDefault();
			increment();
		} else if (e.key === 'ArrowDown') {
			e.preventDefault();
			decrement();
		}
	}

	function handleInput(e: Event) {
		const target = e.target as HTMLInputElement;
		let newValue = parseInt(target.value, 10);
		if (isNaN(newValue)) {
			newValue = min;
		}
		value = Math.max(min, Math.min(newValue, max));
	}
</script>

<div>
	{#if label}
		<label for="stepper-{color}" class="block text-sm font-medium text-white">
			{label}
		</label>
	{/if}
	{#if description}
		<p class="mt-1 text-xs text-gray-400">{description}</p>
	{/if}

	<div class="mt-2 flex items-center gap-2">
		<!-- Decrement Button -->
		<button
			type="button"
			on:mousedown={() => startHold('down')}
			on:mouseup={stopHold}
			on:mouseleave={stopHold}
			on:touchstart={() => startHold('down')}
			on:touchend={stopHold}
			disabled={disabled || value <= min}
			class="group relative flex h-12 w-12 items-center justify-center rounded-lg border border-white/10 bg-white/5 transition-all duration-150 {colors.button} disabled:cursor-not-allowed disabled:opacity-30"
			aria-label="Decrease value"
		>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				fill="none"
				viewBox="0 0 24 24"
				stroke-width="2"
				stroke="currentColor"
				class="h-5 w-5 text-gray-400 transition-colors group-hover:text-white"
			>
				<path stroke-linecap="round" stroke-linejoin="round" d="M20 12H4" />
			</svg>
		</button>

		<!-- Number Display/Input -->
		<div class="flex-1">
			<div class="relative">
				<input
					id="stepper-{color}"
					type="number"
					{min}
					{max}
					{step}
					bind:value
					on:input={handleInput}
					on:keydown={handleKeyDown}
					{disabled}
					class="w-full rounded-lg border-2 {colors.border} {colors.display} px-3 py-2 text-center text-2xl font-bold text-white transition-all focus:ring-2 focus:ring-offset-0 focus:ring-offset-transparent focus:outline-none disabled:opacity-50"
				/>
			</div>
		</div>

		<!-- Increment Button -->
		<button
			type="button"
			on:mousedown={() => startHold('up')}
			on:mouseup={stopHold}
			on:mouseleave={stopHold}
			on:touchstart={() => startHold('up')}
			on:touchend={stopHold}
			disabled={disabled || value >= max}
			class="group relative flex h-12 w-12 items-center justify-center rounded-lg border border-white/10 bg-white/5 transition-all duration-150 {colors.button} disabled:cursor-not-allowed disabled:opacity-30"
			aria-label="Increase value"
		>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				fill="none"
				viewBox="0 0 24 24"
				stroke-width="2"
				stroke="currentColor"
				class="h-5 w-5 text-gray-400 transition-colors group-hover:text-white"
			>
				<path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
			</svg>
		</button>
	</div>
</div>

<style>
	input[type='number'] {
		font-variant-numeric: tabular-nums;
	}

	input[type='number']::-webkit-outer-spin-button,
	input[type='number']::-webkit-inner-spin-button {
		-webkit-appearance: none;
		appearance: none;
		margin: 0;
	}

	input[type='number'] {
		-moz-appearance: textfield;
		appearance: textfield;
	}
</style>
