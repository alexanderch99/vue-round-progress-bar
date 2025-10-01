<script setup>
  import { reactive } from "vue";
  import RoundProgressBar from "./components/RoundProgressBar.vue";
  import ButtonMain from "./components/UI/ButtonMain.vue";

  const progressOne = reactive({
    value: 0,
    completed: false,
    warn: false,
    err: false,
    started: false,
  });

  const progressTwo = reactive({
    value: 0,
    completed: false,
    warn: false,
    err: false,
    started: false,
  });

  const progressThree = reactive({
    value: 0,
    completed: false,
    warn: false,
    err: false,
    started: false,
  });

  function animateProgress(duration = 5000, limit = 100, targetProgress) {
    return new Promise((resolve, reject) => {
      let progress = null;
      const start = performance.now();

      function frame(now) {
        progress = Math.min((now - start) / duration, 1);
        let value = Math.floor(progress * 100);

        if (value < 0) value = 0;

        targetProgress.value = value;

        if (progress < 1 && targetProgress.value < limit) {
          requestAnimationFrame(frame);
        } else {
          resolve(1);
        }
      }

      requestAnimationFrame(frame);
    });
  }

  function resetProgress(progress) {
    progress.value = 0;
    progress.completed = false;
    progress.warn = false;
    progress.err = false;
    progress.started = false;
  }

  async function animateProgressWithSuccess() {
    try {
      resetProgress(progressOne);
      progressOne.started = true;
      await animateProgress(3000, 100, progressOne);
      progressOne.completed = true;
    } catch (error) {
      progressOne.err = true;
      console.log(error);
    } finally {
      progressOne.started = false;
    }
  }

  async function animateProgressWithWarn() {
    try {
      resetProgress(progressTwo);
      progressTwo.started = true;
      await animateProgress(4000, 25, progressTwo);
      progressTwo.warn = true;
    } catch (error) {
      progressTwo.err = true;
      console.log(error);
    } finally {
      progressTwo.started = false;
    }
  }

  async function animateProgressWithErr() {
    try {
      resetProgress(progressThree);
      progressThree.started = true;
      await animateProgress(5000, 60, progressThree);
      throw new Error("test error");
    } catch (error) {
      progressThree.err = true;
      console.log(error);
    } finally {
      progressThree.started = false;
    }
  }
</script>

<template>
  <div class="container">
    <div class="progress">
      <div class="progress__item">
        <RoundProgressBar
          :progress="progressOne.value"
          :completed="progressOne.completed"
          :warn="progressOne.warn"
          :err="progressOne.err"
        />
        <ButtonMain
          class="progress__button"
          :disabled="progressOne.started"
          @click="animateProgressWithSuccess"
          >Завершить успешно</ButtonMain
        >
      </div>
      <div class="progress__item">
        <RoundProgressBar
          :progress="progressTwo.value"
          :completed="progressTwo.completed"
          :warn="progressTwo.warn"
          :err="progressTwo.err"
        />
        <ButtonMain
          class="progress__button"
          :disabled="progressTwo.started"
          @click="animateProgressWithWarn"
          >Завершить с варном</ButtonMain
        >
      </div>
      <div class="progress__item">
        <RoundProgressBar
          :progress="progressThree.value"
          :completed="progressThree.completed"
          :warn="progressThree.warn"
          :err="progressThree.err"
        />
        <ButtonMain
          class="progress__button"
          :disabled="progressThree.started"
          @click="animateProgressWithErr"
          >Завершить с ошибкой</ButtonMain
        >
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
  .progress {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    flex-wrap: wrap;
    gap: 50px;

    &__item {
      width: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 20px;
    }

    &__button {
      min-width: 320px;
    }
  }
</style>
