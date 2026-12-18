// src/views/HomeView.vue
<template>
  <UnifiedPageLayout layout="calendar" @title-click="switchToDefaultBaseDate">
    <!-- Controls section -->
    <template #controls>
      <p v-if="staleLinkPosition != null" class="stale-link-note" role="alert">
        ⚠ コマ位置表が新しくなったため、このショートカットの番号（{{
          staleLinkPosition
        }}番）は使えません。<template v-if="Number.isInteger(startPosition)"
          >いまは前回選んだ {{ startPosition }}番
          の勤務を表示しています。ショートカットを作り直してください。</template
        ><template v-else
          >新しいコマ位置を選んで、ショートカットを作り直してください。</template
        >
      </p>
      <div v-if="isLoaded && selectedBaseDate" class="horizontal-fields">
        <BaseSelector
          id="baseDate"
          v-model="selectedBaseDate"
          legend="基準日"
          aria-label="基準日を選択"
          :display-as-text="true"
          :display-value="
            activeBaseDate ? formatAsDisplayDate(activeBaseDate) : ''
          "
          :options="[]"
          :schedule-update-notice="
            activeTableSwapDate ? formatAsDisplayDate(activeTableSwapDate) : ''
          "
        >
          <div
            v-if="nextBaseDateStr && selectedBaseDate !== nextBaseDateStr"
            class="version-link-row"
          >
            <button class="version-btn" @click="switchToNextBaseDate">
              新版を見る: {{ formatAsDisplayDate(nextBaseDate) }}~
            </button>
          </div>
          <div
            v-else-if="nextBaseDateStr && defaultBaseDate"
            class="version-link-row"
          >
            <button class="version-btn" @click="switchToDefaultBaseDate">
              旧版を見る: {{ formatAsDisplayDate(defaultBaseDate) }}~
            </button>
          </div>
        </BaseSelector>

        <BaseSelector
          id="startNumber"
          v-model="startPosition"
          legend="基準日のコマ位置"
          aria-label="コマ位置を選択"
          :options="positionOptions"
          @change="handlePositionChange"
        />
      </div>
    </template>

    <!-- Calendar section -->
    <template #calendar>
      <EditsVisibilityToggle
        v-if="isLoaded"
        @edited-changed="handleEditedChanged"
      />
      <Suspense>
        <CalendarView
          ref="calendarRef"
          :initial-date="initialDate"
          :start-position="startPosition"
          :events="calendarEvents"
          @dates-set="handleDatesSet"
          @schedule-edited="handleEditedChanged"
        />
        <template #fallback>
          <div class="loading-placeholder">Loading...</div>
        </template>
      </Suspense>
      <PayPeriodSummary
        v-if="isLoaded"
        :month="visibleMonth"
        :start-position="startPosition"
        @edit="handleEditFromList"
      />
    </template>

    <!-- Search section -->
    <template #search>
      <Suspense v-if="isLoaded">
        <EditedSchedulesList
          @edited-changed="handleEditedChanged"
          @edit="handleEditFromList"
        />
        <template #fallback>
          <div class="loading-placeholder">Loading...</div>
        </template>
      </Suspense>

      <Suspense v-if="isLoaded">
        <SearchSection />
        <template #fallback>
          <div class="loading-placeholder">Loading...</div>
        </template>
      </Suspense>
    </template>
  </UnifiedPageLayout>
</template>

<script setup>
import {
  ref,
  computed,
  onMounted,
  onUnmounted,
  watch,
  defineAsyncComponent,
} from "vue";

import UnifiedPageLayout from "@/layouts/UnifiedPageLayout.vue";
import BaseSelector from "@/components/Controls/BaseSelector.vue";
import EditsVisibilityToggle from "@/components/EditsVisibilityToggle.vue";
import PayPeriodSummary from "@/components/PayPeriodSummary.vue";

const CalendarView = defineAsyncComponent(
  () => import("@/components/CalendarView.vue"),
);
const SearchSection = defineAsyncComponent(
  () => import("@/components/SearchSection.vue"),
);
const EditedSchedulesList = defineAsyncComponent(
  () => import("@/components/EditedSchedulesList.vue"),
);

import { useCalendar } from "@/composables/useCalendar";
import { useEditedSchedules } from "@/composables/useEditedSchedules";
import { useSchedule } from "@/composables/useSchedule";
import { useAppInitializer } from "@/composables/useAppInitializer";
import { useUrlParams } from "@/composables/useUrlParams";
import { useLocalParams } from "@/composables/useLocalParams";

import {
  createDate,
  formatAsISODate,
  formatAsDisplayDate,
  today,
  isSameDay,
  isSameOrAfter,
  toDate,
} from "@/utils/date";

import scheduleData from "@data/scheduleData.json";
import eventConfig from "@config/event.json";
import config from "@config/config.json";

const INIT_FAILED = "アプリケーションの初期化に失敗しました";

const {
  readCanonicalCalendar,
  writeCalendarUrl,
  clearCalendarUrl,
  isCalendarRoute,
} = useUrlParams();
const {
  saveCalendarSelection,
  loadCalendarSelection,
  loadCalendarPositionFor,
  clearCalendarSelection,
} = useLocalParams();
const { isLoaded, initializeApp } = useAppInitializer();
const { initEditedSchedules } = useEditedSchedules();
const calendarRef = ref(undefined);
const selectedBaseDate = ref("");
const viewRange = ref({ start: null, end: null });

initEditedSchedules();

const {
  calendarEvents,
  startPosition: computedStartPosition,
  generateCalendarEvents,
  setStartPosition,
} = useCalendar();

const {
  epochs,
  defaultBaseDate,
  activeBaseDate,
  activeTableSwapDate,
  nextBaseDate,
  rotationCycleLength,
  updateActiveBaseDate,
  resolveLinkedBaseDate,
} = useSchedule();

// rotationCycleLength for a specific epoch (identified by its anchor date),
// as opposed to `rotationCycleLength` above which always reflects the
// *active* epoch. `?p=` must be validated against the epoch it is about to
// be applied to (which may be the next epoch, not whichever epoch happens
// to be active right now) — nothing constrains rotationCycleLength to be
// equal across epochs, only across segments within a single epoch.
function rotationCycleLengthForBaseDate(baseDateObj) {
  if (!baseDateObj) return 0;
  const epoch = epochs.value.find((e) => isSameDay(e.from, baseDateObj));
  return (epoch && scheduleData.data[epoch.dataKey]?.rotationCycleLength) || 0;
}

const nextBaseDateStr = computed(() => {
  if (!nextBaseDate.value?.isValid?.()) return null;
  if (!defaultBaseDate.value?.isValid?.()) return null;
  if (
    formatAsISODate(nextBaseDate.value) ===
    formatAsISODate(defaultBaseDate.value)
  )
    return null;
  return formatAsISODate(nextBaseDate.value);
});

// The month grid starts and ends in the neighbouring months; its middle day
// is always in the month being shown.
const visibleMonth = computed(() => {
  const { start, end } = viewRange.value;
  if (!start || !end) return null;
  const from = createDate(start);
  return from.add(Math.floor(createDate(end).diff(from, "day") / 2), "day");
});

const positionOptions = computed(() => {
  return Array.from({ length: rotationCycleLength.value }, (_, i) => ({
    value: i + 1,
    text: String(i + 1),
  }));
});

const initialDate = computed(() => {
  if (!activeBaseDate.value) return undefined;

  const currentDay = today();
  return isSameOrAfter(activeBaseDate.value, currentDay)
    ? toDate(activeBaseDate.value)
    : toDate(currentDay);
});

const startPosition = ref(undefined);
// p= from a URL whose generation can no longer be opened (e.g. a home-screen
// shortcut made before a new コマ位置表). The page then falls back to the saved
// position, which may be someone else's for users who keep one shortcut per
// colleague, so say so instead of showing it silently.
const staleLinkPosition = ref(null);

function navigateCalendarTo(dateObj) {
  if (isSameOrAfter(dateObj, today())) {
    calendarRef.value?.gotoDate(toDate(dateObj));
  } else {
    calendarRef.value?.gotoDate(toDate(today()));
  }
  if (viewRange.value.start && viewRange.value.end) {
    generateCalendarEvents(viewRange.value.start, viewRange.value.end);
  }
}

function syncCalendarUrl({ push = false } = {}) {
  if (!selectedBaseDate.value) {
    clearCalendarUrl();
    return;
  }
  const hasPosition = Number.isInteger(startPosition.value);
  writeCalendarUrl(
    {
      position: hasPosition ? startPosition.value : null,
      baseDate: selectedBaseDate.value,
    },
    { push },
  );
}

function switchBaseDate(dateObj, dateStr) {
  staleLinkPosition.value = null;
  updateActiveBaseDate(dateObj);
  selectedBaseDate.value = dateStr;
  const restored = loadCalendarPositionFor(dateStr);
  const num = Number.isInteger(restored) ? restored : undefined;
  startPosition.value = num;
  setStartPosition(num);
  saveCalendarSelection(dateStr, num ?? null);
  navigateCalendarTo(dateObj);
  // 版（新/旧）の切替もユーザー操作なので履歴に積み、「戻る」で復帰できるようにする。
  syncCalendarUrl({ push: true });
}

function switchToNextBaseDate() {
  switchBaseDate(createDate(nextBaseDateStr.value), nextBaseDateStr.value);
}

function switchToDefaultBaseDate() {
  if (!defaultBaseDate.value) return;
  switchBaseDate(defaultBaseDate.value, formatAsISODate(defaultBaseDate.value));
}

function handlePositionChange(newPosition) {
  const positionValue = parseInt(newPosition, 10);
  staleLinkPosition.value = null;
  startPosition.value = positionValue;
  setStartPosition(positionValue);

  if (selectedBaseDate.value) {
    saveCalendarSelection(selectedBaseDate.value, positionValue);
    // 他人のコマ位置を覗いたとき履歴に積み、「戻る」で自分の表示へ復帰できるようにする。
    syncCalendarUrl({ push: true });
  }
}

function handleDatesSet({ start, end }) {
  viewRange.value = { start, end };
  generateCalendarEvents(start, end);
}

function handleEditFromList(dateStr) {
  calendarRef.value?.gotoDate(dateStr);
  calendarRef.value?.openEditForDate(dateStr);
}

function handleEditedChanged() {
  if (viewRange.value.start && viewRange.value.end) {
    generateCalendarEvents(viewRange.value.start, viewRange.value.end);
  }
}

function validStartNumberOrNull(raw, cycleLength) {
  const n = parseInt(raw, 10);
  if (isNaN(n) || n < 1 || n > cycleLength) return null;
  return n;
}

function isValidBaseDate(baseDateStr, validBaseDates) {
  if (!baseDateStr) return null;
  const dateObj = createDate(baseDateStr);
  if (!dateObj.isValid()) return null;
  if (validBaseDates.some((d) => d && isSameDay(d, dateObj))) return dateObj;
  return null;
}

function applyDefaultBaseDate() {
  if (!defaultBaseDate.value) {
    console.error("URLパラメータに基準日が含まれていません");
    return false;
  }
  updateActiveBaseDate(defaultBaseDate.value);
  selectedBaseDate.value = formatAsISODate(defaultBaseDate.value);
  setStartPosition(undefined);
  startPosition.value = undefined;
  return true;
}

async function initialize() {
  try {
    const result = await initializeApp({
      scheduleData,
      config,
      eventConfig,
    });

    if (!result) {
      alert(INIT_FAILED);
      return false;
    }

    const validBaseDates = [defaultBaseDate.value, nextBaseDate.value].filter(
      Boolean,
    );

    const link = readCanonicalCalendar();
    if (link.position != null && !resolveLinkedBaseDate(link.baseDate)) {
      staleLinkPosition.value = link.position;
    }
    let applied = applyFromCanonical();
    if (!applied) applied = applyFromStorage(validBaseDates);
    if (!applied) applied = applyDefaultBaseDate();

    syncCalendarUrl();
    return applied;
  } catch (error) {
    console.error(INIT_FAILED, error);
    alert(INIT_FAILED);
    return false;
  }
}

function applyFromCanonical({ navigate = false } = {}) {
  const { position, baseDate } = readCanonicalCalendar();
  if (position == null && baseDate == null) return false;

  // p= は b= の世代のコマ番号。別の世代へ流用すると、もっともらしい別人の
  // 勤務を黙って表示・保存してしまうので、解決できなければ URL ごと捨てる。
  const targetBaseDate = resolveLinkedBaseDate(baseDate);
  if (!targetBaseDate) return false;

  const isoBaseDate = formatAsISODate(targetBaseDate);
  // p= はこれから適用する対象 epoch（targetBaseDate）のサイクル長で検証する
  // — 呼び出し時点でまだ active な（別の）epoch のサイクル長ではない。
  const cycleLength = rotationCycleLengthForBaseDate(targetBaseDate);
  const validUrlNum =
    position != null ? validStartNumberOrNull(position, cycleLength) : null;
  const fallbackNum = loadCalendarPositionFor(isoBaseDate);
  const num =
    validUrlNum ?? (Number.isInteger(fallbackNum) ? fallbackNum : null);

  updateActiveBaseDate(targetBaseDate);
  selectedBaseDate.value = isoBaseDate;
  setStartPosition(num ?? undefined);
  startPosition.value = num ?? undefined;
  if (Number.isInteger(num)) {
    saveCalendarSelection(isoBaseDate, num);
  }
  // popstate（戻る/進む）からの再適用ではカレンダーの表示位置も移動させる。
  if (navigate) {
    navigateCalendarTo(targetBaseDate);
  }
  return true;
}

function applyFromStorage(validBaseDates) {
  const stored = loadCalendarSelection();
  if (!stored) return false;

  const dateObj = isValidBaseDate(stored.baseDate, validBaseDates);
  if (!dateObj) {
    clearCalendarSelection();
    return false;
  }

  // 保存されていた startNumber は「その baseDate（= 対象 epoch）」のサイクル長
  // で検証する。
  const cycleLength = rotationCycleLengthForBaseDate(dateObj);
  const num = validStartNumberOrNull(stored.startNumber, cycleLength);
  updateActiveBaseDate(dateObj);
  selectedBaseDate.value = formatAsISODate(dateObj);
  setStartPosition(num ?? undefined);
  startPosition.value = num ?? undefined;
  return true;
}

watch(activeBaseDate, (newBaseDate) => {
  if (newBaseDate) {
    selectedBaseDate.value = formatAsISODate(newBaseDate);
  }
});

watch(computedStartPosition, (newValue) => {
  if (newValue && newValue !== startPosition.value) {
    startPosition.value = newValue;
  }
});

// 「戻る」「進む」でURLが変わったとき、canonical URL を読み直してカレンダーへ反映する。
// URL writer は能動的な操作のみ pushState で履歴を積むので、ここで対の reader を用意する。
function handlePopState() {
  if (!isCalendarRoute()) return;
  const applied = applyFromCanonical({ navigate: true });
  if (!applied) {
    // b も p も無い（または解決できない世代の）エントリへ戻った場合。
    if (applyDefaultBaseDate() && defaultBaseDate.value) {
      navigateCalendarTo(defaultBaseDate.value);
    }
  }
}

onMounted(async () => {
  await initialize();
  window.addEventListener("popstate", handlePopState);
});

onUnmounted(() => {
  window.removeEventListener("popstate", handlePopState);
});
</script>

<style scoped>
.stale-link-note {
  margin: 0 0 var(--spacing-sm);
  padding: var(--spacing-sm) var(--spacing-md);
  border: 1px solid var(--error-color);
  border-radius: var(--border-radius-md);
  background: rgba(239, 68, 68, 0.08);
  color: var(--text-color);
  font-size: 0.9em;
  line-height: 1.5;
}

.loading-placeholder {
  min-height: 400px;
}
</style>
