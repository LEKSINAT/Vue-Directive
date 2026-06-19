<template>
  <div class="base-card">
    <header v-if="$slots.header" class="card-header">
      <slot name="header" />
    </header>

    <main class="card-body">
      <slot />
    </main>
  </div>
</template>

<style scoped>
.base-card {
  border: 1px solid #e0e7ff;
  border-radius: 14px;
  padding: 16px;
  margin-bottom: 12px;
  background-color: #ffffff;
  box-shadow: 0 8px 22px rgba(15, 23, 42, 0.07);
}

.card-header {
  border-bottom: 1px solid #edf2f7;
  padding-bottom: 8px;
  margin-bottom: 12px;
}
</style>
