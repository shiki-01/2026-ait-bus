<script lang="ts">
	import calendarCsvRaw from '$lib/assets/diagram_calendar.csv?raw';
	import scheduleCsvRaw from '$lib/assets/bus_schedule.csv?raw';

	type RouteKey = 'yakusa-aichi' | 'aichi-yakusa';
	type DayType = 'A' | 'B' | 'C';
	type ViewType = 'timeline' | 'calendar';

	interface HourBlock {
		hour: number;
		minutes: number[];
	}

	interface NextBus {
		hour: number;
		minute: number;
		minutesUntil: number;
	}

	const routeLabelMap: Record<RouteKey, string> = {
		'yakusa-aichi': '八草 → 愛工大',
		'aichi-yakusa': '愛工大 → 八草'
	};

	function isRouteKey(value: string): value is RouteKey {
		return value === 'yakusa-aichi' || value === 'aichi-yakusa';
	}

	function isDayType(value: string): value is DayType {
		return value === 'A' || value === 'B' || value === 'C';
	}

	function emptyBusSchedule(): Record<RouteKey, Record<DayType, HourBlock[]>> {
		return {
			'yakusa-aichi': { A: [], B: [], C: [] },
			'aichi-yakusa': { A: [], B: [], C: [] }
		};
	}

	function parseMinutes(value: string): number[] {
		return value
			.split('|')
			.map((minute) => Number(minute.trim()))
			.filter((minute) => Number.isFinite(minute));
	}

	function parseBusScheduleCsv(csv: string): Record<RouteKey, Record<DayType, HourBlock[]>> {
		const schedule = emptyBusSchedule();
		const lines = csv.split(/\r?\n/).slice(1);

		for (const line of lines) {
			if (!line.trim()) {
				continue;
			}

			const [routeRaw, diagramRaw, hourRaw, minutesRaw] = line.split(',');
			if (!routeRaw || !diagramRaw || !hourRaw || !minutesRaw) {
				continue;
			}

			const route = routeRaw.trim();
			const diagram = diagramRaw.trim();
			const hour = Number(hourRaw.trim());

			if (!isRouteKey(route) || !isDayType(diagram) || !Number.isFinite(hour)) {
				continue;
			}

			schedule[route][diagram].push({
				hour,
				minutes: parseMinutes(minutesRaw)
			});
		}

		for (const route of Object.keys(schedule) as RouteKey[]) {
			for (const dayType of ['A', 'B', 'C'] as DayType[]) {
				schedule[route][dayType].sort((a, b) => a.hour - b.hour);
			}
		}

		return schedule;
	}

	function parseCalendarCsv(csv: string): Record<string, Record<number, DayType>> {
		const calendar: Record<string, Record<number, DayType>> = {};
		const lines = csv.split(/\r?\n/).slice(1);

		for (const line of lines) {
			if (!line.trim()) {
				continue;
			}

			const [dateRaw, , diagramRaw] = line.split(',');
			if (!dateRaw || !diagramRaw) {
				continue;
			}

			const diagram = diagramRaw.trim();
			if (!isDayType(diagram)) {
				continue;
			}

			const date = dateRaw.trim();
			const monthKey = date.slice(0, 7);
			const day = Number(date.slice(8, 10));
			if (!monthKey || !Number.isFinite(day)) {
				continue;
			}

			calendar[monthKey] ??= {};
			calendar[monthKey][day] = diagram;
		}

		return calendar;
	}

	const busSchedule = parseBusScheduleCsv(scheduleCsvRaw);
	const calendarData = parseCalendarCsv(calendarCsvRaw);

	let now = $state(new Date());
	let selectedDate = $state(new Date());
	let currentView = $state<ViewType>('timeline');
	let currentRoute = $state<RouteKey>('yakusa-aichi');
	let theme = $state<'light' | 'dark'>('light');

	function getMonthKey(date: Date): string {
		const year = date.getFullYear();
		const month = String(date.getMonth() + 1).padStart(2, '0');
		return `${year}-${month}`;
	}

	function getDayType(date: Date): DayType | null {
		const key = getMonthKey(date);
		return calendarData[key]?.[date.getDate()] ?? null;
	}

	function getScheduleForDate(date: Date, route: RouteKey): HourBlock[] {
		const type = getDayType(date) ?? 'A';
		return busSchedule[route][type];
	}

	const currentTimeLabel = $derived(
		`現在時刻: ${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`
	);

	const nextBuses = $derived.by<NextBus[]>(() => {
		const schedule = getScheduleForDate(now, currentRoute);
		const currentMinutes = now.getHours() * 60 + now.getMinutes();
		const buses: NextBus[] = [];

		for (const hourBlock of schedule) {
			for (const minute of hourBlock.minutes) {
				const busTime = hourBlock.hour * 60 + minute;
				if (busTime >= currentMinutes) {
					buses.push({
						hour: hourBlock.hour,
						minute,
						minutesUntil: busTime - currentMinutes
					});
				}
			}
		}

		return buses.sort((a, b) => a.minutesUntil - b.minutesUntil).slice(0, 10);
	});

	const calendarMonthLabel = $derived(`${selectedDate.getFullYear()}年 ${selectedDate.getMonth() + 1}月`);
	const selectedDayType = $derived(getDayType(selectedDate));
	const selectedSchedule = $derived(getScheduleForDate(selectedDate, currentRoute));

	const calendarCells = $derived.by(() => {
		const year = selectedDate.getFullYear();
		const month = selectedDate.getMonth();
		const firstDay = new Date(year, month, 1);
		const lastDay = new Date(year, month + 1, 0);
		const firstDayOfWeek = firstDay.getDay();
		const cells: Array<
			| { kind: 'empty'; key: string }
			| { kind: 'day'; key: string; day: number; dayType: DayType | null; isSelected: boolean }
		> = [];

		for (let i = 0; i < firstDayOfWeek; i += 1) {
			cells.push({ kind: 'empty', key: `empty-${i}` });
		}

		for (let day = 1; day <= lastDay.getDate(); day += 1) {
			const date = new Date(year, month, day);
			const isSelected =
				day === selectedDate.getDate() &&
				month === selectedDate.getMonth() &&
				year === selectedDate.getFullYear();

			cells.push({
				kind: 'day',
				key: `${year}-${month + 1}-${day}`,
				day,
				dayType: getDayType(date),
				isSelected
			});
		}

		return cells;
	});

	function setTheme(nextTheme: 'light' | 'dark'): void {
		theme = nextTheme;
		document.documentElement.setAttribute('data-theme', nextTheme);
		localStorage.setItem('theme', nextTheme);
	}

	function initTheme(): void {
		const savedTheme = localStorage.getItem('theme');
		if (savedTheme === 'dark' || savedTheme === 'light') {
			setTheme(savedTheme);
			return;
		}
		setTheme('light');
	}

	function toggleTheme(): void {
		setTheme(theme === 'dark' ? 'light' : 'dark');
	}

	function switchView(view: ViewType): void {
		currentView = view;
	}

	function switchRoute(route: RouteKey): void {
		currentRoute = route;
	}

	function selectDate(day: number): void {
		selectedDate = new Date(selectedDate.getFullYear(), selectedDate.getMonth(), day);
	}

	function changeMonth(delta: number): void {
		selectedDate = new Date(selectedDate.getFullYear(), selectedDate.getMonth() + delta, 1);
	}

	$effect(() => {
		initTheme();
		const timerId = window.setInterval(() => {
			now = new Date();
		}, 30_000);

		return () => {
			window.clearInterval(timerId);
		};
	});

	const appThemeClass = $derived(
		theme === 'dark'
			? 'background:#0f172a color:#f1f5f9'
			: 'background:#ffffff color:#0f172a'
	);

	const panelThemeClass = $derived(
		theme === 'dark'
			? 'background:#1e293b border-color:#475569'
			: 'background:#f8fafc border-color:#cbd5e1'
	);

	const cardThemeClass = $derived(
		theme === 'dark'
			? 'background:#0f172a border-color:#475569'
			: 'background:#ffffff border-color:#cbd5e1'
	);

	const mutedTextClass = $derived(theme === 'dark' ? 'color:#94a3b8' : 'color:#64748b');
	const subTextClass = $derived(theme === 'dark' ? 'color:#cbd5e1' : 'color:#475569');
	const controlThemeClass = $derived(
		theme === 'dark'
			? 'background:#1e293b border-color:#475569 color:#f1f5f9'
			: 'background:#f8fafc border-color:#cbd5e1 color:#0f172a'
	);
</script>

<svelte:head>
	<title>バス時刻表ビューアー</title>
	<meta name="description" content="八草駅と愛工大のバス時刻表ビューアー" />
	<meta name="theme-color" content={theme === 'dark' ? '#0f172a' : '#2563eb'} />
</svelte:head>

<main
	class={`font-family:-apple-system,BlinkMacSystemFont,Segoe_UI,Hiragino_Sans,Hiragino_Kaku_Gothic_ProN,Meiryo,sans-serif min-height:100dvh padding:20 max-width:1200 margin-left:auto margin-right:auto ${appThemeClass}`}
>
	<div class="display:flex justify-content:space-between align-items:center margin-bottom:30 gap:12 flex-wrap:wrap">
		<div>
			<h1 class="font-size:28 margin-bottom:10 color:#2563eb font-weight:700">🚌 バス時刻表</h1>
			<p class={subTextClass}>八草駅 ⇄ 愛工大</p>
		</div>
		<button
			type="button"
			onclick={toggleTheme}
			class={`padding-left:12 padding-right:12 padding-top:8 padding-bottom:8 border-width:1 border-style:solid border-radius:6 cursor:pointer font-size:20 transition:all|0.3s ${controlThemeClass}`}
		>
			{theme === 'dark' ? '☀️' : '🌙'}
		</button>
	</div>

	<div class="display:flex gap:10 justify-content:center margin-bottom:20 flex-wrap:wrap">
		{#each Object.entries(routeLabelMap) as [route, label] (route)}
			<button
				type="button"
				onclick={() => switchRoute(route as RouteKey)}
				class={`padding-left:28 padding-right:28 padding-top:12 padding-bottom:12 border-width:1 border-style:solid border-radius:8 cursor:pointer font-size:16 font-weight:500 transition:all|0.3s ${currentRoute === route ? 'background:#2563eb color:#ffffff border-color:#2563eb' : controlThemeClass}`}
			>
				{label}
			</button>
		{/each}
	</div>

	<div class="display:flex gap:10 justify-content:center margin-bottom:30 flex-wrap:wrap">
		<button
			type="button"
			onclick={() => switchView('timeline')}
			class={`padding-left:24 padding-right:24 padding-top:10 padding-bottom:10 border-width:1 border-style:solid border-radius:8 cursor:pointer font-size:16 transition:all|0.3s ${currentView === 'timeline' ? 'background:#2563eb color:#ffffff border-color:#2563eb' : controlThemeClass}`}
		>
			タイムライン
		</button>
		<button
			type="button"
			onclick={() => switchView('calendar')}
			class={`padding-left:24 padding-right:24 padding-top:10 padding-bottom:10 border-width:1 border-style:solid border-radius:8 cursor:pointer font-size:16 transition:all|0.3s ${currentView === 'calendar' ? 'background:#2563eb color:#ffffff border-color:#2563eb' : controlThemeClass}`}
		>
			カレンダー
		</button>
	</div>

	<section class={`border-width:1 border-style:solid border-radius:12 padding:24 ${panelThemeClass}`}>
		{#if currentView === 'timeline'}
			<div class="text-align:center font-size:24 margin-bottom:20 color:#2563eb">{currentTimeLabel}</div>

			{#if nextBuses.length > 0}
				<div class="margin-top:20 display:flex flex-direction:column gap:12">
					{#each nextBuses as bus (bus.hour * 100 + bus.minute)}
						<div
							class={`display:flex justify-content:space-between align-items:center padding:16 border-width:1 border-style:solid border-left-width:4 border-radius:8 ${bus.minutesUntil <= 5 ? 'background:rgba(245,158,11,0.1) border-left-color:#f59e0b' : ''} ${cardThemeClass}`}
						>
							<div class="font-size:32 font-weight:700 color:#2563eb">
								{String(bus.hour).padStart(2, '0')}:{String(bus.minute).padStart(2, '0')}
							</div>
							<div class="display:flex flex-direction:column align-items:flex-end">
								<div class={`font-size:18 ${subTextClass}`}>
									{bus.minutesUntil === 0 ? '発車間近！' : `あと ${bus.minutesUntil} 分`}
								</div>
								<div class={`font-size:14 margin-top:4 ${mutedTextClass}`}>
									{selectedDayType ?? getDayType(now) ?? 'A'}ダイヤ
								</div>
							</div>
						</div>
					{/each}
				</div>
			{:else}
				<div class={`text-align:center padding:40 font-size:16 ${mutedTextClass}`}>本日の運行は終了しました</div>
			{/if}
		{:else}
			<div class="display:flex justify-content:space-between align-items:center margin-bottom:20 gap:10 flex-wrap:wrap">
				<button
					type="button"
					onclick={() => changeMonth(-1)}
					class={`padding-left:16 padding-right:16 padding-top:8 padding-bottom:8 border-width:1 border-style:solid border-radius:6 cursor:pointer font-size:14 ${controlThemeClass}`}
				>
					◀ 前月
				</button>
				<div class="font-size:20 font-weight:700">{calendarMonthLabel}</div>
				<button
					type="button"
					onclick={() => changeMonth(1)}
					class={`padding-left:16 padding-right:16 padding-top:8 padding-bottom:8 border-width:1 border-style:solid border-radius:6 cursor:pointer font-size:14 ${controlThemeClass}`}
				>
					次月 ▶
				</button>
			</div>

			<div class="display:grid grid-template-columns:repeat(7,1fr) gap:8 margin-bottom:30">
				{#each ['日', '月', '火', '水', '木', '金', '土'] as weekday (weekday)}
					<div class={`text-align:center padding:10 font-size:14 font-weight:700 ${mutedTextClass}`}>
						{weekday}
					</div>
				{/each}

				{#each calendarCells as cell (cell.key)}
					{#if cell.kind === 'empty'}
						<div class={`aspect-ratio:1 border-width:1 border-style:solid border-radius:8 opacity:0.3 ${cardThemeClass}`}></div>
					{:else}
						<button
							type="button"
							onclick={() => selectDate(cell.day)}
							class={`position:relative aspect-ratio:1 display:flex align-items:center justify-content:center border-width:1 border-style:solid border-radius:8 cursor:pointer font-size:16 ${cell.isSelected ? 'background:#2563eb color:#ffffff border-color:#2563eb' : cardThemeClass}`}
						>
							{cell.day}
							{#if cell.dayType}
								<span
									class={`position:absolute top:4 right:4 font-size:10 font-weight:700 ${cell.dayType === 'A' ? 'color:#10b981' : cell.dayType === 'B' ? 'color:#f59e0b' : 'color:#ef4444'}`}
								>
									{cell.dayType}
								</span>
							{/if}
						</button>
					{/if}
				{/each}
			</div>

			<div class="margin-top:20">
				<div class="font-size:18 margin-bottom:16 color:#2563eb font-weight:600">
					{selectedDate.getMonth() + 1}月{selectedDate.getDate()}日 ({selectedDayType ?? 'A'}ダイヤ) の時刻表 - {routeLabelMap[currentRoute]}
				</div>

				<div class="display:flex flex-direction:column gap:12">
					{#each selectedSchedule as hourBlock (hourBlock.hour)}
						<div class="display:flex align-items:stretch gap:12">
							<div class={`font-size:24 font-weight:700 padding:8 min-width:48 text-align:center ${subTextClass}`}>
								{hourBlock.hour}
							</div>
							<div
								class={`flex:1 display:flex flex-wrap:wrap gap:8 align-items:center padding:8 border-width:1 border-style:solid border-radius:6 ${cardThemeClass}`}
							>
								{#each hourBlock.minutes as minute (minute)}
									<div
										class={`padding-left:12 padding-right:12 padding-top:6 padding-bottom:6 border-width:1 border-style:solid border-radius:4 font-size:16 min-width:40 text-align:center ${panelThemeClass}`}
									>
										{String(minute).padStart(2, '0')}
									</div>
								{/each}
							</div>
						</div>
					{/each}
				</div>
			</div>
		{/if}
	</section>
</main>
