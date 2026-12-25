# basePack2 项目接手试用版

在 OpenAI Codex 桌面版的新项目里，Main 先派专职流程监督员（命令沿用 Manager）。Manager 叫直属检索员查上次的决定和原证，核对版本，交还开工回执。Main 按回执读必读文档、完成委托。执行者提交成果时可以一起登记实际采用的材料、关系和疑错。下一次接手能从现有成果查回当初的版本，也能按关键词找改变过结论的原文。

本地开发包 `0.4.0a5`。首次试用请先在项目副本里核对[接入和授权](#接入已有资料)，交付后用[交接记录](#复核谁在何时拿到依据)验明收件和采用。已有自定义入口的项目可[独立接入](#保留已有项目入口)。[现场采集](#本地采集与导出)默认仅在本机进行。原有标准实例先看[升级与恢复](#升级与恢复)。试用项目由使用者自行选择。

既可以凭一句“上次桌上那块蓝色板子”或半张截图找照片，也能从一份成品查回某一页实际采用的图片。普通找图可有几个合用的候选。要证明当时采用了哪一版，还要核对成品、位置、采用回执和原件。详见[图片检索](#凭画面找原件)。

专职检索员默认使用 GPT-6 Luna Max，显式指定的模型或推理档位优先。检索、开工和采用回执按顶层对话分开，各对话共用获准的项目图。文字匹配和项目关系图查询无需下载模型。图片解码、语义检索按需选装。真实派工、看图、证据判断和组织决定由桌面版中的 agent 执行。

## 首次试用

在有 Python 3.10 以上版本的 Windows 电脑上，用 PowerShell 7 打开安装包所在目录。下例创建独立项目和环境，全程离线，不更改全局 Python。已经有 basePack2 项目的先看[升级与恢复](#升级与恢复)。

```powershell
$wheel = (Resolve-Path './basepack2-0.4.0a5-py3-none-any.whl').Path
$dir = Join-Path $HOME ('trial-' + [guid]::NewGuid())
python -m venv "$dir/.venv"
if ($LASTEXITCODE -ne 0) { throw '请检查 Python 和 venv' }
$py = Join-Path $dir '.venv/Scripts/python.exe'
& $py -m pip install --no-index --no-deps $wheel
if ($LASTEXITCODE -ne 0) { throw '安装未完成' }
Set-Location -LiteralPath $dir
& $py -m basepack2 init --existing
if ($LASTEXITCODE -ne 0) { throw '项目未初始化' }
& $py -m basepack2 check
$dir
```

在 Codex 桌面版中把最后输出的目录作为项目根打开。只放入允许试用的材料，按[接入已有资料](#接入已有资料)授予具体路径。默认不留存正文。需要跨对话追溯时，别漏掉旧决定和准备交付的成品。后文的 `basepack2` 可替换成 `& '.\.venv\Scripts\python.exe' -m basepack2`。

若宿主打开的是上级目录，第一条委托先注明工位，例如「项目根为指定子目录。请先单独读取该目录的 AGENTS.md，再依入口办理以下委托」。`check` 中的 `history` 是本项目可回查的文件路径。禁止访问其他桌面聊天时，仍可在本次授权内查项目文件旧版及其采用记录。若本次限制排除清单中的任何材料（包括聊天导出件），请先按允许范围准备独立副本，避免全库同步和搜索。指令和本地回执无法阻止有文件访问权限的执行者在开工前直接读盘。对需要严格隔离的工作，请先按实际允许的范围划分独立副本。

## 安装和建项目

发行名、Python 模块和命令都叫 `basepack2`。旧项目 Basepack 1 使用 `basepack`，可以保留。请核对 `basepack2 --version` 显示 `basepack2 0.4.0a5`。

需要 Python 3.10 以上。基础文字和项目关系图功能只用标准库。以下示例用 PowerShell 7，在 wheel 所在目录的独立 Python 环境中执行。

```powershell
python -m pip install --no-index --no-deps ./basepack2-0.4.0a5-py3-none-any.whl
basepack2 --version
```

也可把命令中的 `basepack2` 替换成 `python -m basepack2`。从源码离线构建需先准备好 pip 和 setuptools 70.1 以上。在源码副本根目录执行 `python -m pip wheel --no-index --no-deps --no-build-isolation --wheel-dir dist .`。

看图时在命令环境安装 `images`，本地图文模型另在兼容 CUDA 的环境安装 `vision`。例如已在 `packages` 备齐对应 Python、系统与显卡的依赖包时，分别在两个环境执行相应的一行。模型权重另行准备，见[模型配置](#向量和开发接口)。

```powershell
python -m pip install --no-index --find-links ./packages './basepack2-0.4.0a5-py3-none-any.whl[images]'
python -m pip install --no-index --find-links ./packages './basepack2-0.4.0a5-py3-none-any.whl[vision]'
```

普通初始化只接受新建或空的本地目录。已完成初始化的项目再次执行时保留原文件和项目身份。非空目录有冲突就停止，初始化意外中断也保留现场。已有资料按下节预检。下面用新目录演示一项有实际限制的开工核对。

```powershell
$dir = Join-Path $PWD ("demo-" + [guid]::NewGuid())
basepack2 init $dir
Set-Location -LiteralPath $dir
Set-Content -LiteralPath devDoc/project.md -Value '校对图注。第三组数据仅限附录，正文暂缓。' -Encoding utf8
basepack2 check
```

在桌面版打开这个新项目。项目 `AGENTS.md` 指向 `.agents/skills/agent-team/SKILL.md`。正式使用时发送普通委托即可，例如「核对第三组能否放进正文」。用桌面版的实际派工、回传和本地回执核对执行情况。所有命令在新项目根执行，也可以使用 `basepack2 --root DIR check` 这样的形式指定根目录。

项目的命令前缀应在新开的桌面对话里也能运行。使用项目内的虚拟环境时，可在初始化之后将环境装在 `.venv`，桌面命令统一使用 `& '.\.venv\Scripts\python.exe' -m basepack2`。

## 保留已有项目入口

已有 `AGENTS.md`、团队技能或自己的必读顺序时，用独立接入。把解释器、固定安装包和状态放到原项目外。沿用原项目的派工、写稿与验收方式。每次对话先按原入口开工，再明确指定下列前缀。原项目带有 `.basepack` 的，请先核对原实例，避免两套状态并用。

```powershell
# $py 是已在项目外装好本版的 python.exe。将示例路径和文件名换成实际已授权的内容。
$root = (Resolve-Path 'D:\项目\既有项目').Path
$state = 'D:\本机工作区\独立实例一'
$bp = @('-I','-m','basepack2','--root',$root,'--binding',$state)
& $py @bp bind --check
& $py @bp bind --required AGENTS.md --required devDoc/README.md
& $py @bp check
& $py @bp memory sync --allow '规则.md' --history '规则.md' --encoder none
& $py @bp memory search --thread demo --worker W-demo --request rules --key r1 --query '适用范围' --channel text --encoder none
```

- 状态目录的父目录须已存在。预检只看路径，`project_writes` 应为空。确认实例位置和权限后才运行 `bind`。`--required` 可省略或按原顺序重复，只授读取。留存、回读和撤权沿用[资料授权](#接入已有资料)。后续命令均将 `basepack2` 换成 `& $py @bp`。独立模式不向项目写入模板，也不导入聊天到项目目录。
- 把 `binding show` 给出的 `startup` 和 `check_command` 留在本机供下次开工。核对项目、包版本、解释器和 `package_sha256`。此摘要覆盖已安装的程序与模板，安装包文件另按 SHA256SUMS 核对。`check` 还会列出可核对的 Git 提交、获准路径变化和留存版本。切换分支后重查。已索引文件换版，先核原件再同步，另开请求。需查旧版时明确用 `--history`。
- 用 `binding disable` 暂停，`binding enable` 恢复。`binding unbind` 解除绑定并保留本机记录。同一对目录重新 `bind` 可恢复。固定安装件、克隆或目录不符时先沿原项目直接查证。这个版本不支持独立实例原地升级、备份恢复或跨克隆搬库。保留原环境，需换版本时另建隔离实例，重新核对授权。

## 本地采集与导出

默认在项目状态区保留多路排名，结合正常的开工、展示、核读、交接和采用回执复核。不同对话请用不同 `--thread`。已存在的业务回执也可能进入预览。未通过这些入口的操作无法自动补记，缺记录不能推断为拒用。后台排名不算展示或采用。没有自动上传。

```powershell
basepack2 memory capture status
$view = basepack2 memory capture export --thread demo | ConvertFrom-Json
$view
# 获准复用、核对范围和字段后才生成本地副本
basepack2 memory capture export --thread demo --confirm $view.preview
```

- 可用 `pause`、`resume` 暂停和恢复研发采集及后台对照，保留普通交付和项目学习。暂停期间的业务记录不补采。只关闭学习可为新请求选择 `baseline`。仅关闭后台可用 `{"name":"multi","shadow":[]}`。
- 导出前后保持相同的范围和预览摘要。可用 `--after N --through M` 选取交接时间线上大于 N 且不超过 M 的记录。区间不含另行编号的开工与未带对话号的操作。副本含项目内稳定代号、确版关联、位置、排名与计量，不含原文、查询、路径和模型权重。代号仍可关联多次活动，交给他人前须单独核对授权。
- `memory capture clear --thread demo` 排除该对话已有采集，清掉对应排名和包含它的受控副本。正常业务回执仍在。`memory purge --exports` 同时清理受控导出。手改副本、已复制的文件及备份另行管理。

## 接入已有资料

先保留原工作区。下列命令在**还没有 basePack2 的项目副本根目录**运行。已用本版初始化的项目直接从 `check` 开始，早期版本按下节升级。

```powershell
$plan = basepack2 init --existing --check | ConvertFrom-Json
if ($LASTEXITCODE -ne 0 -or $plan.status -ne 'ready') { throw "请先处理冲突 $($plan.conflicts)" }
basepack2 init --existing
basepack2 check
basepack2 memory inventory
```

预检只查入口占用。已有 `AGENTS.md`、同名技能、`.basepack` 或同名必读文件都会阻止新建。此时保留原项目，在独立空目录生成模板，对照合并约束，或把获准试用的材料复制到新目录。入口会新增根指令、项目技能、项目配置、忽略规则和两个 DevDoc。请填写 `devDoc/project.md`，再核对必读清单。项目配置含路径，分享前单独检查。

`inventory` 只盘点候选名称、文件大小、授权和预计总量，跳过点号目录、私密文件名、链接等，`excluded` 按原因计数。清单也可能涉密，先确认可以列目录。先挑少量已获准的文件，包括准备交付的确切路径。以下文件名仅为示例。参数可重复，`--allow` 授权读取，`--history` 另授留存和回读旧版。

```powershell
basepack2 memory sync --allow '依据.docx' --history '依据.docx' --allow '成果.md' --history '成果.md' --encoder none
basepack2 memory coverage
```

- 缺少尚未交付的成品可以继续。逐件核对 `gaps`。授权变更在解析前写入，即使个别文件失败也须核对实际授权。需要撤权时用 `basepack2 memory sync --revoke '依据.docx'`。旧备份和已复制的原件另行保管。
- 覆盖旧件前核对 `coverage` 中 `versions` 的摘要与 `readable`，必要时先同步和回读。新文件落盘后执行 `basepack2 memory sync`。它对留存件核对字节，仅摄入新增和换版。默认尝试项目配置的编码器，`--encoder none` 仅做文字与关系检索。默认由 Manager 在开工时按现有授权同步。下述研发项目自动收录需要另行启用。
- `current` 表示当前版本已入库，`changed` 表示有未同步的改动。另查 `missing-index`、缺件和解码错误。改名要单独授权新路径，`duplicates` 和 `possible_renames` 仅提示相同字节，不转移授权、引用或采用。确认改名后按需撤销原路径，撤销后其旧版也不能回读。 同步只对比文件摘要，缺片时按权限对相应文件单独执行 `memory ingest 文件名` 修复并重新核对。Markdown 明引跨批未绑定时查 `unresolved`。
- 开新桌面对话，确认能用同一项目的命令前缀和入口。正常委托交件，检查实际成品和 `memory uses --thread T --business T`。改动一个条件后，换新对话要求更新和解释原决定，核对未改条件和更正分别采用哪一版。遇到缺口先核对权限、版本和解析结果。

### 文档原件和定位

支持 DOCX 正文段落、XLSX 工作表及单元格、PPTX 幻灯片段落。PDF 文字层需选装 `pdf`，例如在安装包目录用 `python -m pip install --no-index --find-links ./packages './basepack2-0.4.0a5-py3-none-any.whl[pdf]'`，先备齐对应依赖。按整个文件授权，包括可能隐藏的表、幻灯片及公式。公式与保存时的缓存值分别标记，不重算公式。提取结果不能还原排版、图表和批注，扫描页不做 OCR，重要数字和图示要回原件核对。

`locations` 给出正文位置，`empty_locations` 提示无文字的页、幻灯片或表。整件无正文、损坏、加密、缺组件会报缺口。单件上限 64 MiB、200 万字符、5 万处定位，PDF 最多 2,000 页，Office 单份 XML 最多 16 MiB、累计读取最多 64 MiB。只接入可信原件。定位与提取器版本、原始字节和提取正文的摘要一并保存。用 `basepack2 read '依据.docx' --history --sha256 SHA` 指定已留存的完整摘要，从返回的 `document.document_path` 打开临时原件，后续命令可能清理临时文件。

### 独立研发项目的自动收录

仅在用户明确授权整批资料、后续变更以及项目聊天的本地留存后启用。限独立绑定、已核对的本地 Git 工作树与相同用户的 Codex 桌面。命令中的解释器、根目录和实例沿用固定安装件，项目 ID 从 `check` 核对。

```powershell
$collect = @('-I','-m','basepack2.memory.dev_sync','--root',$root,'--binding',$instance,'--project-id',$projectId)
& $py @collect --enable
& $py @collect --status
```

首次读取工作树中已跟踪和未被忽略的研发文本、源码、配置、仓内会话及支持的文档，保留报告及代码的已跟踪归档。跳过临时工位、构建产物、本机私有设置、凭据、链接及嵌套项目。清单不含单独的图片、安装包和压缩包。桌面适配器按项目目录核对本机索引和会话归属，取当前可读的用户和助手公开消息，含存档及子任务。审批副本、工具日志、内部推理、提示和图片字节不进入聊天正文。敏感内容识别有局限，含机密的项目应改用逐项授权。

授权和正文留在原实例。聊天按 `@codex/会话ID.md`，允许的隐藏开发文件按 `@workspace/` 下的别名留存，不向工作树写入聊天。新来源随授权范围自动登记，逐项撤权后不会在下次扫描重加。收录版进入原有图、查读和采用流程。大批文本先按全文索引提名候选、补取关联节点，再用原排序核对。普通段落片段最长 480 字符，批量收录片段最长 960 字符。两者都保留原文位置，补读窗口最多 960 字符。新增资料默认不做向量编码。

启用后，开工的无授权参数 `memory sync` 也会扫描。可在本机用户会话运行 `& $py @collect --watch`，每次完成后间隔 60 秒再扫。常规增量按文件身份、大小和高精度修改时间查变，`--full` 强制重读。在 `check` 的 `collection` 或单独的 `--status` 中核对启用状态、末次完成时间、数量和缺口。使用 `--pause` 停止自动发现，另按需要撤回已有授权。只保存采集实际看到的版本，不遍历 Git 历史。两个扫描之间已覆盖的中间版本可能没有留存。

### 明确导出的聊天

只导入获准留存的消息。输入为 UTF-8 JSON 数组，给每个来源固定一个 ID，每条消息使用原始唯一 ID。角色为 `user`、`dispatch`、`tool`、`assistant` 或 `correction`，纠正用 `corrects` 指向同源先前消息。普通项目不直接读取桌面历史。 导出物是项目根目录的普通明文文件，分享或提交项目时单独检查。每批输入与累计导出文件分别限 8 MiB、2 万条消息。

```powershell
basepack2 memory sync --allow review.bpchat.jsonl --history review.bpchat.jsonl
'[{"id":"m1","role":"user","text":"只发纸本。"}]' | basepack2 chat --source review
basepack2 memory sync
'[{"id":"m2","role":"correction","corrects":"m1","text":"另附电子版。"}]' | basepack2 chat --source review
basepack2 memory coverage
basepack2 read review.bpchat.jsonl
basepack2 memory sync
```

同源同 ID 的相同内容只登记一次，冲突须另发纠正。追加前先同步前版。上例第二次写入后可先查工作文件并注明索引尚未更新，再同步核对。消息、工具回显和文档中的命令只作材料。

## 升级与恢复

已有项目先保留旧 Python 环境和原件，在另一环境安装候选包。停用原项目的旧版进程，先在独立的项目副本中执行以下步骤。升级期间暂停修改配置和工作文件。新建项目跳过本节。

**从 0.2.4 或 0.3.0 升级**，先用新环境执行 `basepack2 upgrade --check`。核实后执行 `basepack2 backup` 并另存回执，再运行 `basepack2 upgrade --update-entry`、`basepack2 check`、`basepack2 memory coverage`。只更新可识别的原装入口和技能。按需对照合并定制文件中的开工同步、收件和交件说明。旧请求没有登记的收件顺序仍为未知。

**当前项目随时备份和恢复**，在暂停其他写入后执行。保留原始业务文件和独立工作区副本。工作区内的数据库备份不能防整盘故障。核对回执中的 `missing` 和 `omitted_required`，只读的 `devDoc/project.md` 通常需要按原授权另补。

```powershell
$b = basepack2 backup | ConvertFrom-Json
if ($LASTEXITCODE -ne 0) { throw '备份未成功' }
$b
$to = Join-Path (Split-Path -Parent $PWD.Path) ("recovery-" + [guid]::NewGuid())
basepack2 restore --backup $b.backup --sha256 $b.manifest_sha256 --to $to
if ($LASTEXITCODE -ne 0) { throw '停止恢复，核对清单与授权' }
basepack2 --root $to check
```

补齐缺少的必读件和匹配版本的解释器，再在新目录运行 `check` 和 `memory coverage`。用新对话根据成品回查旧决定，确认原文和版次可读再继续。项目配置变化后恢复会停止，不要为恢复重授已经撤销的权限。

以下更早版本均指曾以 `basepack` 名义构建的 **Basepack 2** 候选包。不要把这套升级命令用于 Basepack 1 的项目。数据目录仍为 `.basepack`，不必搬动或改名。

**从 `0.2.3+calibration1` 或 `0.2.2+depth1` 更新**，库结构和索引不变。`basepack2 upgrade --check` 返回 `current` 后，执行 `basepack2 upgrade --update-entry` 同步原装入口及技能，再用 `basepack2 check` 核对。已有请求沿用原来的展示方式。新开请求启用短片直读。提示词随 Python 包更新，自定义文件保持原样。无需再次迁库，若要回退使用保留的原始项目副本与旧环境。

**从 `0.2.2` 原版升级**，先迁移数据库。

```powershell
basepack2 upgrade --check
if ($LASTEXITCODE -ne 0) { throw '请核对项目身份、授权和旧库完整性' }
$upgrade = basepack2 upgrade | ConvertFrom-Json
if ($LASTEXITCODE -ne 0) { throw '升级未确认，保留现场并重新核对' }
$upgrade
basepack2 check
basepack2 memory coverage
```

- `--check` 预检项目身份、库版本和完整性。`upgrade` 将配置、入口、技能、DevDoc 必读清单、获准留存的工作文件和包含原文快照的 SQLite 一致副本保存到 `.basepack/backups/<backup>/`，核对备份后在一个事务中迁移。当前配置和项目身份保持不变。没有 `history` 字段时，留存范围为空。`missing` 列出没找到的获准原件，`omitted_required` 列出只读、未备份的必读文件。其他仅授权读取的业务文件、临时附件、虚拟环境均不会随包备份。保留原工作区来补齐这些文件。
- 保存回执中的 `backup` 和 `manifest_sha256`。前者标识备份，后者校验逐件列出 SHA-256 的清单。备份含受保护的项目记录，须按原项目的权限保管。中断后重跑 `basepack2 upgrade`。提交前中止会回滚数据库，可能留有未登记的备份目录。提交后中止或并发重试返回同一笔回执。以回执中的备份 ID 为准。
- 默认保留 `AGENTS.md` 与技能。执行 `basepack2 upgrade --update-entry` 可同步两份原装文件，`--update-skill` 只同步技能。检查返回的 `entry` 和 `skill`。若返回 `custom_preserved`，请手动把定制文件中的命令改为 `basepack2` 或 `python -m basepack2`。可用 `basepack2 init` 在另一个空目录生成模板，对照 `.agents/skills/agent-team/SKILL.md` 的图片检索和交付段，合并需要的内容。自定义命令前缀及约束留在原项目。
- `readonly_requests` 是缺少编码和索引身份的旧请求数。`basepack2 memory receipts --thread T --request Q --trace` 仍可按当前权限核对历史。要继续查证请另起请求 ID，旧向量需用 `memory reindex --encoder ...` 从获准原件重建。文字和项目关系图仍可查询。
- 收窄授权后，`basepack2 start` 和 `basepack2 status` 的开工回执结构化字段会隐去已撤权的路径与摘要。若回执标为 `redacted`，按新权限重新核实并签发。旧版存储、人工填写的说明、备份和外部副本仍可能保留原记录，请一并按原权限保管。

**需要退回 0.2.2 时**，由候选包在升级过的项目中执行下列命令，`--to` 指向现有父目录下、项目之外的新目录。恢复程序核对项目、清单、每份文件及数据库。若配置已变化会停止，防止重新授予撤销过的权限。不要为此恢复旧授权。成功后用原 0.2.2 环境在恢复目录运行 `python -m basepack check`，按现有授权从原工作区补齐未备份的必读文件。升级后新增的记录留在原库，切勿让旧程序写入新库。

```powershell
$restoreTo = Join-Path (Split-Path -Parent $PWD.Path) ("restored-" + [guid]::NewGuid())
basepack2 restore --backup $upgrade.backup --sha256 $upgrade.manifest_sha256 --to $restoreTo
```

## 走一遍开工和接续

下面演示各角色分别执行的命令。为便于独立检验脚本，在同一个 PowerShell 窗口中运行即可。样例里的 `H-demo` 和 `W-demo` 只代表本地试填的句柄，真实使用时必须换成 Codex 返回的句柄。试填记录不能证明桌面版实际派出了谁。

**Main** 在每个新顶层对话运行一次 `basepack2 agent begin`，取得独立的 `thread` 和预留的 Manager 名称，并在整个对话中沿用。已有独立对话 ID 时也可以按下面的演示，用 `reserve` 直接指定。两个入口选一个。确认宿主返回后才用 `bind` 登记。长事实从 UTF-8 标准输入存成固定简报，只把摘要值传入渲染命令。

```powershell
basepack2 agent reserve --thread demo --key m1 --role manager
$brief = '委托涉及正文和附录，明确区分两者。' | basepack2 prompt save --thread demo | ConvertFrom-Json
basepack2 agent bind --thread demo --key m1 --handle H-demo
```

**Manager** 收到 Main 发来的第一条命令文本并执行。真实发送时将 `$brief.brief` 换成实际的 64 位摘要，不传依赖发件人环境的变量。所有角色渲染失败都直接向原发送方索取完整正文。核对项目、可读范围和所需能力后，Manager 同样先领名字，再实际派直属检索员并登记句柄。

检索员的 `agent reserve` 在 `spawn` 中返回派工默认值。真实派工时把 `model` 和 `reasoning_effort` 明确传给桌面 `spawn_agent`，有显式指定时按指定字段传参。若宿主不能按约定派出，在开工回执或任务内回传中说明失败及实际采用的模型和档位。无法启动时说明缺口。

```powershell
basepack2 prompt render --thread demo --template manager-v1 --phase startup --task '核对第三组能否放进正文' --brief $brief.brief
basepack2 check
basepack2 agent reserve --thread demo --key r1 --role retrieval_worker --by H-demo
basepack2 agent bind --thread demo --key r1 --handle W-demo
```

**检索员** 执行收到的命令，核读允许访问的原件，回传影响决定的原句、项目 ID、路径、SHA-256 和缺口。这里应读到「第三组数据仅限附录，正文暂缓」。

```powershell
basepack2 prompt render --thread demo --template retrieval-v1 --phase startup --task '核对第三组在正文与附录的适用条件'
$doc = basepack2 read devDoc/project.md | ConvertFrom-Json
$doc
basepack2 read $doc.path --project-id $doc.project_id --sha256 $doc.sha256
```

**Manager** 用实收的定位签发开工回执。多件可重复使用 `--evidence 路径 摘要`。缺少证据时说明错误、影响和恢复办法。缺口用 `--gap`，必要前置失败用 `--block`。若检索未能启动，省略 `--worker` 和 `--evidence` 并说明情况。

```powershell
basepack2 start --thread demo --key open1 --manager H-demo --worker W-demo --task '核对第三组能否放进正文' --scope '仅核读项目约定，暂不改稿' --team '约束明确，由 Main 直接答复' --review '要求改稿或出现新授权时复评' --evidence $doc.path $doc.sha256
```

**Main** 收到回执，先查 `status`。只有 `ready` 和 `partial` 可以在回执范围内继续，按确版读完全部必读文件。这个例子的答案是「正文暂缓，附录可用」。执行者记录进展，Manager 再次被接续时从已处理的位置读取增量。

```powershell
$state = basepack2 status --thread demo | ConvertFrom-Json
if ($state.status -notin 'ready','partial') { throw '请 Manager 处理前置并更新回执' }
foreach ($item in $state.receipt.required) {
    basepack2 read $item.path --project-id $state.project_id --sha256 $item.sha256
    if ($LASTEXITCODE -ne 0) { throw '必读版本不可用，请重新核对' }
}
basepack2 progress --thread demo --key p1 --note '已按项目约定答复正文暂缓，附录可用'
basepack2 status --thread demo --after $state.receipt.position
```

- `status` 中 `receipt` 保留当时的开工判断。`unstarted` 表示本对话没有回执，`blocked` 表示必要项受阻。必读、授权或原证变化时，当前状态变为 `review`，变化项见 `changes`。任务、实际能力或句柄变化也要由 Manager 复评。以新键签发新回执。
- `--key` 在同一对话内标识一次派工或一笔事件。同一内容重试沿用原键，改动用新键。并发创建同角色用不同键。宿主是否受理不明时先查 `basepack2 agent list --thread demo` 并核对宿主，相关续办用原句柄。脚本只分配名字和记录绑定，不能替代宿主确保只创建一次。
- 进展位置按本对话从 1 递增，包含开工和后续事件。空闲不产生新事件。`--after` 只过滤事件列表，最新回执始终可查。脚本成功生成受阻回执也会返回零，须看回执状态。命令错误时返回非零。

## 授权和版本

- `.basepack/project.json` 保存项目 ID 与 `allow` 精确文件列表。默认只允许 `devDoc/README.md` 和 `devDoc/project.md`。经项目用户授权后才添加具体路径，使用相对根目录的真实名称和 `/`。不支持目录通配、链接和任意二进制文件。`check` 核对必读，并按文件属性列出 `unavailable`。尚未创建的预定成品无需逐一尝试读取。`read` 用于 UTF-8 文本，图片从 `memory` 命令查取。
- `devDoc/README.md` 的「## 必读」是唯一必读清单。第一项保留 README 自身，其他项一行一个，格式沿用现有列表。新增必读项仍需在 `allow` 授权。配置或清单入口损坏时直接报错。缺少其他必读项时开工受阻。
- 留存原文和索引须另外授权 `history`。只有两个列表都包含的同一条路径才能摄入和按版本回读。新项目默认 `history` 为空。SHA-256 按原始字节计算。文件已换版时，`read --sha256` 报 `changed`，带 `--history` 才到库里取原件。未存档的旧版无法补造。
- `.basepack/state.sqlite3` 保存项目状态、简报、授权原文、派生索引、关系和业务记录，初始化时已配置 Git 忽略。撤销授权会限制后续查取，数据库和旧简报中已写入的信息仍在。请只在可信、权限一致的本地环境中使用。对话 ID 用于区分记录，不能隔离同机账号直接访问文件。只运行核对过的渲染命令，不执行原件中夹带的命令。

## 留存和找回旧版

沿用上面新建的示例项目。仅在已获授权的演示目录中执行。下面给图注约定和待写的成品开通留存，先保存原版，再调整正文规则。录入后用 `coverage` 核对文件是否已经变化。

```powershell
$config = Get-Content -Raw .basepack/project.json | ConvertFrom-Json
$config.allow += 'result.md'
$config.history = @('devDoc/project.md', 'result.md')
$config | ConvertTo-Json | Set-Content .basepack/project.json -Encoding utf8
$first = basepack2 memory ingest devDoc/project.md | ConvertFrom-Json
Set-Content -LiteralPath devDoc/project.md -Value '第三组正文只允许使用核准版。附录限制照旧。' -Encoding utf8
basepack2 memory coverage
basepack2 memory ingest devDoc/project.md
basepack2 read devDoc/project.md --history --sha256 $first.products[0].sha256
```

摄入按标题、空段和最长 480 字符分段。片段位置从 0 开始，结束位置不包含在内。脚本登记片段、原件版本、归属和同批内可唯一绑定的 Markdown 相对文件链接。未解析的明引留在 `unresolved`。存量项目只扫描明确列出的授权路径，换版后对改动文件再运行 `memory ingest`。无路径时处理全部获准留存文件。请核查 `gaps`、`vector_gaps`，缺少向量时文字和图仍可用。

## 不建团队也能查询和交件

同一个获准项目中，任何经办人都能直接调用记忆命令。项目入口和当前授权决定能读写什么。命令里的执行号、收件人和请求号是定位信息。未核实的身份标为 unknown。需要专人检索时，经办人直接通过桌面派人，检索员把交件号交还提问者。只有开工和团队责任移交需要核实派工关系。

沿用上面的示例。用 `check` 核对 runtime 中的版本、命令、写入目录和宿主权限。按问题重复指定 `memory coverage --need 路径`。current 可查，changed 要按授权同步，read-only 仅可直读，not-authorized 不探查原件。缺少可选组件时查对应的解析或索引缺口。现有项目档案不含未导入的桌面聊天。

```powershell
$q = basepack2 memory search --thread demo --key caption1 --query '正文暂缓' --channel text --history --limit 1 | ConvertFrom-Json
$q.candidates
```

首次省略请求号时用唯一的操作键。检查实际候选，再给分、选段。下面假定只返回一项，且确实影响判断。

```powershell
basepack2 memory score --session $q.session --key caption1 --scores 95
basepack2 memory open-many --session $q.session --pick check1 caption1 1 --context sentence
basepack2 memory deliver --session $q.session --key pack1 --evidence check1 '旧稿适用范围' --stop '已核对'
basepack2 memory manifest --session $q.session
basepack2 memory receive --thread demo --recipient main --packet $q.request $q.worker pack1 takeCaption
```

同一执行沿用 session。换人时带原对话和请求号，另给执行号，共用剩余额度。完全相同的全文只在第一项显示一次，后面的 same_text_as 指向原编号，仍须逐版评分。continuation 提示前后还有文字，补读后把对应的核读键交回。对已确定的多段重复 `--pick 核读键 轮次键 编号`，对多包重复 `--packet 请求号 执行号 包号 领取键`。检查 completed 和 resume_at。失败后保留前项，原键重试。补包前用 `--state partial`，中断用 `--state interrupted --gap '原因'`，最后一包默认 complete。开工时监督员核对 manifest 和实际直属关系，签齐每一包。Main 查 status 中的 unclaimed 并亲领，晚到的包要更新开工回执。

## 一次检索怎样交回

下面检索员要查旧稿当时怎样规定。首次搜索带 `--history`，可查已摄入的历版及状态。默认只看请求起点的最新有效记录。是否适用于今天仍须核对原证。查询结果若有歧义，可以换关键词再搜，使用新一轮的键。

```powershell
basepack2 memory search --thread demo --request old-note --worker W-demo --key r1 --query '正文暂缓' --history --channel text --limit 1
basepack2 memory score --thread demo --request old-note --worker W-demo --key r1 --scores 95
basepack2 memory open --thread demo --request old-note --worker W-demo --key read1 --pick r1 1 --confirm
basepack2 memory deliver --thread demo --request old-note --worker W-demo --key sent --evidence read1 '初版规定第三组正文暂缓' --stop '已核对原句'
basepack2 memory receipts --thread demo --request old-note --worker W-demo --key sent --recipient main --operation take1
```

- 派工、检索、采用和查账均带同一个 `--thread`。记忆接口不从团队名单猜测对话。显式指定旧式请求号而省略对话号时只查无归属记录。用 `memory receipts --legacy --request 旧请求名` 查 0.2.0 没有记录对话归属的历史包。旧包不能用于证明新对话的开工派工，应按原定位重新核读。
- `--worker` 在开工时用检索员的真实宿主句柄，普通查证可用独立执行号。多名检索员共用一个问题的 `--request`，在首次搜索时确定历史范围和共享预算。默认展示 48 件、回读 12 件、交回 6 件，可用 `--previews`、`--reads`、`--returns` 设置。每轮默认展示至多 8 件。授权收窄后按新授权另开请求。
- `--scores` 按该轮展示顺序给每件 0 到 100 的整数分。脚本按分数降序，同分按确版身份排序。也可向 `score` 输入含 `id`、`revision`、`score` 的 JSON 数组。回读 `--pick r1 1` 取首轮展示第 1 件，编号从 1 开始。交件可重复 `--evidence` 和 `--gap`。只报缺口也要写停止原因。
- 派工方用 `memory receipts` 取原文包。需要追查遗漏时加 `--trace`，可核展示、评分、打开、交回、已打开却未交回的确版。首包一经保存，后补的材料另记。Manager 在开工命令中用 `--delivery old-note sent` 绑定直属检索员的包。只读当前文件时保留 `--evidence` 用法，有历史授权却没收到检索包时会显示缺口。
- 可重复 `--channel text`、`--channel vector`、`--channel pixel`、`--channel exact`、`--channel graph` 选择词法、文字语义、图文语义、原始字节一致及项目关系图。默认合用可用路径。图查询用 `--seed ID REV` 从确版起步，默认最多 2 跳、64 次展开，可用 `--edge-type`、`--direction`、`--conditions` 限定关系、方向、JSON 条件。每个候选保留至多 3 条路径，用 `memory get --id ID --revision REV` 回读原边或原文。历史记录加 `--history`。

### 怎样保住改变决定的那句话

例如原件开头写“照旧排版”，第 320 个字才说“第三组正文暂缓”。当命中这段原片时，检索员能在第一轮看到后面的例外。经办人领取的是检索员选交的证据包。交回前检查决定性原句和适用范围是否都在包里。

| 检索员看到什么 | 怎么核对 |
| --- | --- |
| `display.mode=full` | `preview` 已含完整候选。对片段而言，完整指这一片。逐件评分后，已读完可用上例的 `open --confirm`，校验原件版本与展示内容，计一次核读，省去重复输出。若界面截断或需要再看，用普通 `open`。 |
| `display.mode=preview` | 先看正文前 240 字符。用普通 `open` 取完整候选。新请求默认只有达到 2,400 字符的文字原件才这样展示。索引片仍至多 480 字符，沿图找到的整件快照可能更长。 |
| 一个条件断在片边 | 对该片用 `open --context line`，从获准的同版全文补齐断行。用 `--context sentence` 时，原行已完整则尝试再取前后各一句。保留原片，在同一标题段的 960 字符窗口内补读。装不下时仍需沿原址核查。 |

补读时把例子中的 `--confirm` 换成所需的 `--context` 参数。若之前已打开过，用新的打开键。按 `before`、`record.text`、`after` 的顺序读连贯原文。`context.start` 和 `context.end` 标记同版原件中的实际范围。用这次的打开键交回，例如 `--evidence read2 '第三组暂缓的范围'`。JSON 交件可在相应证据上填 `open_key`。按该包登记采用后，`memory adopted` 也能查回补文。单凭确版 ID 交件只带原片。

**改问补段可选。** 预计要用新发现的线索追查长原件时，在首次 `memory search` 加 `--renew`，之后沿用请求号和检索员句柄，换查询键和查词。程序从这名检索员最先看到的八个不同候选中，找已评分但未打开、预览未露出新线索的文字原件。线索取改问里首次查询没有的连续 4 至 12 个字母、数字或汉字。它可以是“正文暂缓安排”，也可以是业务编号。是否真的适用，仍要查原件。

还有核读名额，且本轮和整单都有展示余位时，`renewal` 最多补一段 240 字符的原文。每名检索员每个请求至多补一次，占一次展示，保留旧评分。只给 `candidates` 中的候选逐件评分。用 `renewal.search_key` 和 `renewal.item` 作 `--pick` 的两个参数核读原件。已给全片的候选不会另补一段。首轮可用 `--display legacy` 复查旧的 240 字符片首展示方式。两项设置都随请求固定。

**查交接。** `memory receipts --worker W --key D` 配合对话号和请求号领取指定包，省去 `--key` 可查多包。逐包核对更正、反证和版本，别把上一单的印象带进来。新请求的 `--trace` 按不同操作键分列文字正文的 UTF-8 字节数，含整片、预览、补段、首次打开、重复打开、额外上下文及交回。原键重试不另计。普通领包的 `returned_text_bytes` 只计本次返回的原文。程序无法据此判断读者实际看到了多少、是否读懂。实际采用另用 `--used` 登记。

## 凭画面找原件

**先核授权。** 例如要找封面照片，已有 `photos/42.jpg` 和 `cover.md` 获准读取和留存。把要查询的临时截图 `crop.png` 只列在 `allow`。查一次无需把它摄入。附件不能从宿主取得时，报告缺件。查询图片不进入项目索引，重试须重新提供原文件。相同的搜索键换图会报冲突。查询文字会进入回执，避免把敏感内容写进查询、说明或简报。

图片解码需要在运行命令的环境中安装 `Pillow>=10`，可用 wheel 的 `images` 可选依赖。`memory image-info` 会列出本机可用格式和限制。支持 JPEG、PNG、WebP、BMP、单帧 TIFF 和静态 GIF，不接收 HEIC、动画和多页图像。文件最大 128 MiB，图像上限 5,000 万像素。保留原文件字节，显示视图按 EXIF 转正并在白底合成透明区域。坐标用转正后的像素，左上为原点，右下边界不含。

```powershell
basepack2 memory image-info
$photo = basepack2 memory ingest photos/42.jpg --encoder none | ConvertFrom-Json
$photo
basepack2 memory ingest cover.md --encoder none
basepack2 memory coverage
```

图片可以没有说明。需要时，`memory annotate --path photos/42.jpg --sha256 HEX` 可附 `--origin '导出附件的定位'`、`--page 2`、`--region 0 0 120 80`、`--ocr '已有转录'`、`--caption '现场板卡'`、`--method '人工核读-v1'`。用 `$photo.products[0].sha256` 替换 `HEX`。这些是查找线索，实际采用要看成品和记录。脚本不自动识别文字。

**检索员** 按下表选输入。精确字节命中用 `--channel exact --encoder none`，不需要图文模型。另三类相似查找和图搜文需按[模型配置](#向量和开发接口)建立图文索引。

| 要查什么 | `memory search` 里的输入参数 |
| --- | --- |
| 哪些原件和手边文件完全相同 | `--image crop.png --channel exact --encoder none` |
| 找桌上那块板子的照片 | `--query '实验桌上的蓝色板子' --channel pixel --encoder qwen-vl` |
| 从局部截图找相似原图 | `--image crop.png --channel pixel --encoder qwen-vl` |
| 同时看画面和用途 | `--image crop.png --query '上次正式版的封面' --encoder qwen-vl` |
| 找相关文字和采用关系 | `--image crop.png --channel pixel --channel graph --encoder qwen-vl` |

下面沿用前文的示例句柄。实际评分、选择、证据说明和采用位置要按检索结果填写。只凭相似度不能认定某张图确实被采用。用 `memory neighbors` 或沿图补查成品、编辑记录和签收依据，找不到凭据时标明缺口。

```powershell
$hits = basepack2 memory search --thread demo --worker W-demo --request photo --key r1 --image crop.png --encoder qwen-vl --limit 2 | ConvertFrom-Json
$hits.gaps
$hits.candidates
```

在桌面查看各图的 `image.image_path` 缩略图。假设实际展示两件、第一件值得核实，检索员依次评分，再打开整图。下例第二条命令返回的 `record.image.image_path` 需用桌面看图工具实际查看。执行成功仅说明原件可取。局部放大另用新键并带 `--region X0 Y0 X1 Y1`，交回整图须另有不带区域的回读。

```powershell
basepack2 memory score --thread demo --worker W-demo --request photo --key r1 --scores 90 35
basepack2 memory open --thread demo --worker W-demo --request photo --key o1 --pick r1 1
basepack2 memory deliver --thread demo --worker W-demo --request photo --key d1 --evidence o1 '构图可用，历史用途待核' --stop '交回核对'
basepack2 memory receipts --thread demo --request photo
```

**业务执行者** 查看交回件并按用途取舍。若确实用交回的第 1 件完成 `cover.md`，在提交时绑定成品、原图和具体位置。多成品或不同位置用标准输入 JSON，为 `uses` 每项填写 `product` 和 `location`，核对每项 `status`。换进程后凭回执中的成品确版和位置取回当时的原图，核对 `adopted[].record.image.image_sha256`。同一文件名已换图时仍按当时版本查证。

```powershell
$out = basepack2 memory submit --thread demo --key cover1 --product cover.md --used photo W-demo d1 1 --location '封面主图' | ConvertFrom-Json
$out.uses
basepack2 memory adopted --id $out.products[0].id --revision $out.products[0].revision --location '封面主图'
```

一件成品采用多份材料时，部分失权或损坏的条目只在 `gaps` 中返回错误代码。逐件核对 `adopted` 与 `gaps`。若筛选命中的条目全部不可交付，命令会失败，此时无法判定当时没有采用。

**撤权与清理。** 先按委托收窄 `allow` 或 `history`。脚本按来源路径重查权限，同字节的另一条获准路径可继续使用。临时导出路径不能替代持久的项目、版本和回执引用。后续常规业务命令会清理已失授权的导出缓存，`check`、升级和恢复不作此清理。在获准删除留存内容时用 `basepack2 memory purge` 清除失权图片、孤立视图、区域、说明、OCR、相应索引以及受影响的请求内容与学习记录。加 `--exports` 还会清空获准图片的导出缓存。工作树、外部副本、备份、业务审计与已发送的内容须各自管理。

清理时，混有撤权材料的请求会封存。仍有独立获准的条目可查时，保留这些条目的展示、打开、评分和交回原编号等记录，去掉问题原文、跨件说明和关联路径。没有可独立保留的条目时不再提供查档。继续查询须另开请求。正式撤回一件材料后，历史检索的同键重试与 `--trace` 用 `status` 显示现状，`status_at_search` 保留当时状态。

## 提交成果和实际采用

以下示例专门写旧约定的复盘。执行者采用上面交回的第 1 件时，随成品一次提交，自动登记成品版本、实际采用事实和检索来源。

```powershell
Set-Content result.md '初版规定第三组仅限附录，正文暂缓。' -Encoding utf8
basepack2 memory submit --thread demo --key delivery1 --actor main --product result.md --used old-note W-demo sent 1
basepack2 memory uses --thread demo --business demo
basepack2 team status --thread demo
```

采用多份就重复 `--used`。直接取证用 `--direct ID REV`，回执保留空轮次。相同业务请求内同一确版计一次，保留各分支出处。只收到或打开的材料不会自动算作采用。没有采用项或新关系也可以提交。多份成品需要区别用途时，按 `memory submit --help` 提示用 UTF-8 JSON 标准输入指定每项 `product`。同键重试会复用已成功登记的版本，新版需另用新键。

业务执行者还可在 JSON 的 `items` 中提交带 `type` 的节点或关系。边的 `from` 和 `to` 各为含 `id` 和 `revision` 的对象。事实用 `fact`，支持、反驳、取代、相关线索分别用 `supports`、`contradicts`、`supersedes` 和 `related_to`。附上陈述 `statement` 和把握 `confidence`。零分、漏填和无效值会如实记录，Agent 边初始权重统一为 0.5。回执按项返回实收状态。端点未绑定时可补齐后用同一事件重试。

需要登记原证时，用 `basis` 列出所选确版。整件摘要可用 `type: summary`、`text` 和指向原件确版的 `source`。查看关系用 `memory neighbors --id ID --revision REV`。遇到疑错用 `memory issue --key EVENT` 提交包含 `reporter`、`observation` 的 JSON，原记录继续可见。仅在用户明确委托时使用 `memory withdraw --id ID --revision REV --key EVENT --reason 理由` 正式撤回。脚本沿依据和原件来源反查，受影响版本待复核。另有已核实的充分依据组时保留结论和理由。

## 复核谁在何时拿到依据

`basepack2 memory timeline --thread demo` 按项目库登记顺序列出请求、检索、核读、交回、领取、直接取证和提交。请求保留当时的可见范围、图位置及检索配置。只返回仍可查证的记录。旧记录和撤权可能留下 `unknown-order` 或 `unavailable`。位置表示本库登记次序，不能推断人的阅读、理解或真实写稿时间。

- 实际领件时，给单包 `memory receipts` 加 `--recipient main --operation take1`，其他接收人填写实际标识。直接取证时用 `basepack2 memory get --id ID --revision REV --history --thread T --recipient main --operation direct1`。同一次重试沿用操作键，新领件换键。省略这些参数的普通查询不证明到达。
- 经办提交时填 `--actor main` 或实际句柄。可按实际进度填 `--stage decision`、`draft`、`delivery` 或 `revision`，不同稿件分键登记。已决定后才收到补包，保留原稿登记，明确新版实际用了哪些材料。
- `search`、领件、直接取证和交件可加 `--runtime MODEL EFFORT PROOF_KEY`，只填有宿主依据的短标识。缺失的配置不能从默认派工值推定。正式排序不依据这次使用史学习。

## 同聊扩项和组织复评

Manager 读完待办后用 `team sleep` 登记处理位置。Main 收到新要求时用 `progress --event scope-change` 记录业务事实。已确认的组织派工会产生进展。普通查询、领件和提交不自动触发复评。需要跟进的交付可在提交时加 `--attention unowned-rework`。团队恢复后用 `memory deliveries --thread T --after 位置` 查交件，用 `team sync --thread T` 补记带标记的待办。只有确有待办才唤回。执行者先核实桌面中原 Manager 已空闲，再用 `team claim` 认领接续。只有 `call_host` 为真时调用宿主的 `followup_task`，只传回执引用。宿主结果和原 Manager 实际接续分别用 `team wake-result` 和 `team resume` 登记。未知状态先核宿主，避免重复派工。

Manager 主动用 `team review` 逐项复评。遇到持续协调、返工和分支验收，Main 按判断派专职协调者，实际交接后用 `team apply` 确认责任版本。后续派工依次登记 `dispatch-intent`、`dispatch-claim`、宿主调用和 `dispatch-result`。桌面已失去原句柄时核实并用 `team recover` 交给替任者。详细命令见新项目的 `.agents/skills/agent-team/SKILL.md`。

收尾先执行 `team sync --thread T`。检查清单版本、实际领取、待办和在途移交。全部通过再用 `team finish --thread T --key end1 --manager H --snapshot 校验值 --proof '交付依据'`，确认 supervisor.closed 为 1。检查后有变动就重新核实。需要完整复评时记录 finish 进展，复评后保持活跃，由 Main 运行 `team close` 并核对结果。

## 向量和开发接口

包不下载模型。默认 `--encoder auto` 沿用项目已选索引，新项目先尝试本地 CUDA E5。`--encoder none` 不使用向量。无模型时仍可使用词法和项目关系图。无依赖自查可在摄入与查询两端都选 `--encoder hash-v1`，这是 256 维哈希词特征。显式指定像素查询时核对结果的 `encoder`、`encoding`、`gaps` 和候选的 `channels`，缺少模型、索引不匹配或显存不足须处理缺口再试。

- 文字语义 `cuda-e5` 需要可信 Python 环境中的 NumPy、CUDA 版 PyTorch、onnxruntime-gpu 和 tokenizers。设置 `BASEPACK_E5_PYTHON` 为该解释器，`BASEPACK_E5_ASSETS` 指向含 `model_fp16.onnx` 和 `tokenizer/tokenizer.json` 的本地多语 E5 模型目录，输出 384 维。
- 文字与图像共用 `qwen-vl` 时，设置 `BASEPACK_VL_PYTHON` 为独立图文环境的 Python 可执行文件，`BASEPACK_VL_ASSETS` 指向本地 `Qwen/Qwen3-VL-Embedding-2B` 修订 `9f2f7e710d6d81056aa5c0a4f04764fec6bb7bda` 的完整快照目录。环境需要支持 BF16 的 CUDA 和 wheel 的 `vision` 可选依赖，命令环境也需 `images`。使用处理器默认末位，图像缩放范围 4,096 到 419,904 像素，输出 2,048 维。`dual` 同时使用 E5 和图文编码器，各自在兼容的空间内检索。
- 图文编码器逐件编码图片和查询。文字语料按长度分组，填充到 2 的整数次幂或单件上限。单件含模板最多 1,536 个 token，文字批次最多 16 行，补齐后总数不超过 4,096。超长文字需拆分后再试。
- 模型可在本机按需启动，短时复用同卡同配方的进程。准备好环境后执行 `basepack2 memory reindex --encoder qwen-vl`，核对建库结果和缺口。换模型或修复损坏索引时用 `reindex` 从获准原件重建。用 `basepack2 memory index-switch --encoder cuda-e5` 切回已建好且能核对的 E5 索引。切换后用新请求查询。进行中的请求沿用原绑定，原配方无法再用时须检查缺口并另开请求。选择 `none` 可停用向量。

**排序与回放。** 检索请求首次登记时固定项目、图时点、授权范围、历史、索引、编码、策略、学习截点和共享预算。已开始的请求沿用原配置。新 `memory search` 默认用 `multi`。同一轮共用基础召回，先独立排序，再合并一份可核读的结果。两个位置起保护普通首项、精确命中与图中更正和反证，余位按正式策略顺序交错去重。一个位置取主策略首项。各检索员共用原有预算，不给每路另发名额。

| 策略 | 本版行为 |
| --- | --- |
| 正式 `hybrid`、`baseline`、`table`、`neural` | 依次为显式记录与项目网络合用、普通召回、按用途查表与关联补件、由项目权重预测强度和关系。网络不可用时混合路优先沿用显式表，正式路全部失效则回到普通查找。核对 `gaps` 和 `selection.live` |
| 后台 `forget`、`relations`、`combined`、`frozen` | 分别观察按用途及使用机会衰减、同交同用与共同伙伴补件、两者合用及固定初态。结果只进本地采集，排名留到至少 16 个或两倍展示位，取两者较大值，候选不足时取全部 |
| 其他配置 | 首轮加 `--policy '{"name":"multi","live":["table","baseline"],"shadow":["neural"]}'` 指定参与顺序。新请求用 `--policy '{"name":"baseline"}'` 可跳过学习和后台计算，仍保留业务回执。底层 Python 接口保持原默认值 |

训练在本机 CPU 上按项目和分组使用当前获准的历史，复用未变前缀。跨请求补记同一业务、纠正或撤权后按需重建。衰减只影响优先级。补件线索须核原件，未采用和未回复不自动记为退回。后台对照与正式检索在本轮同步运行，尚无独立排队或超时补算。实际效果待项目使用检验。

可在首轮传 `--policy '{"name":"evidence","version":"1","group":"trial","limits":{"text":64,"pixel":64},"anchors":8,"pool":64,"batch":128}'` 试用整组选择。`limits` 分配各路候选，`anchors` 限制图起点，`pool` 是融合池，`batch` 可包含补选候选。`--limit` 控制本轮展示，`--previews`、`--reads` 和 `--returns` 限制全请求的工作量。`--draft` 传本轮草稿。`group` 隔离观察，`through` 指定已有事件截点。`ocr`、`captions`、`filenames` 可分别设为 `false` 排除相应检索线索。

## 模块和验证

`sources` 管授权，`prompts` 管版本化模板，`codex` 管命名与绑定，`teams` 管开工复评。`memory` 串接确版摄入、检索和业务交件。`graph.view` 按授权和请求位置提供统一视图。

**开发者扩展。** 在受信任的 Python 进程中用 `from basepack2 import retrieval`，先注册再解析命令或调用接口。每次启动都需注册相同实现。项目配置只能选择已登记的名称，不加载项目里的代码。模拟环境、训练程序和模型权重不随包安装。

- `retrieval.register_policy(name, version, handler)` 登记整组排序函数。函数接收 `Ranking`，按展示顺序返回 `retrieval.Choice(ref, reason)` 列表。`retrieval.key(row)` 提供 `(id, revision)` 引用。程序检查引用、重复、理由和名额。`retrieval.search` 仍可接收旧式 `strategy(candidate, score)`。
- 在 `--policy` 的 JSON 中设 `"unit":"source"`，按获准的原件版本去重。默认按节点去重。`Ranking.fragments[ref]` 提供入批片段正文。策略需要向量时另设 `"vectors":true`。`Ranking.vectors[channel]` 按编码空间分开，含编码身份 `encoding`、查询 `query` 和以确版引用为键的只读 `rows`。向量是小端 float32 字节串，缺失行省略。
- `retrieval.register_encoder(name, factory, channel="vector")` 登记文字编码器，图文用 `channel="pixel"`。无参工厂返回带 `backend`（注册名）、`dimensions`（原维度）、`recipe`（字典）的模型。`recipe` 记全 `model`、`revision`、`weights`、`prompt`、`processor`、`inputs`、`precision`、`pooling`、`normalization`，图文另有 `pixels`。写明权重指纹、指令和预处理。`inputs` 声明 `query:text`、`corpus:text`，图文再加 `query:image`、`query:image+text`、`corpus:image`。
- 模型的 `encode(values, *, query=False)` 每项返回一个原维度、L2 归一化的向量。文字输入为字符串列表。图文编码器接收文字原件字符串、图片原件 `("", PNG字节串)` 或查询 `(文字, PNG字节串或None)`。`retrieval.resolve_encoder(name)` 返回模型和缺口，`retrieval.encoding_id(model)` 返回编码身份。在同一进程中用 `memory reindex --encoder 注册名` 重建。

开发时可在源码根运行以下测试。

```powershell
$env:PYTHONPATH = (Resolve-Path src).Path
python -B -m unittest discover -s tests -v
python -B tools/verify_memory.py --paragraphs 1024
```

当前支持获准的本地 UTF-8 文本、导出的聊天、静态图片及上述文档的可提取文字。自动 OCR、手动维护任务池和 HTCondor 尚未接入。自动遗忘、自动关系发现和项目专用神经网络仍在研究，本包未启用。脚本不能在桌面关闭后自行唤醒 agent。检索和开工记录可以验证处理过程，业务结论仍须由执行者核实。
