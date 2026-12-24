# 验证记录

## 自动化入口

| 命令 | 验证范围 | 当前结果 |
| --- | --- | --- |
| `pnpm run check` | 严格 TypeScript 类型检查，包括测试源码 | 通过 |
| `pnpm test` | 15 项纯规则与应用协作测试，3 项工作区文件适配测试，1 项开发目录搬迁测试，3 项截图工具测试 | 通过 |
| `pnpm run sync:debug` | 构建插件并同步到固定 Debug-Vault，保留插件数据 | 已执行 |
| `pnpm run screenshots` | 独立截图 vault 中的中英文 All、Research、Create 六张侧栏截图 | 0.1.7 沿用已验证画面 |
| `pnpm run screenshots:check` | 当前版本图片的存在性及 README 引用 | 通过 |
| `pnpm run package:release 0.1.7` | 发布版本一致性、三个安装文件与 ZIP 内容 | 通过 |
| `tests/obsidian/verify-appearance.cjs` | Debug-Vault 内的主题、深浅模式、窄侧栏及控件状态 | 24 组通过 |
| `tests/obsidian/verify-reorder.cjs` | 插入提示对齐、拖放排序、悬停提示、取消、固定入口、边缘位置保持与手动滚动、保存失败及重载恢复 | 当前宿主 7 项通过，1 项悬停提示检查失败；主题覆盖与复验见下文 |
| `tests/obsidian/verify-deferred.cjs` | 原生后台延迟加载、插件重载、首次显示接入、重复布局事件与加载前卸载 | 4 项通过 |
| `tests/obsidian/verify-open-files.cjs` | 辅助面板与真实文件标签的区分、延迟标签、重复与关闭、Canvas 和侧栏文件标签 | 最终构建待实机复验 |
| `tests/obsidian/verify-navigation-storage.cjs` | 配置与本机导航独立加载、浏览不写配置、重载恢复和排序保存 | 4 项通过 |

[领域测试](../../tests/domain.test.ts) 覆盖重复绑定、重叠文件夹、祖先路径变化、路径段边界、外部文件去重、文件夹搜索、前后排序与失效身份，以及配置和本机导航的存储格式错误。[应用测试](../../tests/application.test.ts) 覆盖异步创建的唯一性、提交失败与重试、真实删除后的保存失败、配置与导航独立写入、排序与创建移除的串行协作及导航恢复。

[工作区文件适配测试](../../tests/open-files.test.ts) 使用宿主边界替身执行实际适配代码，验证已加载和延迟辅助面板的文件引用不构成打开标签，真实文件视图与注册的延迟视图参与列表，以及关闭标签和注册表变化后按当前事实重新计算。该测试不替代真实宿主的接口及事件验证。

[开发目录测试](../../tests/tooling.test.ts) 将项目副本移动到包含空格及中文的新名称目录，再从无关工作目录执行构建、同步和发布打包；核对输出归属、文件及 ZIP 内容、产物分类与共享运行名，并验证版本不符与重复打包会报错，宿主入口拒绝其他 vault 且不创建产物。

[截图工具测试](../../tests/screenshots.test.ts) 覆盖版本图片缺失、捕获过程中源码或图片变化、语言及创建选择不符、README 表格更新，以及拒绝覆盖未标记的现有 vault。[截图流程](ReadmeScreenshots.md) 已在下述 macOS 宿主版本上执行，六张图片经查看确认侧栏裁切、All 与 Research 导航、外部文件分组，以及 Leisure 创建表单正确；中英文宿主分别通过原生控件文字与文档语言核验。场景记录保存在 `.artifacts/scratch/previews/20260921-082649-537-readme-capture-38153/screenshots.json`。其他操作系统的捕获尚未实现，无界面检查仅依赖 Node.js 文件接口。

2026-12-24，0.1.7 通过 22 项自动化测试、类型检查、构建和截图引用检查。六张 README 图片与 0.1.6 逐字节一致。ZIP 根目录恰含三个安装文件，内容与构建、发布目录和两处安装一致。Debug-Vault 在 Obsidian 1.16.2、Default 在 1.15.1 中均已重载至 0.1.7。Default 的清单、当前选择和活动标签页保持不变，切换条只有一份。两个 vault 的 `data.json` 均未改变。

2026-11-09，0.1.6 通过 22 项自动化测试、类型检查、构建和截图引用检查。中英文 README 的六张图片按版本重命名，内容与 0.1.5 逐字节一致。ZIP 根目录的三个安装文件与构建、Debug-Vault 和 Default 安装文件一致。Default 在 Obsidian 1.15.0 中重载后报告插件版本为 0.1.6，清单、视图选择和活动标签页均保留，文件导航中有一份切换条。两处 vault 的 `data.json` 与更新前逐字节一致。

2026-10-19，0.1.5 本地版本准备完成：22 项测试、类型检查、构建、截图引用与打包检查通过。六张截图沿用 0.1.4 的已验证画面，更新文件名和 README 引用，SHA-256 确认内容不变。`.artifacts/releases/0.1.5/` 的三个安装文件、ZIP 内文件以及 Debug-Vault 和 Default 安装文件均与最终构建逐字节一致，ZIP 根目录恰含三个安装文件。Debug-Vault 和 Default 已刷新插件元数据并重载至 0.1.5，5 个与 3 个绑定及原选择保留，切换条各一份；Default 的标签页和主题保持，两处 `data.json` 内容与版本准备前逐字节一致。本版本尚未推送。

2026-10-12，提交 `5ddad8a` 的[主分支 CI](https://github.com/tlb-22/Obsidian-Subvaults/actions/runs/38231077773)通过依赖安装、测试、构建与截图引用检查。随后在本地准备 0.1.4：21 项测试、类型检查、构建与截图检查通过，中英文六张截图在 Obsidian 1.14.4 中重新捕获，All 和 Research 画面中的浅灰轨道经目视确认可见。`.artifacts/releases/0.1.4/` 的三个安装文件、ZIP、Debug-Vault 和 Default 安装文件与最终构建逐字节一致，ZIP 根目录恰含三个安装文件；复制安装文件时 Default 的 `data.json` 保持不变。Debug-Vault 和 Default 均已重载到 0.1.4；Default 的 4 个 subvault 配置、原选择、活动笔记、编辑器标签和主题保持，切换条只有一份。0.1.4 的版本准备与样式修正保留在本地，版本 CI 和远程发布待推送后执行。

2026-09-24，在 Node.js 24.21.0 / pnpm 12.6.0 下完成冻结锁文件的全新安装，21 项测试、类型检查、构建、Debug-Vault 同步、截图引用与源码摘要读取均通过。依赖的 70 个包版本与迁移前一致，三个安装文件逐字节一致；临时项目通过 `pnpm run package:release 0.1.3` 打包并核对 ZIP。记录位于 `.artifacts/scratch/tests/20260924-082033-585-pnpm-migration-69879/results.json`。本次未运行远程 CI、重新捕获截图或重载宿主。

0.1.3 本地发布准备通过 21 项测试、类型检查和截图引用检查。六张截图重命名并更新 README 引用，逐字节确认画面内容不变；发布目录 `.artifacts/releases/0.1.3/`、ZIP、Debug-Vault 和 Default 的三个安装文件均与构建一致，Default 的 `data.json` 保持不变。安装前备份位于 `.artifacts/scratch/probes/20260924-031303-621-release-0-1-3-45860/before/`。宿主重载与最终实机回归仍待完成；本版本尚未推送。

0.1.2 本地发布准备已通过全部 18 项测试、类型检查和截图引用检查。`.artifacts/releases/0.1.2/` 的三个安装文件、ZIP 内文件及 Debug-Vault 安装文件与构建输出逐字节一致；ZIP 根目录恰含三个安装文件。六张截图沿用 0.1.1 的已验证画面，仅重命名为 0.1.2 并更新两份 README 引用，SHA-256 确认图片内容不变。Debug-Vault 已重载并确认运行 0.1.2，标题与切换条各一份，配置和选择保持不变。核对记录保存于 `.artifacts/scratch/probes/20260923-134551-438-release-0-1-2-33614/`；延迟加载修复的实机验收见下文。本版本的远程 CI 与发布尚未执行。

[GitHub Actions](ContinuousIntegration.md) 已于 2026-09-19 在项目 private repo 完成实测：[主分支检查](https://github.com/tlb-22/Obsidian-Subvaults/actions/runs/35453000270)通过且跳过发布，[0.1.0 标签流程](https://github.com/tlb-22/Obsidian-Subvaults/actions/runs/35453078276)完成检查与发布。下载的四个 Release 附件与对应 CI 产物逐字节一致，三个安装文件也与本地构建一致；ZIP 根目录恰含这三个文件且内容一致。日志及核对结果按 `ci-verification` 运行保存于 `.artifacts/scratch/`。

## 实机环境与入口

2026-12-24，Obsidian 1.15.1 和 1.16.2 的 Debug-Vault 副本在 Catppuccin 主题下均通过 10 项宿主验收与 9 个文件拖放场景。两版文件树的直接父节点分别为 `containerEl` 和 `contentEl`，重载后原生滚动节点保留，标题和切换条各一份且紧邻文件树，六种排序、新建笔记和滚动恢复正常。1.16.2 另验证独立窗口与侧栏同步切换、卸载和重载。拖放使用合成事件并核对真实文件路径。项目 Debug-Vault 已在 1.16.2 重载并核对布局，`data.json` 保持不变。

- Obsidian 应用版本：1.13.7；安装器版本：1.6.5。
- Vault：项目内 `TestVaults/Debug-Vault/`，使用默认主题及英文界面。
- [测试样本准备](../../scripts/prepare-debug.mjs)：现存文件保持原样，补充基本文件夹及 160 个长列表样本。
- [宿主验收脚本](../../tests/obsidian/verify.cjs)：通过 Debug-Vault 的开发控制台执行，内置 vault 路径检查；结果写入 `.artifacts/scratch/tests/<run>/results.json`，运行用途为 `host-verification`。
- [交互补充验证](../../tests/obsidian/verify-interactions.cjs)：检查路径提示、真实拖放、新建文件夹、逐帧显示及提示清理；结果同样按运行保存，用途为 `interaction-verification`。逐帧检查要求测试窗口保持可见。
- [文件拖放目标验收](../../tests/obsidian/verify-drop-targets.cjs) 于 2026-11-09 在 Obsidian 1.15.0 的 Debug-Vault 通过。向文件树节点派发拖放事件，核对宿主给出的目标提示和临时笔记的真实路径，覆盖文件自身、同级文件、顶层空白处、子文件夹、嵌套文件行、返回工作文件夹及 All 根目录。

在测试 vault 的开发控制台执行：

```js
(() => {
  const script = require('node:path').resolve(app.vault.adapter.getBasePath(), '../../tests/obsidian/verify.cjs');
  delete require.cache[require.resolve(script)];
  return require(script)(app);
})()
```

将文件名换为 `verify-interactions.cjs` 可执行补充验证。脚本会创建测试 subvault、操作指定测试文件夹、打开标签页、执行原生新建，并验证插件卸载和重新加载。

[开发路径](../../scripts/project-paths.cjs) 从模块位置推导项目根目录，供构建、同步、样本准备及宿主验收共用。[宿主入口检查](../../tests/obsidian/debug-vault.cjs) 使用 `FileSystemAdapter.getBasePath()` 和真实目录路径，确保验收只操作该项目的 `TestVaults/Debug-Vault`。项目可以整体移动或重命名；内部测试目录结构保持约定，构建脚本可从其他工作目录调用。

`pnpm run dev` 监听 TypeScript 源码，将开发构建写入 `dist/`；启动构建时同时复制 `src/styles.css` 和 manifest。修改 CSS 后运行 `pnpm run sync:debug` 并重新加载插件以检查效果。同步目录由构建 manifest 的插件 ID 决定。`TestVaults/`、`dist/` 和 `.artifacts/` 均为本地开发目录，由 Git 忽略。

## 本机导航存储验证

2026-10-19，22 项自动化测试、类型检查、构建、Debug-Vault 同步和截图引用检查通过。[导航存储验收](../../tests/obsidian/verify-navigation-storage.cjs) 在 Obsidian 1.14.4 中完成 4 项检查：配置与本机导航独立加载，切换和原生长列表滚动不写 `data.json`，插件重载恢复选择及滚动位置，调整排列顺序只提交配置。滚动事件将位置保存到本机存储，切换及重载后的实际偏差小于 2 px；浏览期间配置写入次数为 0，文件内容逐字节保持。验收结束后恢复原配置、选择与面板。

Debug-Vault 和 Default 的现有配置已手动调整并重载，`data.json` 只含 `subvaults`，本机导航记录只含 `selection` 和 `positions`。Debug-Vault 的 5 个绑定、Default 的 3 个绑定及原选择保留，Default 的标签页和主题保持，切换条各一份；Default 切换和重载期间配置写入次数为 0。两处安装文件与最终构建逐字节一致。本次验证覆盖插件重载，完整应用重启及跨设备行为未实测。

## 主题实机验证

2026-10-12，在 Obsidian 1.14.4 / Electron 30.1.2 / Chromium 124 的 Debug-Vault 同步并重载构建，默认主题和 Catppuccin 的深浅模式、宿主 `styled-scrollbars` 类启用与关闭、320 与 140 px 宽度共 16 组轨道检查通过。局部滚动条的显示值为 `block`，轨道计算高度与实际占用均为 3 px；含图标与空列表时切换条高度均为 54 px，固定入口与图标按钮保持同排对齐。四边内边距均为 8 px，图标与轨道间隔为 4 px。轨道与滑块保留主题颜色的 RGB 分量，计算不透明度分别为 5% 和 10%；将计算色绘制到 Canvas 后，8 位 alpha 分别为 13 和 26，两个主题保持相同的深浅层次。不溢出时显示轨道，溢出时显示稍深的原生滑块；派发双向滚轮事件使溢出区域的位置从 0 到 60 再回到 0。[拖拽排序验收](../../tests/obsidian/verify-reorder.cjs) 的排序、取消、固定入口、边缘位置保持与手动滚动、保存失败及重载恢复等 7 项通过：在左右边缘分别停留 120 ms 时滚动位置保持不变，拖动期间手动滚轮滚动后插入提示随之更新。拖拽开始时关闭已显示悬停提示的检查失败，该问题在同一宿主的原始构建中也已复现。验证后恢复原顺序、主题模式、宽度与滚动位置；系统鼠标拖动、触控板操作及其他宿主、主题组合未在本次验证。

2026-09-21，在 Obsidian 1.13.7 的 Debug-Vault 重载当前构建后完成 24 组检查：默认主题、Catppuccin 0.4.49、Minimal 9.0.2，分别覆盖深浅色模式及 140、180、240、320 px 宽度。Catppuccin 样式取自本机安装版本，Minimal 取自[官方 9.0.2 源码](https://github.com/kepano/obsidian-minimal/tree/9.0.2)。

脚本将完整主题 CSS 临时放在插件样式之后加载，检查切换按钮与图标尺寸、身份色、选中标记、主按钮及外部文件选中配色、统一圆角、上下操作行对齐、图标和颜色网格、视口边界、选择与键盘焦点恢复。报告为 `.artifacts/scratch/tests/20260921-052538-273-appearance-verification-21544/results.json`。默认主题及 Catppuccin 的创建面板、颜色弹层、切换条另经目视检查。

同日，在最初报告问题的 vault 保持 Catppuccin 与原有 CSS 片段的环境中更新、重载并目视确认。3 个已有 subvault 的配置一致；创建面板四个操作按钮的圆角均为 4 px，选择有效文件夹后 Create 可用，其背景等于宿主强调色。

首个外部文件选中样式另在 Debug-Vault 完成默认主题、Catppuccin 和 Minimal 的深浅模式共 6 组测量：四角圆角、边框、背景裁剪、配色及文件行尺寸均与同主题原生行一致，分隔间距和条目总高度保持稳定，文件行可正常点击。Catppuccin 浅色下经目视确认，报告为 `.artifacts/scratch/probes/20260921-060926-585-external-corners-review-25182/results.json`。

在 Debug-Vault 中先打开 `Outside.md`，再从开发控制台调用[验收脚本](../../tests/obsidian/verify-appearance.cjs)。第二个参数接收 `{ name, css }` 主题数组；空数组检查默认主题。主题文件保存在 `.artifacts` 的调查目录，脚本结束后恢复原来的深浅模式与视图选择。该验证覆盖直接加载主题 CSS 的情况，主题配套插件与额外样式设置需独立验证。界面样式契约见[界面与主题](InterfaceAppearance.md)。

## 功能与交互实机证据

2026-09-24，在 Default vault 观察到主区域只有空标签页，而延迟的反向链接、出链和大纲视图仍保存两个文件路径。Obsidian 1.13.7 源码进一步确认这些辅助视图加载后继承 `FileView`，但 `navigation` 为 false。当前适配按已加载文件视图的导航标志及延迟视图的扩展名注册关系读取打开文件。最终构建通过类型检查与 21 项 Node 测试，已同步 Debug-Vault 并安装到 Default，安装时保留 `data.json`；备份位于 `.artifacts/scratch/probes/20260924-022525-651-default-open-files-fix-41248/before/`。最终构建的宿主回归与 Default 重载确认仍待完成。

2026-09-23，同步构建后在 Obsidian 1.13.7 的 Debug-Vault 执行[延迟加载验收](../../tests/obsidian/verify-deferred.cjs)，4 项通过。脚本以宿主保存的视图状态创建真实后台 `DeferredView`：后台启动及两次重载保持占位视图和已有配置、无错误通知；原生显示后自动接入且重复布局事件保持单份控件；加载前卸载不会遗留接入，重新启用可接入已加载视图。报告为 `.artifacts/scratch/tests/20260923-133926-884-deferred-verification-33182/results.json`。随后核心宿主验收 10 项全部通过，报告为 `.artifacts/scratch/tests/20260923-133950-478-host-verification-33182/results.json`；类型检查与 18 项 Node 测试通过。

同日，在报告问题的 Default vault 更新并重新启用修复构建：文件导航原本处于 `isDeferred === true` 的后台状态，重载保持原生占位视图且无新增错误；显示导航后自动接入，标题与切换条各一份。3 个已有 subvault、当前选择、编辑器标签页与当前笔记保持不变；安装时 `data.json` 逐字节不变。验证报告为 `.artifacts/scratch/probes/20260923-134048-252-default-deferred-fix-33276/results.json`，原安装文件与配置副本保存在该目录的 `before/` 下。

2026-09-21，同步构建并重新加载 Debug-Vault 后，通过[拖拽排序验收](../../tests/obsidian/verify-reorder.cjs)派发 DOM 拖放事件。默认主题、Catppuccin 0.4.49 和 Minimal 9.0.2 的深浅模式均通过当时的 8 项检查，涵盖各插入位置对齐、前后移动时按钮与文件树节点及焦点和选择保持、取消清理、原生悬停提示关闭与恢复、固定入口与外部拖放边界、保存失败保留顺序及报错、重载恢复顺序。汇总报告为 `.artifacts/scratch/probes/20260921-080533-069-insertion-theme-review-36578/results.json`，各次运行结束后恢复原顺序、主题和深浅模式。该检查覆盖宿主事件与存储协作；系统鼠标拖动尚未完成端到端验证。

插入位置检查覆盖每个源按钮、4 px 与 10 px 间距、所有内部间隙及首尾，竖条中心与预期位置的偏差小于 0.1 px，拖回原位保持顺序。Catppuccin 浅色下另经目视确认竖条位于间隙中央，结束后提示和拖动状态均清除。

验证日期：2026-09-19。已同步构建并重新加载 Debug-Vault。

宿主验收报告按运行保存于 `scratch/tests/`，下述专项检查证据按用途保存于 `scratch/probes/<run>/`；完整目录约定见[开发产物](DevelopmentArtifacts.md)。

当前安装标识为 `subvaults`，显示名称为 `Subvaults`。实机启用和重载验证确认 3 个已有 subvault 的配置完整保留，文件导航仅有一份切换条，创建面板的 `Icon`、`Color` 标签正常；证据为 `identity-review` 调查中的 `identity-review.json`。

核心宿主验收 10 项通过：显示根与重叠绑定、6 种原生排序、外部文件去重及最后标签页关闭、展开状态和标签页保持、160 文件长列表滚动恢复、重复创建拒绝、祖先重命名及删除追踪、创建取消、新建入口边界、卸载和重载恢复。

补充交互已通过 3 项：外部文件完整路径的原生延迟提示及悬停预览事件、空白处和子文件夹的真实拖放移动、工具栏新建文件夹的位置。右键移除配置及切到 Search 面板后隐藏切换条也已人工操作确认。

创建界面的实机结构与布局测量已确认：容器无提示标签；文件夹选择区域有统一圆角边框；图标和颜色以无文字网格呈现。图标网格没有搜索输入，单元约 35 × 35 px，图形为 20 × 20 px。预设色选择能更新草稿。当前默认主题下，分割线距前一行和后一行选中背景边缘分别约 9 px、8 px；新增矩形圆角均继承同一宿主变量。测量证据为 `ui-review` 调查中的 `ui-review.json`，视觉参数的实现归属为样式文件。

切换图标的提示内容与工作文件夹路径逐项一致，嵌套路径的原生延迟提示正常显示。创建面板在 140、180、240、320 px 的宽度测量下，上下两行按钮均等宽铺满且对齐，图标与文字处于按钮内部；窄布局的外观标签截断，控件保留完整提示标签。图标与颜色选择器打开、创建的有效性限制和取消通过，证据为 `create-layout-review` 调查中的 `create-layout-review.json`。

图标选择器的宿主检查确认：49 个图标及其顺序与[首批名单](IconChoices.md)逐项一致，全部由宿主正常绘制为七列七行；打开时完整渲染，滚动前后列表范围一致，选择末项后重新打开仍在原位，方向键按七列移动焦点。证据为 `icon-review` 调查中的 `icon-review.json`。12 个颜色的实机测量与截图检查确认空心圆环排列为六列两行，颜色选择及重新打开后的选中状态恢复通过，证据为 `picker-review` 调查中的 `picker-review.json`。全部预设色通过存储格式往返验证；样式源码、构建输出与 Debug-Vault 安装文件一致。

## 未验证范围

逐帧连续采样与补充脚本的卸载提示清理尚未形成完成记录；窗口隐藏会暂停动画帧，不能据此判断闪动。核心脚本已验证标题节点身份稳定和插件卸载恢复。其他 Obsidian 版本、上述范围以外的主题及附加设置、多窗口组合和第三方文件树替换仍需各自的实机验证。

## 公开文件检查

当前工作树中的源码、脚本、测试、文档、依赖锁文件及构建产物已检查本机用户目录路径、凭据格式、私人邮箱与旧插件标识；内嵌 source map 解码后另行检查，源码定位均为相对路径。检查未发现匹配项，中英文 README 的本地链接有效，证据为 `public-file-review` 调查中的 `public-file-review.json`。该检查覆盖当前可发布文件；Git 历史及被忽略的本地开发数据不在此范围内。
