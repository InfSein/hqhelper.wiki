> [!IMPORTANT]  
> 下述规范适用于此仓库的所有提交。
> 发起PR时请确保您新增的代码不严重违背下述规范。

HqHelper 遵循并采用 eslint 规范项目代码格式。在大多数场合，我们遵循前端的主流规范。

然而，出于项目维护者的个人习惯等考虑，我们的代码也遵守以下村规：

## 代码细节规范
1. 字符串在作为类型时使用双引号，作为变量时使用单引号，例如：

   `const str : "str1" | "str2" = 'str1'`
2. 不使用分号，除非一行多个。举例：
   ```
   let a
   let b; let c
   window.alert()
   ```

## Vue 文件规范
1. 总体结构为 `script` - `template` - `style`
2. import 置于最前，且具有以下内部排序：
   1. import { ... } from 'vue'
   2. import { ... } from 'naive-ui'
   3. import { ... } from '@vicons/material'
   4. import 内部组件
   5. import store,route 等全局性质的
   6. import { ... } from '@/assets/data'
   7. import '@/models' 下的各个文件
   8. import '@/tools' 下的各个文件

## Commit 规范：`Angular`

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