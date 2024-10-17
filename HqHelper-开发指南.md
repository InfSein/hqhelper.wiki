# 分支管理

* `master`: 默认分支，每次向这个分支提交都会触发正式环境的自动构建操作
* `dev`: 默认开发分支，每次向这个分支提交都会触发测试环境的自动构建操作
* `electron`: 应用的 `Electron` 套壳分支
* `static-pages`: `Github Actions` 自动构建后生成的分支，也是 `Electron` 应用下载更新包的对象

## 提交规范

* `master` 分支不允许除更新文档之外的直接提交，只应当在其他分支或Fork仓库充分测试后再通过 `Pull Request` 合并
* 请勿将 `electron` 分支反向合并到 `master`、`dev` 等前端分支

# 客户端开发指南

如果没有对Electron构建代码做出修改，只是需要在客户端环境进行测试，还有一个更简单的方法：

1. 在  `master` 或 `dev` 分支运行前端代码
2. 打开生产环境的客户端，按 `Shift` + `Ctrl` + `I` 打开 DevTool
3. 在控制台输入 `document.location.href = 'http://localhost:5173/#/'`

## 更新vue前端内容

通过 `Pull Request` 或 `git merge ...`，合并最新版本的前端文件修改，然后重新构建即可。

无论是调试环境还是打包的Electron都会使用vue build生成的静态页面。

## 本地部署

1. 切换到 `electron` 分支，并拉取最新代码
2. 运行 `npm i`，并耐心等待依赖安装完毕
3. 运行名为 `build` 的预设NPM脚本，将前端文件打包进 `/electron/static-pages`
4. 运行名为 `electron-start` 的预设NPM脚本，即可在本地运行客户端程序

> [!TIP]
> 1. electron相关的依赖非常大，可能需要等待10~20分钟。
> 2. 在 `electron-start` 运行期间，若修改了前端内容，执行 `build` 即可令调试客户端更新。

## 构建安装包

1. 执行 `本地部署` 引导的1/2/3步
2. 运行名为 `electron-build` 的预设NPM脚本
3. 成功后即可在 `./dist` 目录下找到名为 `HqHelper Setup.exe` 的win端安装包

> [!TIP]
> 1. 如果在构建过程中遇到 `GET "xxx.zip"` 的报错，可以参阅下方章节 `手动安装Electron缓存包` 。
> 2. 使用 `cnpm` 安装或是切换分支后进行过依赖构建时，可能会导致生成的程序缺少依赖。此时需要再执行一次 `npm i` 后重新构建。

### 手动安装Electron缓存包
1. 下载以下文件：
    * [electron-v31.4.0-win32-x64.zip](https://github.com/electron/electron/releases/download/v31.4.0/electron-v31.4.0-win32-x64.zip)
    * [winCodeSign-2.6.0.7z](https://github.com/electron-userland/electron-builder-binaries/releases/download/winCodeSign-2.6.0/winCodeSign-2.6.0.7z)
    * [nsis-3.0.4.1.7z](https://github.com/electron-userland/electron-builder-binaries/releases/download/nsis-3.0.4.1/nsis-3.0.4.1.7z)
    * [nsis-resources-3.4.1.7z](https://github.com/electron-userland/electron-builder-binaries/releases/download/nsis-resources-3.4.1/nsis-resources-3.4.1.7z)
2. 将这些压缩文件分别解压到相同名称的文件夹，例如 `nsis-3.0.4.1.7z` 解压到 `nsis-3.0.4.1` 文件夹
3. 将 `electron-v31.4.0-win32-x64` 文件夹复制到 `%LOCALAPPDATA%\electron\cache\` 目录下
4. 将 `winCodeSign-2.6.0` 文件夹复制到 `%LOCALAPPDATA%\electron-builder\Cache\winCodeSign\` 目录下
5. 将 `nsis-3.0.4.1` 和 `nsis-resources-3.4.1` 文件夹复制到 `%LOCALAPPDATA%\electron-builder\Cache\nsis\` 目录下

> [!TIP]
> 1. 如果父目录不存在，请自行创建。
> 2. 上方含有 `%LOCALAPPDATA%` 的路径仅适用于Windows系统，其他系统请另外自行寻找相关教程。