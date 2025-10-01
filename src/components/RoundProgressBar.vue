<script setup>
  import { computed } from "vue";
  import CheckIcon from "./svg/CheckIcon.vue";
  import ErrorIcon from "./svg/ErrorIcon.vue";
  import WarnIcon from "./svg/WarnIcon.vue";

  const { progress, completed, warn, err } = defineProps({
    progress: {
      type: [Number, String],
      required: true,
      default: 1,
      validator(value) {
        return value >= 0 && value < 101;
      },
    },
    completed: {
      type: Boolean,
      required: true,
      default: false,
    },
    warn: {
      type: Boolean,
      required: true,
      default: false,
    },
    err: {
      type: Boolean,
      required: true,
      default: false,
    },
  });

  const strokeColor = computed(() => {
    if (!completed && !warn && !err) {
      return `rgba(${173 - progress},
      ${Math.min(216 - progress)},
      ${Math.min(255, 230 + progress)},
      0.${Math.max(progress, 50)})`;
    }

    return completed
      ? "rgb(110, 110, 255)"
      : warn
      ? "orange"
      : err
      ? "red"
      : "lightblue";
  });
</script>

<template>
  <div class="round-progress-bar">
    <svg
      viewBox="0 0 36 36"
      class="round-progress-bar__progress"
    >
      <circle
        class="round-progress-bar__background"
        cx="18"
        cy="18"
        r="16"
        stroke="darkslategray"
        stroke-width="1.5"
        fill="none"
      />
      <circle
        class="round-progress-bar__circle"
        cx="18"
        cy="18"
        r="16"
        :stroke="strokeColor"
        stroke-width="1.5"
        fill="none"
        stroke-dasharray="100"
        :stroke-dashoffset="100 - progress"
        stroke-linecap="round"
      />
    </svg>
    <div class="round-progress-bar__value">
      <Transition
        name="fade-out-in"
        mode="out-in"
      >
        <div v-if="completed">
          <CheckIcon class="round-progress-bar__icon" />
        </div>
        <div v-else-if="warn">
          <WarnIcon class="round-progress-bar__icon" />
        </div>
        <div v-else-if="err">
          <ErrorIcon class="round-progress-bar__icon" />
        </div>
        <div v-else-if="!warn && !err">{{ progress }}%</div>
      </Transition>
    </div>
  </div>
</template>

<style scoped lang="scss">
  .round-progress-bar {
    position: relative;
    width: 200px;
    height: 200px;
    border-radius: 50%;
    transition: all 0.3s ease;

    &__circle {
      transform: rotate(-90deg);
      transform-origin: 50% 50%;
      transition: all 0.1s ease;
    }

    &__value {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      font-size: 24px;
      line-height: 24px;
      color: rgb(110, 150, 255);
    }

    &__icon {
      width: 40px;
      height: 40px;
    }
  }
</style>
