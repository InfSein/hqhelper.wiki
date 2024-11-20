# 综述

HqHelper 以近似软件的逻辑处理版本变更。如 README 中所述，HqHelper 以遵循 `MAJOR.MINOR.PATCH` 命名规则的版本号来标识所处版本。

由于客户端的存在，HqHelper 一般不会进行热更新，因为已更新到最新版本的客户端无法获取到更新内容；也不会过于频繁更新，因为客户端下载更新在特定地区可能很费时间。

因此，HqHelper 的版本更新频率一般保持在 `1~2次/周`，更新之间的间隔一般不会短于 `3天`，除非新更新含有急需发布的重要错误修正。

# 发行流程

1. 通过直接Commit 或 Pull Request 更新 `dev` 分支；
2. 在 `dev` 分支进行测试和评估；
3. 通过 Pull Request 将 `dev` 分支合并到 `master` 分支。

`master` 分支一旦受到推送，就会带动 Github Action 构建 Github Page (即[主站点](https://infsein.github.io/hqhelper-dawntrail/#/)) 和 Release、以及托管服务器的工作流构建静态页面， 例如[备用站](https://hqhelper.nbb.fan/#/)。

之后，客户端的用户可以从页面托管的 `version.json` 中获取最新版本，并组装出更新包 url，从而在 Release 中下载。

## 贡献者要注意的事情

1. 在发起 Pull Request 时，请将目标分支设置为 `dev`。
2. PR 被通过之后，一般不会立即上线，但可以在 [测试环境网站](https://beta.hqhelper.nbb.fan/#/) 中查看更改。