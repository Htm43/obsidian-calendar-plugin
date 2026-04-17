<svelte:options immutable />

<script lang="ts">
  import type { Moment } from "moment";
import {
  Calendar as CalendarBase,
  configureGlobalMomentLocale,
} from "obsidian-calendar-ui";
import type { ICalendarSource } from "obsidian-calendar-ui";
  import { onDestroy } from "svelte";

  import type { ISettings } from "src/settings";
  import { activeFile, dailyNotes, settings, weeklyNotes } from "./stores";

  let today: Moment;
  $: today = getToday($settings);

  export let displayedMonth: Moment = today;
  export let sources: ICalendarSource[];
  export let onHoverDay: (date: Moment, targetEl: EventTarget) => boolean;
  export let onHoverWeek: (date: Moment, targetEl: EventTarget) => boolean;
  export let onClickDay: (date: Moment, isMetaPressed: boolean) => boolean;
  export let onClickWeek: (date: Moment, isMetaPressed: boolean) => boolean;
  export let onContextMenuDay: (date: Moment, event: MouseEvent) => boolean;
  export let onContextMenuWeek: (date: Moment, event: MouseEvent) => boolean;

  // --- 祝日・週末のメタデータ生成 ---
  $: holidaySource = {
    getDailyMetadata: async (date: Moment) => {
      const s = $settings;
      const dateStr = date.format("YYYY-MM-DD");
      const dayOfWeek = date.day(); // 0: 日曜, 6: 土曜
      
      let holidays = {};
      try {
        holidays = JSON.parse(s.holidayData || "{}");
      } catch (e) {}
      
      const holidayName = holidays[dateStr];
      const metadata: any = { classes: [], dataAttributes: {} };

     if (holidayName) {
      //祝日
        metadata.classes.push("is-holiday");
        // ブラウザ標準のツールチップ用
        metadata.dataAttributes["title"] = holidayName; 
        metadata.dataAttributes["style"] = `color: ${s.holidayTextColor} !important; background-color: ${s.holidayBgColor} !important;`;
      } else if (dayOfWeek === 6) {
        //土曜日
        metadata.dataAttributes["style"] = `color: ${s.satTextColor} !important; background-color: ${s.satBgColor} !important;`;
      } else if (dayOfWeek === 0) {
        //日曜日
        metadata.dataAttributes["style"] = `color: ${s.sunTextColor} !important; background-color: ${s.sunBgColor} !important;`;
      }
      return metadata;
    }
  } as ICalendarSource;

  $: combinedSources = [...sources, holidaySource];

  export function tick() {
    today = window.moment();
  }

  function getToday(settings: ISettings) {
    configureGlobalMomentLocale(settings.localeOverride, settings.weekStart);
    dailyNotes.reindex();
    weeklyNotes.reindex();
    return window.moment();
  }

  let heartbeat = setInterval(() => {
    tick();
    if (displayedMonth.isSame(today, "day")) {
      displayedMonth = today;
    }
  }, 1000 * 60);

  onDestroy(() => {
    clearInterval(heartbeat);
  });
</script>

<CalendarBase
  sources={combinedSources}
  {today}
  {onHoverDay}
  {onHoverWeek}
  {onContextMenuDay}
  {onContextMenuWeek}
  {onClickDay}
  {onClickWeek}
  bind:displayedMonth
  localeData={today.localeData()}
  selectedId={$activeFile}
  showWeekNums={$settings.showWeeklyNote}
/>