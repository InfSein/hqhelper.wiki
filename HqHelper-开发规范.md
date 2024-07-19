> [!IMPORTANT]  
> 下述规范适用于此仓库的所有 `提交` 或 `拉取请求` 。换言之，所有要提交到主要分支的代码均须遵循。
>
> Following specifications apply to all `commit` or `Pull Request`. In other words, all code to be submitted to the master branch must follow.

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
4. `ci`：对CI配置文件或脚本进行了修改
5. `docs`：对文档进行了修改
6. `pref`：提高性能的代码更改
7. `refactor`：既不是修复`bug`也不是添加特征的代码重构
8. `style`：不影响代码含义的修改，比如空格、格式化、缺失的分号等
9. `test`：增加确实的测试或者矫正已存在的测试