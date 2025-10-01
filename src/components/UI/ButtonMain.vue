<script setup></script>

<template>
  <button class="button-main">
    <div><slot /></div>
  </button>
</template>

<style scoped lang="scss">
  .button-main {
    font: inherit;
    color: inherit;
    background-color: #1e1d24;
    padding: 8px 24px;
    border-radius: 16px;
    cursor: pointer;

    & > div {
      position: relative;
      top: -1px;
    }

    &[disabled] {
      opacity: 0.7;
      cursor: not-allowed;
    }
  }
</style>
