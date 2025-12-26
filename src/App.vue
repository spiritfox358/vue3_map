<script setup>
import {RouterView, useRoute, useRouter} from 'vue-router'
import {ref} from "vue";

const fullscreenRoute = ref(['/trace'])
const route = useRoute()

const router = useRouter()
const goPage = (path) => {
  router.push(path)
}
</script>

<template>
  <div style="display: grid;grid-template-columns: 220px 1fr;">
    <div v-if="!fullscreenRoute.includes(route.path)">
      <el-menu
        style="height: 98vh;"
        default-active="2"
        class="el-menu-vertical-demo"
      >
        <el-sub-menu index="1">
          <template #title>
            <span>Navigator One</span>
          </template>
          <el-menu-item index="1-1" @click="goPage('/table')">item one</el-menu-item>
          <el-menu-item index="1-2">item two</el-menu-item>
          <el-sub-menu index="1-4">
            <template #title>item four</template>
            <el-menu-item index="1-4-1">item one</el-menu-item>
          </el-sub-menu>
        </el-sub-menu>
        <el-menu-item index="2">
          <el-icon>
            <icon-menu/>
          </el-icon>
          <span>Navigator Two</span>
        </el-menu-item>
        <el-menu-item index="4">
          <el-icon>
            <setting/>
          </el-icon>
          <span>Navigator Four</span>
        </el-menu-item>
      </el-menu>
    </div>
    <div>
      <RouterView/>
    </div>
  </div>
</template>

<style scoped>

</style>
