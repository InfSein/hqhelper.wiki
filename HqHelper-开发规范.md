> [!IMPORTANT]  
> 下述规范适用于此仓库的所有提交。
>
> Following specifications apply to all `commit`.

# Vue 文件规范

1. 使用如下总体结构：
```vue
<script setup lang="ts">
</script>

<template>
  <div />
</template>

<style scoped>
</style>
```
2. 引用顺序: `引用vue-引用naiveui-引用图标-引用自定组件-引用其他`


# Commit 规范：`Angular`

```
<type, 必填>: <subject，必填>
// 空一行
<body，可省略>
// 空一行
<footer，可省略>
```

## `type` 列表

1. `feat`：增加新的特征
2. `fix`：修复`bug`
3. `build`：对构建系统或者外部依赖项进行了修改
4. `temp`：(村规) 在未发版前对同版本内之前的feat/fix提交进行优化/修复/调整
5. `docs`：对文档进行了修改
6. `pref`：提高性能的代码更改
7. `refactor`：既不是修复`bug`也不是添加特征的代码重构
8. `style`：不影响代码含义的修改，比如空格、格式化、缺失的分号等
9. `test`：增加确实的测试或者矫正已存在的测试