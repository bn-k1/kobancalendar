<!-- src/components/PayPeriodSummary.vue -->
<template>
  <div v-if="summary" class="pay-period-summary">
    <p class="pay-period-totals">
    {{ summary.label }}<br />
    拘束 {{ formatMinutes(summary.binding) }}・超勤
    {{ formatMinutes(summary.overtime) }}・中休
    {{ formatMinutes(summary.midBreak) }}・深夜ポイント {{ summary.nightPoints }}P
    <button
      v-if="summary.unknownOvertime.length"
      type="button"
      class="unknown-toggle"
      :aria-expanded="isUnknownOpen"
      @click="isUnknownOpen = !isUnknownOpen"
    >
      超勤が分からない日 {{ summary.unknownOvertime.length }}日
      {{ isUnknownOpen ? "▼" : "▶" }}
    </button>
    <span v-if="summary.noTableDays" class="pay-period-note"
      >（表の期間外 {{ summary.noTableDays }}日）</span
    >
    <span class="pay-period-note">（実験中）</span>
    </p>
    <ul
      v-if="isUnknownOpen && summary.unknownOvertime.length"
      class="unknown-list"
    >
      <li v-for="item in summary.unknownOvertime" :key="item.dateStr">
        <span class="unknown-text"
          >{{ formatAsDisplayDate(item.dateStr) }}({{
            getWeekdayName(item.dateStr)
          }}) {{ item.subject }}</span
        >
        <button
          v-if="item.isEdited"
          type="button"
          class="unknown-edit-btn"
          @click="emit('edit', item.dateStr)"
        >
          超勤を入れる
        </button>
        <span v-else class="pay-period-note">表に超勤なし</span>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { computed, ref } from "vue";
import { formatAsDisplayDate, getWeekdayName } from "@/utils/date";
import {
  usePayPeriod,
  payPeriodClosingIn,
  formatMinutes,
} from "@/composables/usePayPeriod";

const props = defineProps({
  // Any day in the month the calendar is showing.
  month: {
    type: Object,
    default: null,
  },
  startPosition: {
    type: Number,
    default: null,
  },
});

const emit = defineEmits(["edit"]);
const { summarizePeriod, periodHasMetrics } = usePayPeriod();
const isUnknownOpen = ref(false);

const summary = computed(() => {
  if (!props.month || !Number.isInteger(props.startPosition)) return null;
  const period = payPeriodClosingIn(props.month);
  if (!periodHasMetrics(period)) return null;
  return {
    label: `${period.end.format("M")}月度（${period.start.format("M/D")} ~ ${period.end.format("M/D")}）`,
    ...summarizePeriod(period),
  };
});
</script>

<style scoped>
.pay-period-summary {
  margin: var(--spacing-sm) 0 var(--spacing-md);
  padding: 0 var(--spacing-xs);
  font-size: 0.9em;
  line-height: 1.6;
}

.pay-period-totals {
  margin: 0;
}

.unknown-toggle {
  display: inline;
  min-height: unset;
  padding: 0 0.2em;
  border: none;
  background: transparent;
  color: var(--primary-color);
  font-size: inherit;
  text-decoration: underline;
  cursor: pointer;
  box-shadow: none;
}

.unknown-toggle:hover {
  transform: none;
  box-shadow: none;
}

.unknown-list {
  list-style: none;
  margin: var(--spacing-xs) 0 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.unknown-list li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--spacing-sm);
}

.unknown-text {
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.unknown-edit-btn {
  background-color: var(--primary-color);
  color: var(--on-primary);
  height: 28px;
  min-height: unset;
  padding: 0 0.7rem;
  border-radius: 14px;
  font-size: 0.8rem;
  border: none;
  cursor: pointer;
  flex-shrink: 0;
  box-shadow: none;
}

.unknown-edit-btn:hover {
  background-color: var(--primary-light);
  transform: none;
  box-shadow: none;
}

.pay-period-note {
  color: var(--text-muted);
}
</style>
