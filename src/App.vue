<script setup>
import MgHeader from "./components/MgHeader.vue";
import MgList from "./components/MgList.vue";
import MgDetail from "./components/MgDetail.vue";
import { RouterView } from "vue-router";
import PiniaTest from "./components/PiniaTest.vue";
</script>

<template>
  <PiniaTest />
  <MgHeader />
  <div class="main">
    <!-- RouterView: 현재 라우트 컴포넌트를 어디에 렌더링 할지 위치를 지정해주는 컴포넌트 -->
    <RouterView />
  </div>
</template>

<style scoped>
.main {
  /* 교차축은 콘텐츠를 가지는 크기만 가지려는 성질을 가짐 */
  display: flex;
  flex-direction: column;
  align-items: center;
}
</style>
