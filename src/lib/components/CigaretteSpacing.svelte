<script lang="ts">
	export let value: number;
	export let label: string = '';

	const WAKE_UP_HOUR = 7;
	const BED_TIME_HOUR = 23;
	const WAKING_HOURS = BED_TIME_HOUR - WAKE_UP_HOUR; // 16 hours

	$: minutesBetweenCigarettes = calculateMinutesPerCigarette(value);
	$: timeFormatted = formatTime(minutesBetweenCigarettes);

	function calculateMinutesPerCigarette(cigarettesPerDay: number): number {
		if (cigarettesPerDay <= 1) return WAKING_HOURS * 60;
		return (WAKING_HOURS * 60) / (cigarettesPerDay - 1);
	}

	function formatTime(minutes: number): string {
		if (minutes >= 60) {
			const hours = Math.floor(minutes / 60);
			const mins = Math.round(minutes % 60);
			if (mins === 0) {
				return `${hours} ${hours === 1 ? 'hour' : 'hours'}`;
			}
			return `${hours} ${hours === 1 ? 'hour' : 'hours'} ${mins} ${mins === 1 ? 'minute' : 'minutes'}`;
		}
		const rounded = Math.round(minutes);
		return `${rounded} ${rounded === 1 ? 'minute' : 'minutes'}`;
	}
</script>

<div class="rounded-lg border border-white/10 bg-white/5 p-4">
	<div class="flex items-center justify-between">
		<div>
			{#if label}
				<p class="text-xs font-medium text-gray-500 uppercase">{label}</p>
			{/if}
			<p class="text-sm font-medium text-gray-300">{value} cigarettes/day</p>
			<p class="mt-1 text-xs text-gray-500">Time between each cigarette</p>
		</div>
		<div class="text-right">
			<p class="text-3xl font-bold text-white">{timeFormatted}</p>
			<p class="mt-1 text-xs text-gray-500">7 AM - 11 PM</p>
		</div>
	</div>
</div>
