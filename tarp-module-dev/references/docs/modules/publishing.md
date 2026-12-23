<!-- 由 scripts/sync-module-docs.mjs 自动生成；请修改官网源文档后重新同步。 -->
<!-- source: src/content/docs/modules/publishing.md; sha256: f5771249225bfd531992fbd4df40139bb3d4541906b71d316e13e567a9b17b2f -->

# 发布模组

完成模组后，可以把完整文件上传到公开 GitHub 仓库，申请加入官网[模组库](/modules/)。玩家可以导入 GitHub Release 的 .tarp，也可以下载 ZIP。还可以添加 `tarp-module` Topic 供玩家搜索；添加 Topic 不会自动获得官网收录。

## 从模板创建仓库

打开 [joinTARP/module-template](https://github.com/joinTARP/module-template)，点击 **Use this template → Create a new repository**，选择所有者、仓库名和可见性。克隆新仓库后，按自己的故事修改 `module/module.json` 和示例《村口出发》，更新 README、许可证和素材署名。保留隐藏目录 `module/.types/`、打包脚本和工作流。

模板仓库已有提交和远程地址，跳过下方空仓库初始化步骤。已有模组仓库也可以沿用原发布方式。模板支持 `module.json` 或 `module.toml`，只保留一个入口。

## 整理发布目录

每个 Git 仓库提供一个模组，模组内容固定放在 `module/`，仓库 README、许可证和其他创作说明放在外面：

```text
river-crossing/
├── README.md
├── LICENSE
└── module/
    ├── module.toml
    ├── .types/
    ├── character/
    ├── location/
    └── 图片/
```

`LICENSE` 按实际授权安排准备；使用第三方素材时，在仓库说明中列出来源和各自的使用条件。分享的内容应为原创或已获得相应分发许可。

`module/` 必须包含完整的配置、类型定义、内容文档和引用素材。只上传 `module.toml` 不能组成可用模组。文件格式见[模组结构](structure.md)，模组内阅读页的处理见[封面和阅读页](structure.md#加入封面和阅读页)。

在模组信息中填写作者和版本，便于玩家辨认。模板用 `version` 校验发布标签，修改版本号不会自动创建标签。公开前清除个人配置、API 密钥和测试存档，内部文件使用普通文件和目录；模组包只包含普通文件和目录，模板会拒绝符号链接和子模块。

## 校验并测试开局

开发者需要在桌面应用中检查文档，再新建测试冒险，完成选角或建卡、序章和正式开场。用到自定义状态、声音等功能时，也检查实际游玩中的表现。编程助手完成文件检查、CLI 校验及已有模组测试，并提供这些手动验收步骤，实际冒险操作由开发者完成。

已有 CLI 命令入口时，可以在仓库根目录运行：

```sh
tarp module validate "./module"
```

命令的获取方式、校验范围和桌面预览见[模组 CLI](cli.md)。校验通过后仍需测试开局。已有冒险使用自己的模组副本，未同步时不能据此确认源文件的修改；[同步模组](../getting-started/first-adventure.md#同步已有冒险的模组)后可继续验证资料和规则。完整序章、选角、建卡与开场仍需用新冒险验收。

## 提交前检查

在独立模组仓库的根目录操作 Git，先确认仓库根目录、当前分支、远程地址和已有改动。不要在 `module/` 中另建嵌套仓库，也不要把本地组织项目的父目录当作发布仓库。

```sh
git rev-parse --show-toplevel
git status --short
git branch --show-current
git remote -v
```

只暂存本次发布需要的文件，并检查暂存差异与已跟踪清单。`.types/`、本地图片、阅读页和其他引用资源必须实际进入提交；本机存在但未跟踪或被忽略的文件不会随 Git 发布。图片的来源与检查见[图片资源](images.md)。

```sh
git diff --cached --stat
git diff --cached
git ls-files -- module/
```

准备发布时核对模组版本、README 导入说明、素材来源和本次 CLI 结果，提供开发者的开局及展示验收清单。公开仓库中的主持资料也能被直接读取，字段可见性不提供仓库访问隔离；个人配置、凭据和测试存档不应进入发布提交。

委托编程助手时，创建或修改模组不自动包含 Git 提交、远程推送或公开发布。用户已经明确指定发布范围、目标仓库与分支时，沿用该授权；仅缺少会影响发布的目标或可见性信息时再澄清。先完成可检查的文件、校验与发布准备，不为已经授权的步骤重复询问。

## 上传到 GitHub

### 将本地模组上传到空仓库

1. 在 GitHub 点击 **New repository**，填写仓库名，例如 `river-crossing`，选择 **Public**。按下面命令上传本地文件时，创建一个空仓库，不预先生成 README 或许可证。
2. 在本地准备上面的发布目录，写好 `README.md`，把完整模组放入 `module/`。
3. 在发布目录执行下面的命令。把远程地址中的 `<你的账号>` 和仓库名替换为自己的值；推送时使用本机已配置的 GitHub 登录凭据。

```sh
git init -b main
git add README.md module
git diff --cached --stat
git diff --cached
git commit -m "发布小河渡口模组"
git remote add origin https://github.com/<你的账号>/river-crossing.git
git push -u origin main
```

上面的命令用于尚未初始化的本地目录和空的远程仓库。准备了 `LICENSE` 或素材来源说明等额外文件时，在提交前一并用 `git add` 加入。也可以使用 Git 客户端上传，确认 `.types/` 等隐藏目录已包含在提交中。初始化、关联远程与推送的说明见 [GitHub 官方文档](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)。

### 已有仓库的更新

已有仓库沿用当前历史、远程和约定的发布分支，不重新执行 `git init` 或覆盖 `origin`。下面假设当前工作分支为 `main`，已确认发布目标是 `origin` 的 `main`，并已按本次范围检查文件；实际目标不同时替换为已有约定，核对待发布提交确实位于该分支：

```sh
git add -- README.md module/
git diff --cached --stat
git diff --cached
git commit -m "更新小河渡口模组"
git push origin main
```

示例中的暂存范围适合发布整份模组；仓库含无关修改或已有暂存内容时，按实际路径或改动片段选择，保留用户其他工作。推送前核对将发布的提交，不仅检查最后一条提交。远程已有新提交或推送被拒绝时，先读取并协调双方改动，不用强推覆盖历史，也不删除本地改动绕过冲突。

### README 要写什么

至少说明模组内容、使用条件、测试过的 TARP 版本，以及发行包的下载入口。可以参考下面的模板，替换其中的示例值和占位文字：

```markdown
# 小河渡口

一份适用于 TARP 的冒险模组：渡船迟迟未归，旅人沿河寻找船夫。

## 导入

从本仓库的 Releases 下载 .tarp 文件，并使用同版本 .sha256 核对下载。
在 TARP 的「导入模组 → .tarp」选中该文件。

测试使用的 TARP 版本：<填写实际测试版本>。

## 使用条件与素材来源

<填写模组的使用条件、许可证及第三方素材来源；不同素材适用不同授权时分别说明。>
```

## 申请官网收录

通过官网仓库的 [GitHub Issue](https://github.com/joinTARP/web-site/issues/new) 申请收录，提交公开仓库地址、配置文件名、已公开的 Release 版本与 .tarp 的 SHA-256（如有）、测试过的 TARP 版本、开局测试情况，以及内容与素材授权说明。

官网直接读取 `module/module.json` 或 `module/module.toml` 中的 `name`、`description`、`cover`、`system`、`author`、`version`、`tags`，不需要另写一份简介。`version` 是模组自身版本，测试过的 TARP 版本单独记录；不要将主持提示或剧情秘密写进公开简介。

封面可以填写 HTTP(S) 图片地址，或模组内相对路径。相对路径会转换为同一 Git 提交中的原始文件地址，中文和空格自动编码；外部图片服务需要允许外链。没有封面或加载失败时显示文字占位。

维护者核对发行包后同步展示信息。配置和相对封面取自 Release 标签指向的提交，一键导入固定到该版本和 SHA-256。没有登记发行包时，卡片提供收录提交的源码 ZIP。收录不等于试玩推荐，测试版本只记录实际验收结果。更新收录信息时可提交 Issue 或 PR。

## 添加发现标记

1. 打开 GitHub 仓库主页，点击右侧 **About** 旁的齿轮按钮。
2. 在 **Topics** 中输入 `tarp-module` 并添加。
3. 点击 **Save changes** 保存。

设置方法见 [GitHub 官方说明](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics)。标记设置在 GitHub 仓库上，模组配置里的 `tags` 或 README 中的同名关键词不能替代 Topic。

保存后可以打开 [Topic 仓库搜索](https://github.com/search?q=topic%3Atarp-module&type=repositories)检查结果。未添加标记的仓库不会出现在这个搜索中；添加标记不会把文件上传到 TARP 官网。

## 发布固定版本

### 使用模板自动打包

模板会在 PR 和推送至 `main`、`develop`、`release/*`、`hotfix/*` 时验证打包与解压。工作流不会替你检查剧情或试玩开局。

在仓库根目录运行 `bash scripts/package.sh` 可预检当前 **HEAD 提交**，未提交的修改不会进入包中。依赖见[模板说明](https://github.com/joinTARP/module-template#本地打包)。脚本将 `manifest.json`、`module/` 和 `LICENSE` 归档为 tar，用 Zstd 压缩，在 `dist/` 生成 `.tarp` 和 `.sha256`。GitHub 上的模组 ID 取自 `所有者/仓库名`。

### 推送版本标签

分支适合持续更新，正式交付建议提供指向已验收提交的版本标签，例如 `v0.1.0`。模组配置的 `version`、README 和 Release 说明应与这次内容一致；修改 `version` 不会创建标签，创建本地标签也不会自动发布到远程。

确认当前提交就是待发布版本后，可以创建附注标签并单独推送该标签。下面的版本号与远程名称是示例，应使用已确定的实际值：

```sh
git log -1 --oneline
git tag -a v0.1.0 -m "发布小河渡口 v0.1.0"
git push origin refs/tags/v0.1.0
```

标签应指向包含完整模组和验收后修改内容的提交，不能靠未提交的本地文件补齐。只推送本次标签，不批量推送无关标签；已发布版本需要修正时，发布新版本，不覆盖已有标签。附注标签的用法见 [Git 官方文档](https://git-scm.com/docs/git-tag)。

使用模板时，推送标签会触发 GitHub Actions。标签须为 `vX.Y.Z`，与模组版本完全匹配，且提交已进入远端 `main` 历史。工作流成功后，在 **Releases** 核对对应版本的模组包和校验文件，无需重复创建 Release。

### 验证并导入 .tarp

从可信的 Release 下载同一版本的 .tarp 和 .sha256 文件，在下载目录核对校验值。下面的文件名按实际仓库和版本替换。

```sh
shasum -a 256 -c river-crossing-v0.1.0.tarp.sha256
```

校验成功后，在桌面端选择「导入模组 → .tarp」。应用会检查包的结构和版本。同一版本已有本地目录时会拒绝覆盖，新版本安装到单独的目录。

### 手动发布和 ZIP 下载

没有配置自动发布时，在 GitHub 的 **Releases → Draft a new release** 中选择这个标签，再填写标题和版本说明；也可以在那里创建标签，但要核对实际目标提交。分支若在验收后发生变化，不应直接把最新提交当作已验收版本。将通过验收的 .tarp 和 .sha256 作为附件上传。Git 标签与 Release 分别管理，记得将 Release 公开发布。

也可以把 `module/` 的完整内容打成一个 ZIP，并作为 Release 附件上传，例如 `小河渡口-v0.1.0.zip`。打包时保留 `.types/` 和引用素材，可以直接打包模组内容，也可以保留一层模组文件夹；一份 ZIP 只放一个模组。大小和条目限制见[导入模组](../getting-started/first-adventure.md#导入模组)。

发布前检查打包后的 ZIP，确认内容完整并测试导入；准备好后点击 **Publish release**。Release 的操作说明见 [GitHub 官方文档](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)。

## 从玩家角度验证

开发者需要使用实际下载的 .tarp 或 ZIP，按[第一次冒险](../getting-started/first-adventure.md#导入模组)重新导入并创建测试冒险，确认玩家拿到的文件能够使用。可以在设置中切换到空的测试模组保存目录。发布新版本后重复验证。开发过程中也可以[同步已有冒险的模组](../getting-started/first-adventure.md#同步已有冒险的模组)，保留当前进度继续测试。
