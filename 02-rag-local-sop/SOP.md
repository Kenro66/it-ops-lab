# RAG 问答系统 本地运行 SOP（Windows）

- 适用对象：要在自己的 Windows 电脑上把项目跑起来的人（开发环境，只有本机能访问）
- 项目仓库：https://github.com/Kenro66/262RCOSE45700 ，分支 `main`，提交 `f392483`（2026-12-08）
- 实际执行：2026-12-11、2026-12-16（KST），执行人亲手在本机操作
- 不适用：AWS 线上服务器、团队共享数据库

---

## 0. 系统由哪几部分组成

代码只有一份，运行起来是 3 个独立的程序，加上 1 个外部服务：

| 部分 | 作用 | 怎么跑 | 端口 |
| --- | --- | --- | --- |
| 数据库 | 保存 PDF 切出的原文段落和向量 | Docker 容器（`pgvector/pgvector:pg18`） | 127.0.0.1:5432 |
| 后端 | 解析 PDF、检索、调用模型、校验出处 | Python 3.12 独立环境（`.venv`）+ uvicorn | 127.0.0.1:8000 |
| 前端 | 网页界面；把 `/api` 请求转给后端 | Node + Vite 开发服务器 | 127.0.0.1:8443 |
| 生成模型（外部） | 根据检索到的原文写回答 | 学校 LLM 网关 `gpt-6-sol`，需要个人 Key | — |

请求路线：浏览器 → 前端(8443) → 后端(8000) → 数据库(5432)；后端另外通过网络调用生成模型。

## 1. 开始前要准备的东西（权限与配置）

| 项目 | 本次实际版本 | 说明 |
| --- | --- | --- |
| Windows | 10.0.26300 | 用 Windows PowerShell 执行全部命令 |
| Git | 2.55.0 | 用来下载代码 |
| Docker Desktop | Docker 29.9.2 | 左下角显示 Engine running 才能用 |
| Python | 3.12.10（本机另有 3.13，互不影响） | 必须是 3.12，用 `py -3.12` 调用 |
| Node.js / npm | 26.7.0 / 11.19.0 | 前端用 |
| 网络 | — | 下载 Python 依赖、前端依赖、数据库镜像；首次上传 PDF 时还要下载约 2 GB 的嵌入模型 |
| 生成模型 Key | — | 每人在学校 LLM 平台自己申请；只写进本机 `backend/.env`，不提交、不转发、不截图 |

> 2026-12-09 起 FuriosaAI NPU 停用，配置模板默认的 `furiosa_gemma` 已不能用，本地要改用 `legacy`（学校网关）。

## 2. 窗口分工

全程开 4 个 PowerShell 窗口（Windows 键 → 输入 `powershell` → 左键打开，不需要管理员）：

| 窗口 | 用途 | 运行中会一直占着，不要关 |
| --- | --- | --- |
| A | 下载代码、装依赖、填配置、启动数据库 | 否 |
| B | 后端 | 是 |
| C | 检查命令（health、端口、数据库状态） | 否 |
| D | 前端 | 是 |

---

## 3. 首次准备（只做一次）

### 3.1 下载代码（窗口 A）

```powershell
cd $HOME
git clone https://github.com/Kenro66/262RCOSE45700.git rag-sop
cd rag-sop
git log -1 --format='%h %ad %s' --date=short
git status --short
```

- 成功标志：提交号一行显示 `f392483 2026-12-08 …`，`git status` 没有输出（代码干净）。
- 注意：文件夹名要和电脑上已有的旧副本**不同**（这里用 `rag-sop`）。Docker 按文件夹名区分数据库数据；同名会接着用旧数据库，旧密码对不上就连不上。
- 已有旧副本时不要删除：先用 `git -C <旧路径> status --short` 确认有没有未提交的改动。

### 3.2 建 Python 独立环境、装依赖（窗口 A，实际用时约 9 分钟）

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --timeout 120 --retries 10 -r backend/requirements-cpu.txt
.\.venv\Scripts\python.exe -m pip install --timeout 120 --retries 10 -r backend/requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -c "import sys,torch,FlagEmbedding; print(sys.version); print(torch.__version__); print('imports OK')"
```

- 成功标志：`No broken requirements found.`、`3.12.10`、`2.6.0+cpu`、`imports OK`。
- `imports OK` 只说明库装好了，不代表模型能跑。

### 3.3 建配置文件 `backend/.env`（窗口 A）

**先确认文件存在，再填。**（12/16 实际踩过：没先复制模板，后面的填写命令全部报"找不到路径"。）

```powershell
if (!(Test-Path backend\.env)) { Copy-Item backend\.env.example backend\.env }
Test-Path backend\.env
```

成功标志：显示 `True`。

用记事本打开 `backend\.env`，至少改这 6 项（只写名字和占位符，真实值只在本机）：

```
POSTGRES_PASSWORD=<自己生成的 32 位随机字母数字>
DATABASE_URL=postgresql://rag:<同上密码>@localhost:5432/p4rag
GENERATION_PROFILE=legacy
GENERATION_MODEL=gpt-6-sol
GENERATION_BASE_URL=https://api.baze.co/v1/gateway
GENERATION_API_KEY=<自己在学校 LLM 平台申请的 Key>
```

检查（只显示名字和有没有值，不显示内容）：

```powershell
Get-Content backend\.env -Encoding UTF8 | Where-Object { $_ -match '^(POSTGRES_PASSWORD|DATABASE_URL|GENERATION_PROFILE|GENERATION_MODEL|GENERATION_BASE_URL|GENERATION_API_KEY)=' } | ForEach-Object { $p = $_ -split '=',2; $p[0] + '  (有值: ' + [bool]$p[1].Trim() + ')' }
```

成功标志：6 行都是 `(有值: True)`。

- `.env` 已被 `.gitignore` 排除，不会被提交。万一 Key 被提交或外传：立刻在平台作废并换新 Key（删文件不够，Git 历史里还有）。
- 数据库建好以后再改 `POSTGRES_PASSWORD`，不会自动改数据库里的密码。

---

## 4. 日常启动（顺序：数据库 → 后端 → 前端）

### 4.1 数据库（窗口 A，仓库根目录 `rag-sop`）

先打开 Docker Desktop，等左下角 Engine running。

```powershell
docker compose --env-file backend/.env up -d postgres
docker compose --env-file backend/.env ps
```

- 端口：127.0.0.1:5432
- 成功标志：STATUS 列为 `Up … (healthy)`。刚启动是 `(health: starting)`，等 10 秒再看一次（12/16 实际约 1 分钟内变 healthy）。
- 这个 `healthy` 是 Docker 对数据库自己的检查，只代表数据库正常，和后端无关。
- 首次空数据库会自动建表和向量扩展。
- 若报错含 `access permissions`：Windows 预留了 5432 端口，按 README「启动数据库」一节处理（本次未遇到）。

### 4.2 后端（窗口 B）

```powershell
cd $HOME\rag-sop\backend
..\.venv\Scripts\python.exe -m uvicorn app.main:app --env-file .env --host 127.0.0.1 --port 8000
```

- 端口：127.0.0.1:8000
- 成功标志：出现 `Application startup complete.` 和 `Uvicorn running on http://127.0.0.1:8000`；窗口停在这里不返回提示符，属于正常。
- 检查（窗口 C）：

```powershell
curl.exe -i http://127.0.0.1:8000/health
```

  预期 `HTTP/1.1 200 OK`，内容类似 `{"status":"ok","database":{"version":"18.6 …","vector_extension":true}}`。

- `/health` 含义：200 = 后端在线**且**数据库能连；503 = 后端在线但数据库连不上；连接被拒绝 = 后端没在运行。**它不调用生成模型**，所以 200 不代表问答一定能用。
- 窗口 B 里滚动的 `INFO: … "GET /health HTTP/1.1" 200 OK` 就是访问日志。

### 4.3 前端（窗口 D）

```powershell
cd $HOME\rag-sop\frontend
npm.cmd ci
npm.cmd run dev
```

- `npm.cmd ci` 只在第一次或依赖变动后需要（12/16 实际 7 秒）。
- 端口：127.0.0.1:8443（HTTP，不是 HTTPS）
- 成功标志：出现 `VITE … ready` 和 `Local: http://127.0.0.1:8443/`。
- 用 `npm.cmd` 而不是 `npm`，避免 PowerShell 报"禁止运行脚本"。

### 4.4 网页检查

1. 浏览器打开 `http://127.0.0.1:8443`。
2. 输入工作区代码（例：`sop-test`）→ 进入 → 弹出"是否新建工作区？"时点"新建并进入"。本机是新数据库，没有任何工作区。
3. 成功标志：进入 Documents 页面，**没有**红色提示"无法连接文档服务"。空库显示 0 个文件属于正常。

### 4.5 一张表总结

| 部分 | 启动命令（所在窗口） | 端口 | 成功标志 | 检查方法 | 停止方法 |
| --- | --- | --- | --- | --- | --- |
| 数据库 | `docker compose --env-file backend/.env up -d postgres`（A） | 5432 | `(healthy)` | `docker compose --env-file backend/.env ps` | `docker compose --env-file backend/.env stop postgres` |
| 后端 | `..\.venv\Scripts\python.exe -m uvicorn app.main:app --env-file .env --host 127.0.0.1 --port 8000`（B） | 8000 | `Application startup complete.` | `curl.exe -i http://127.0.0.1:8000/health` → 200；`netstat -ano \| findstr :8000` 有 `LISTENING` | 窗口 B 按 Ctrl+C |
| 前端 | `npm.cmd run dev`（D） | 8443 | `VITE … ready` | 浏览器打开网页、无红色连接错误 | 窗口 D 按 Ctrl+C（问"终止批处理"输入 Y） |

## 5. 停止（顺序与启动相反：前端 → 后端 → 数据库）

1. 窗口 D：Ctrl+C（问 `终止批处理操作吗(Y/N)?` 输入 `Y`）。
2. 窗口 B：Ctrl+C，看到 `Finished server process`。
3. 窗口 C（仓库根目录）：

```powershell
docker compose --env-file backend/.env stop postgres
docker compose --env-file backend/.env ps -a
netstat -ano | findstr ":8000 :8443 :5432"
```

- 成功标志：数据库状态 `Exited`；netstat 没有 `LISTENING`。
- 用 `stop`（停止，数据保留），**不要**用 `down -v`（会删除数据库数据）。

12/16 23:15 实际停止结果：数据库 `Stopped`（0.3 秒），`ps -a` 显示 `Exited (0)`；netstat 只剩 `TIME_WAIT`（刚断开连接留下的记录，几分钟后自动消失），**没有 `LISTENING`**，三个程序都已停止。

## 6. 实际运行记录

| 日期（KST） | 做了什么 | 结果 |
| --- | --- | --- |
| 12/11 | 记录版本；确认本机两份旧副本（停在 10/29 和 10/24 的版本）都没有未提交改动；clone 新副本到 `rag-sop`；建 Python 环境装依赖 | 提交 f392483、代码干净；依赖约 9 分钟装完，`imports OK` |
| 12/16 22:36 | 填 `.env` | 首次失败（漏了复制模板这一步），补上后 6 项都有值 |
| 12/16 22:41 | 启动数据库 | 首次创建网络、数据卷和容器，约 1 分钟 healthy |
| 12/16 22:42 | 启动后端 | `/health` 200，PostgreSQL 18.6，vector 扩展 true |
| 12/16 22:48 | 启动前端、打开网页、新建工作区 `sop-test` | 网页正常 |
| 12/16 22:51–23:10 | 后端停止故障演练 | 见《03-backend-outage-drill/记录.md》 |
| 12/16 23:15 | 按顺序停止前端、后端、数据库 | 数据库 Exited (0)，三个端口都没有 LISTENING |

## 7. 和 README 不一致或 README 没写的地方

1. **配置模板默认值已过时**：`.env.example` 默认 `GENERATION_PROFILE=furiosa_gemma`，但 NPU 12/9 起已停用，本地要改 `legacy` 并填学校网关的 3 项（模板底部注释里有写，README 表格没写明）。
2. **README 第 8 节用 curl 上传和提问的命令没带工作区代码**（请求头 `X-Workspace-Code`）。后来加了工作区功能，后端对没带代码的 `/api/documents`、`/api/chat` 请求返回 400。依据是读代码，**未实测**；本 SOP 改成在网页上操作。
3. **工作区**：README 说示例 PDF 在 `demo` 工作区，这指的是线上网站。本机新数据库里什么都没有，要自己新建工作区。
4. **窗口安排**：README 让"终端 C"同时跑前端和检查命令；实际前端会一直占着窗口，所以本 SOP 单独开了窗口 D。
5. **文件夹命名**：README 没提醒新副本的文件夹名要和旧副本不同（Docker 数据卷按文件夹名区分）。
6. **后端停止时网页报 502**：README 写的是"页面加载文件列表失败"；实际 Network 里状态码是 502，前端窗口显示 `ECONNREFUSED 127.0.0.1:8000`。

## 8. 运行中看到、没有处理的提示

- `npm ci`：`2 vulnerabilities (1 high, 1 critical)`——依赖安全提示，没有执行 `npm audit fix`（会改团队仓库的锁文件）。
- Vite：`Your Vite config uses features that are unsupported by configLoader: 'native'`——将来版本的兼容提示，不影响当前运行。
- pip / npm 有新版本提示——不影响运行，没升级。

## 9. 未验证 / 未完成的范围

- **上传 PDF**（首次需下载约 2 GB 嵌入模型）：未做。
- **问答（生成模型）**：未验证。`.env` 里的 Key 是 10/29 申请的旧 Key，现在是否有效未知。
- agent 模式（`RAG_MODE=agent`）：未验证。
- **只看本 SOP、从停止状态重新启动一遍复验**：未完成。
- 5432 端口被 Windows 预留的情况：本次没遇到，处理方法照抄 README，未实测。
