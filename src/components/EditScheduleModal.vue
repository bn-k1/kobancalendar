<!-- src/components/EditScheduleModal.vue -->
<template>
  <div
    id="editScheduleModal"
    class="modal"
    :class="{ hidden: !show }"
    @click="closeModalOnOutsideClick"
  >
    <div class="modal-content edit-modal-content">
      <h3 class="modal-title">{{ modalTitle }}</h3>

      <div class="edit-form">
        <!-- Subject selector -->
        <div v-if="!isCustomSelected" class="form-group">
          <label for="editSubject">予定名:</label>
          <select
            id="editSubject"
            v-model="selectedSubject"
            class="edit-select"
            @change="handleSubjectChange"
          >
            <option value="" disabled>予定を選択</option>
            <option
              v-for="option in scheduleSubjectOptions"
              :key="option.subject"
              :value="option.subject"
            >
              {{ option.subject }}
            </option>
            <optgroup
              v-if="userSubjectOptions.length"
              label="自分で入力した予定"
            >
              <option
                v-for="option in userSubjectOptions"
                :key="option.subject"
                :value="option.subject"
              >
                {{ option.subject }}
              </option>
            </optgroup>
          </select>
          <button
            v-if="!isCustomSelected"
            type="button"
            class="custom-toggle-btn"
            @click="enterCustomMode"
          >
            ✏ 自分で入力
          </button>
        </div>

        <!-- Time display (read-only, auto-filled) -->
        <div
          v-if="selectedSubject && !isCustomSelected"
          class="form-group time-display"
        >
          <div class="time-info">
            <span class="time-label">開始:</span>
            <span class="time-value">{{ selectedStartTime || "なし" }}</span>
          </div>
          <div class="time-info">
            <span class="time-label">終了:</span>
            <span class="time-value">{{ selectedEndTime || "なし" }}</span>
          </div>
        </div>

        <!-- Custom inputs -->
        <div v-if="isCustomSelected" class="custom-inputs">
          <div class="form-group">
            <label for="customSubject">予定名:</label>
            <input
              id="customSubject"
              v-model="customSubject"
              type="text"
              class="edit-input"
              placeholder="予定名を入力"
            />
            <button
              type="button"
              class="custom-toggle-btn"
              @click="exitCustomMode"
            >
              📋 選んで入力
            </button>
          </div>
          <div class="form-group time-inputs">
            <label>開始時間:</label>
            <div class="time-select-group">
              <select v-model="customStartHour" class="edit-select">
                <option value="">--</option>
                <option v-for="h in hourOptions" :key="h" :value="h">
                  {{ h }}
                </option>
              </select>
              <span class="time-separator">:</span>
              <select v-model="customStartMinute" class="edit-select">
                <option value="">--</option>
                <option v-for="m in minuteOptions" :key="m" :value="m">
                  {{ m }}
                </option>
              </select>
            </div>
          </div>
          <div class="form-group time-inputs">
            <label>終了時間:</label>
            <div class="time-select-group">
              <select v-model="customEndHour" class="edit-select">
                <option value="">--</option>
                <option v-for="h in hourOptions" :key="h" :value="h">
                  {{ h }}
                </option>
              </select>
              <span class="time-separator">:</span>
              <select v-model="customEndMinute" class="edit-select">
                <option value="">--</option>
                <option v-for="m in minuteOptions" :key="m" :value="m">
                  {{ m }}
                </option>
              </select>
            </div>
          </div>
          <div
            v-for="field in durationFields"
            :key="field.key"
            class="form-group time-inputs"
          >
            <label>{{ field.label }}（任意）:</label>
            <div class="time-select-group">
              <select v-model="durations[field.key].hour" class="edit-select">
                <option value="">--</option>
                <option v-for="h in durationHourOptions" :key="h" :value="h">
                  {{ h }}
                </option>
              </select>
              <span class="time-separator">:</span>
              <select v-model="durations[field.key].minute" class="edit-select">
                <option value="">--</option>
                <option v-for="m in minuteOptions" :key="m" :value="m">
                  {{ m }}
                </option>
              </select>
            </div>
          </div>
        </div>

        <p v-if="metricsText" class="metrics-line">{{ metricsText }}</p>

        <!-- Note / 備考 (not shown on calendar) -->
        <div class="form-group">
          <label for="editNote">備考:</label>
          <textarea
            id="editNote"
            v-model="note"
            class="edit-input edit-textarea"
            rows="3"
            placeholder="メモ（カレンダーには表示されません）"
          ></textarea>
        </div>

        <!-- Action buttons -->
        <div class="modal-actions">
          <button
            v-if="isEdited"
            class="remove-btn"
            @click="$emit('remove', date)"
          >
            削除
          </button>
          <button class="cancel-btn" @click="$emit('close')">キャンセル</button>
          <button class="save-btn" :disabled="!canSave" @click="handleSave">
            保存
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, watch } from "vue";
import { formatAsDisplayDate, getWeekdayName, createDate } from "@/utils/date";
import { useSchedule } from "@/composables/useSchedule";
import { useEditedSchedules } from "@/composables/useEditedSchedules";
import {
  formatMinutes,
  bindingMinutes,
  usePayPeriod,
} from "@/composables/usePayPeriod";

const props = defineProps({
  show: {
    type: Boolean,
    default: false,
  },
  date: {
    type: [String, Object],
    default: null,
  },
  dayType: {
    type: String,
    default: "weekday",
  },
  currentSchedule: {
    type: Object,
    default: () => ({}),
  },
  isEdited: {
    type: Boolean,
    default: false,
  },
});

const emit = defineEmits(["close", "save", "remove"]);

const { scheduleDataForDate, lookupMetrics } = useSchedule();
const { editLacksOvertime } = usePayPeriod();
const { savedSubjectOptions } = useEditedSchedules();

const selectedSubject = ref("");
const selectedStartTime = ref("");
const selectedEndTime = ref("");
const customSubject = ref("");
const customStartHour = ref("");
const customStartMinute = ref("");
const customEndHour = ref("");
const customEndMinute = ref("");
const isCustomSelected = ref(false);
const note = ref("");
// Hand-typed 超勤 / 中休 for 自分で入力; blank means "take the table's, if any".
const durations = reactive({
  overtime: { hour: "", minute: "" },
  midBreak: { hour: "", minute: "" },
});
const durationFields = [
  { key: "overtime", label: "超勤" },
  { key: "midBreak", label: "中休" },
];

const hourOptions = Array.from({ length: 24 }, (_, i) =>
  String(i).padStart(2, "0"),
);
const minuteOptions = Array.from({ length: 60 }, (_, i) =>
  String(i).padStart(2, "0"),
);
const durationHourOptions = Array.from({ length: 13 }, (_, i) => String(i));

function combineTime(hour, minute) {
  if (!hour || !minute) return "";
  return `${hour}:${minute}`;
}

function splitTime(value) {
  if (!value || !/^\d{2}:\d{2}$/.test(value)) return ["", ""];
  return value.split(":");
}

/** {hour, minute} selects → minutes; a blank half counts as 0, both blank → undefined. */
function durationMinutes({ hour, minute }) {
  if (hour === "" && minute === "") return undefined;
  return Number(hour || 0) * 60 + Number(minute || 0);
}

function setDuration(key, minutes) {
  durations[key].hour = Number.isInteger(minutes)
    ? String(Math.floor(minutes / 60))
    : "";
  durations[key].minute = Number.isInteger(minutes)
    ? String(minutes % 60).padStart(2, "0")
    : "";
}

function clearDurations() {
  setDuration("overtime", undefined);
  setDuration("midBreak", undefined);
}

// Only 自分で入力 carries hand-typed values; a picked subject uses the table.
const typedDurations = computed(() =>
  isCustomSelected.value
    ? {
        overtime: durationMinutes(durations.overtime),
        midBreak: durationMinutes(durations.midBreak),
      }
    : {},
);

// 拘束・超・中休・深夜P of what the form currently holds; 超 is only known
// when typed in or when subject and times are exactly a cell of that day's table.
const metricsText = computed(() => {
  const [subject, startTime, endTime] = isCustomSelected.value
    ? [
        customSubject.value.trim(),
        combineTime(customStartHour.value, customStartMinute.value),
        combineTime(customEndHour.value, customEndMinute.value),
      ]
    : [selectedSubject.value, selectedStartTime.value, selectedEndTime.value];
  if (!props.date || !startTime || !endTime) return "";
  const metrics = {
    ...lookupMetrics(props.date, subject, startTime, endTime),
  };
  const typed = typedDurations.value;
  if (typed.overtime !== undefined) metrics.overtime = typed.overtime;
  if (typed.midBreak !== undefined) metrics.midBreak = typed.midBreak;
  return [
    `拘束 ${formatMinutes(bindingMinutes(startTime, endTime))}`,
    `超勤 ${metrics.overtime === undefined ? "—" : formatMinutes(metrics.overtime)}`,
    metrics.midBreak && `中休 ${formatMinutes(metrics.midBreak)}`,
    metrics.nightPoints && `深夜ポイント ${metrics.nightPoints}P`,
  ]
    .filter(Boolean)
    .join(" / ");
});

const canSave = computed(() => {
  if (isCustomSelected.value) {
    return customSubject.value.trim() !== "";
  }
  return selectedSubject.value !== "" || note.value.trim() !== "";
});

const modalTitle = computed(() => {
  if (!props.date) return "予定を編集";
  const dateObj = createDate(props.date);
  return `${formatAsDisplayDate(dateObj)}（${getWeekdayName(dateObj)}）`;
});

const scheduleSubjectOptions = computed(() => {
  if (!props.date) return [];

  // Resolve to the data table in effect on the edited date itself — not
  // "today" and not the epoch's first segment — so a date past an in-epoch
  // segment swap offers the subjects actually shown on that date.
  const scheduleData = scheduleDataForDate(props.date);
  if (!scheduleData) return [];

  let dayTypeData;
  switch (props.dayType) {
    case "saturday":
      dayTypeData = scheduleData.saturday || [];
      break;
    case "holiday":
      dayTypeData = scheduleData.holiday || [];
      break;
    default:
      dayTypeData = scheduleData.weekday || [];
  }

  const subjectMap = new Map();
  dayTypeData.forEach((item) => {
    if (item.s && !subjectMap.has(item.s)) {
      subjectMap.set(item.s, {
        subject: item.s,
        startTime: item.sT || "",
        endTime: item.eT || "",
      });
    }
  });

  return Array.from(subjectMap.values()).sort((a, b) =>
    a.subject.localeCompare(b.subject, "ja"),
  );
});

// User-saved subjects (e.g. "飲み会") not found in any day type's table on
// this date — subjects picked from the table itself stay out of this group.
const userSubjectOptions = computed(() => {
  const scheduleData = props.date ? scheduleDataForDate(props.date) : null;
  const tableSubjects = new Set(
    ["weekday", "saturday", "holiday"].flatMap((type) =>
      (scheduleData?.[type] || []).map((item) => item.s),
    ),
  );
  return savedSubjectOptions.value.filter(
    (opt) => !tableSubjects.has(opt.subject),
  );
});

const subjectOptions = computed(() => [
  ...scheduleSubjectOptions.value,
  ...userSubjectOptions.value,
]);

function handleSubjectChange() {
  isCustomSelected.value = false;
  const selected = subjectOptions.value.find(
    (opt) => opt.subject === selectedSubject.value,
  );
  if (selected) {
    selectedStartTime.value = selected.startTime;
    selectedEndTime.value = selected.endTime;
  } else {
    selectedStartTime.value = "";
    selectedEndTime.value = "";
  }
}

// Carry the picked subject and times over, plus the table's 超勤 / 中休, so
// adding or adjusting 超勤 doesn't mean typing the whole shift again.
function enterCustomMode() {
  const subject = selectedSubject.value;
  const startTime = selectedStartTime.value;
  const endTime = selectedEndTime.value;
  const metrics = props.date
    ? lookupMetrics(props.date, subject, startTime, endTime)
    : null;

  isCustomSelected.value = true;
  customSubject.value = subject;
  [customStartHour.value, customStartMinute.value] = splitTime(startTime);
  [customEndHour.value, customEndMinute.value] = splitTime(endTime);
  setDuration("overtime", metrics?.overtime);
  setDuration("midBreak", metrics?.midBreak || undefined);
  selectedSubject.value = "";
  selectedStartTime.value = "";
  selectedEndTime.value = "";
}

function exitCustomMode() {
  isCustomSelected.value = false;
  customSubject.value = "";
  customStartHour.value = "";
  customStartMinute.value = "";
  customEndHour.value = "";
  customEndMinute.value = "";
  clearDurations();
  selectedSubject.value = "";
  selectedStartTime.value = "";
  selectedEndTime.value = "";
}

function handleSave() {
  if (!canSave.value) return;

  const schedule = isCustomSelected.value
    ? {
        subject: customSubject.value.trim(),
        startTime: combineTime(customStartHour.value, customStartMinute.value),
        endTime: combineTime(customEndHour.value, customEndMinute.value),
      }
    : {
        subject: selectedSubject.value,
        startTime: selectedStartTime.value,
        endTime: selectedEndTime.value,
      };

  emit("save", {
    date: props.date,
    subject: schedule.subject,
    startTime: schedule.startTime,
    endTime: schedule.endTime,
    ...typedDurations.value,
    note: note.value,
  });
}

function closeModalOnOutsideClick(event) {
  if (event.target.id === "editScheduleModal") {
    emit("close");
  }
}

watch([() => props.show, () => props.date, subjectOptions], ([newShow]) => {
  if (newShow && props.currentSchedule) {
    const currentSubject = props.currentSchedule.subject || "";
    const matchingOption = subjectOptions.value.find(
      (opt) => opt.subject === currentSubject,
    );
    const isKnownSubject = Boolean(matchingOption);
    // Typed 超勤 / 中休 only live in 自分で入力, so such an edit reopens there;
    // so does a saved shift whose 超勤 is still unknown, to show the blank.
    const isCustomByTime =
      isKnownSubject &&
      ((props.currentSchedule.startTime || "") !==
        (matchingOption.startTime || "") ||
        (props.currentSchedule.endTime || "") !==
          (matchingOption.endTime || "") ||
        props.currentSchedule.overtime !== undefined ||
        props.currentSchedule.midBreak !== undefined ||
        (props.isEdited &&
          editLacksOvertime(props.date, props.currentSchedule)));

    if (currentSubject && (!isKnownSubject || isCustomByTime)) {
      isCustomSelected.value = true;
      selectedSubject.value = "";
      customSubject.value = currentSubject;
      [customStartHour.value, customStartMinute.value] = splitTime(
        props.currentSchedule.startTime || "",
      );
      [customEndHour.value, customEndMinute.value] = splitTime(
        props.currentSchedule.endTime || "",
      );
      setDuration("overtime", props.currentSchedule.overtime);
      setDuration("midBreak", props.currentSchedule.midBreak);
      selectedStartTime.value = "";
      selectedEndTime.value = "";
    } else {
      isCustomSelected.value = false;
      selectedSubject.value = currentSubject;
      selectedStartTime.value =
        matchingOption?.startTime || props.currentSchedule.startTime || "";
      selectedEndTime.value =
        matchingOption?.endTime || props.currentSchedule.endTime || "";
      customSubject.value = "";
      customStartHour.value = "";
      customStartMinute.value = "";
      customEndHour.value = "";
      customEndMinute.value = "";
      clearDurations();
    }
    note.value = props.currentSchedule.note || "";
  } else if (!newShow) {
    isCustomSelected.value = false;
    selectedSubject.value = "";
    selectedStartTime.value = "";
    selectedEndTime.value = "";
    customSubject.value = "";
    customStartHour.value = "";
    customStartMinute.value = "";
    customEndHour.value = "";
    customEndMinute.value = "";
    clearDurations();
    note.value = "";
  }
});
</script>

<style scoped>
.metrics-line {
  margin: 0;
  color: var(--text-muted);
  font-size: 0.9em;
  text-align: center;
}

.edit-modal-content {
  max-width: 400px;
}

.modal-title {
  font-size: 1.3rem;
  color: var(--primary-color);
  margin-bottom: var(--spacing-lg);
  text-align: center;
}

.edit-form {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
}

.form-group label {
  font-weight: var(--font-weight-medium);
  color: var(--gray-700);
  font-size: 0.95rem;
}

.edit-select {
  width: 100%;
  padding: var(--spacing-sm) var(--spacing-md);
  border: 1px solid var(--gray-300);
  border-radius: var(--border-radius-md);
  background-color: var(--background-light);
  color: var(--text-color);
  font-size: 1rem;
}

.edit-input {
  width: 100%;
  padding: var(--spacing-sm) var(--spacing-md);
  border: 1px solid var(--gray-300);
  border-radius: var(--border-radius-md);
  background-color: var(--background-light);
  color: var(--text-color);
  font-size: 1rem;
}

.edit-select:focus {
  border-color: var(--primary-light);
  outline: none;
  box-shadow: 0 0 0 3px rgba(72, 149, 239, 0.3);
}

.edit-input:focus {
  border-color: var(--primary-light);
  outline: none;
  box-shadow: 0 0 0 3px rgba(72, 149, 239, 0.3);
}

.edit-textarea {
  resize: vertical;
  min-height: 3em;
  font-family: inherit;
}

.custom-toggle-btn {
  align-self: flex-end;
  background: transparent;
  border: 1px solid var(--gray-300);
  color: var(--gray-700);
  font-size: 0.85rem;
  padding: 0.2rem 0.6rem;
  border-radius: var(--border-radius-sm);
  cursor: pointer;
  transition:
    background var(--transition-fast),
    color var(--transition-fast),
    border-color var(--transition-fast);
}

.custom-toggle-btn:hover {
  background: var(--primary-color);
  color: var(--on-primary);
  border-color: var(--primary-color);
}

.custom-inputs {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
}

.time-inputs {
  gap: var(--spacing-xs);
}

.time-select-group {
  display: flex;
  align-items: center;
  gap: var(--spacing-xs);
}

.time-select-group .edit-select {
  width: auto;
  flex: 1;
}

.time-separator {
  font-weight: var(--font-weight-medium);
  color: var(--gray-600);
}

.time-display {
  background-color: var(--gray-100);
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: var(--border-radius-md);
  display: flex;
  flex-direction: row;
  gap: var(--spacing-lg);
}

.time-info {
  display: flex;
  align-items: center;
  gap: var(--spacing-xs);
}

.time-label {
  color: var(--gray-600);
  font-size: 0.9rem;
}

.time-value {
  font-weight: var(--font-weight-medium);
  color: var(--text-color);
}

.modal-actions {
  display: flex;
  gap: var(--spacing-md);
  margin-top: var(--spacing-md);
}

.remove-btn,
.cancel-btn,
.save-btn {
  flex: 1;
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: var(--border-radius-md);
  font-weight: var(--font-weight-medium);
  font-size: 1rem;
  cursor: pointer;
}

.cancel-btn {
  background-color: var(--gray-200);
  color: var(--gray-700);
  border: 1px solid var(--gray-300);
}

.cancel-btn:hover {
  background-color: var(--gray-300);
}

.remove-btn {
  background-color: var(--error-color);
  color: var(--text-light);
  border: none;
}

.remove-btn:hover {
  opacity: 0.85;
}

.save-btn {
  background-color: var(--primary-color);
  color: var(--on-primary);
  border: none;
}

.save-btn:hover:not(:disabled) {
  background-color: var(--primary-light);
}

.save-btn:disabled {
  background-color: var(--gray-400);
  cursor: not-allowed;
  opacity: 0.6;
}

.hidden {
  display: none;
}
</style>
