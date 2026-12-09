<template>
  <div ref="wrapperRef">
    <q-input
      v-model="displayValue"
      :label="label"
      :placeholder="placeholder"
      :dense="dense"
      :outlined="outlined"
      :clearable="clearable"
      :readonly="true"
      :error="!!errorMessage"
      :error-message="errorMessage"
      v-bind="$attrs"
      @click="togglePopup"
    >
      <template #append>
        <q-icon
          :id="iconName"
          class="cursor-pointer"
          @click.stop="togglePopup"
        />
      </template>
    </q-input>

    <q-menu
      v-model="showPopup"
      :target="wrapperRef"
      no-parent-event
      :disable-parent-pointer-events="false"
      class="cdate-popup"
    >
      <q-card class="q-pa-sm" style="min-width: 300px">
        <q-date
          v-if="mode !== 'time'"
          v-model="dateValue"
          :mask="dateMask"
          :first-day-of-week="firstDayOfWeek"
          :minimal="false"
          @update:model-value="onPartChange"
        />
        <q-separator v-if="mode === 'datetime'" />
        <q-time
          v-if="mode !== 'date'"
          v-model="timeValue"
          :mask="timeMask"
          @update:model-value="onPartChange"
        />
        <div class="row justify-end q-mt-sm">
          <q-btn
            label="确定"
            color="primary"
            size="sm"
            @click="confirm"
          />
          <q-btn
            label="取消"
            size="sm"
            class="q-ml-xs"
            @click="showPopup = false"
          />
        </div>
      </q-card>
    </q-menu>
  </div>
</template>

<script setup lang="ts">
import { useField } from "vee-validate";
import { FORM_CELL_CONTEXT_KEY, type FormCellContext } from "./fv";

const props = withDefaults(
  defineProps<{
    id: string;
    modelValue?: string | Date;
    label?: string;
    mode?: "date" | "time" | "datetime";
    dateMask?: string;
    timeMask?: string;
    firstDayOfWeek?: string | number;
    placeholder?: string;
    dense?: boolean;
    outlined?: boolean;
    clearable?: boolean;
    initialValue?: unknown;
    rules?: unknown;
  }>(),
  {
    label: "",
    mode: "date",
    dateMask: "YYYY-MM-DD",
    timeMask: "HH:mm",
    firstDayOfWeek: 1,
    placeholder: "",
    dense: false,
    outlined: true,
    clearable: false,
    initialValue: undefined,
    rules: undefined,
  },
);

const emit = defineEmits<{
  (e: "update:modelValue", value: string | Date): void;
}>();

const formContext = inject(
  FORM_CELL_CONTEXT_KEY,
  null as FormCellContext<any> | null,
);

const { value, errorMessage, handleChange } = useField(
  props.id,
  props.rules as any,
  {
    initialValue: props.initialValue,
  },
);

const syncFromContext = () => {
  try {
    const cell = formContext?.getCell?.(props.id as any);
    const candidate = cell?.currentValue ?? cell?.originalValue;
    if (candidate !== undefined && candidate !== null) {
      parseValue(candidate);
      handleChange(candidate as never);
    }
  } catch (e) {
    // noop
  }
};

onMounted(() => {
  syncFromContext();
});

const wrapperRef = ref();
const showPopup = ref(false);

const dateValue = ref<string>("");
const timeValue = ref<string>("");

const getDatePart = (date: Date): string =>
  `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, "0")}-${String(
    date.getDate(),
  ).padStart(2, "0")}`;

const getTimePart = (date: Date): string =>
  `${String(date.getHours()).padStart(2, "0")}:${String(
    date.getMinutes(),
  ).padStart(2, "0")}`;

const iconName = computed(() => {
  if (props.mode === "time") return "access_time";
  return "event";
});

const parseValue = (raw: unknown) => {
  if (raw === null || raw === undefined || raw === "") {
    dateValue.value = "";
    timeValue.value = "";
    return;
  }

  let str: string;
  if (raw instanceof Date) {
    if (Number.isNaN(raw.getTime())) {
      dateValue.value = "";
      timeValue.value = "";
      return;
    }
    const dateStr = getDatePart(raw);
    const timeStr = getTimePart(raw);
    if (props.mode === "date") {
      str = dateStr;
    } else if (props.mode === "time") {
      str = timeStr;
    } else {
      str = `${dateStr} ${timeStr}`;
    }
  } else {
    str = String(raw);
    const zonedDateTime = str.match(
      /^(\d{4}-\d{2}-\d{2})[T ](.+)(Z|[+-]\d{2}:?\d{2})$/i,
    );
    if (zonedDateTime) {
      const date = new Date(str.replace(" ", "T"));
      if (!Number.isNaN(date.getTime())) {
        str = `${getDatePart(date)} ${getTimePart(date)}`;
      }
    }
  }

  const [datePart = "", timePart = ""] = str.split(/[ T]/);
  if (props.mode === "date") {
    dateValue.value = datePart;
    timeValue.value = "";
  } else if (props.mode === "time") {
    dateValue.value = "";
    timeValue.value = timePart || datePart;
  } else {
    dateValue.value = datePart;
    timeValue.value = timePart;
  }
};

const combineValue = (): string => {
  if (props.mode === "date") return dateValue.value;
  if (props.mode === "time") return timeValue.value;
  return [dateValue.value, timeValue.value].filter(Boolean).join(" ");
};

const displayValue = computed<string>({
  get: () => {
    if (!dateValue.value && !timeValue.value) return "";
    if (props.mode === "date") return dateValue.value;
    if (props.mode === "time") return timeValue.value;
    return [dateValue.value, timeValue.value].filter(Boolean).join(" ");
  },
  set: (val: string) => {
    if (!val) {
      dateValue.value = "";
      timeValue.value = "";
      commit();
    }
  },
});

const commit = () => {
  const combined = combineValue();
  let output: string | Date = combined;

  if (props.mode === "date") {
    output = dateValue.value;
  } else if (props.mode === "datetime") {
    output =
      dateValue.value && timeValue.value
        ? new Date(`${dateValue.value}T${timeValue.value}`)
        : combined;
  }

  handleChange(output as never);
  formContext?.setCellValue?.(props.id, output as never);
  emit("update:modelValue", output as never);
};

const onPartChange = () => {
  if (props.mode !== "datetime") {
    commit();
    showPopup.value = false;
  }
};

const confirm = () => {
  commit();
  showPopup.value = false;
};

const togglePopup = () => {
  parseValue(value.value);
  showPopup.value = !showPopup.value;
};

parseValue(value.value);

watch(
  () => value.value,
  (newValue) => {
    parseValue(newValue);
    formContext?.setCellValue?.(props.id, newValue as never);
  },
  { immediate: true },
);

watch(showPopup, (open) => {
  if (open) {
    nextTick(() => parseValue(value.value));
  }
});

defineExpose({
  value,
  errorMessage,
});
</script>