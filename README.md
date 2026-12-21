# 彩票统计 · GitHub Pages 部署说明

本仓库是一个**自动更新的静态站点**：定时工作流在云端抓取开奖数据，重新生成单文件页面，再由部署工作流发布到 GitHub Pages。页面数据已内嵌在 HTML 里，访客打开即用、不需要联网取数，也不需要任何配置。

仓库：`https://github.com/lucky-wren/lottery-app`

访问地址：`https://lucky-wren.github.io/lottery-app/`

## 快速开始：一键部署（Windows）

不想装 git、也不想登录 GitHub 网页时，用包里的 `deploy.bat`：

1. 把 `deploy.bat` 和 `deploy.ps1` 放在解压出来的**仓库根目录**（与 `static/`、`dist/`、`.github/` 同级），两个文件必须同目录
2. 建一个 Token：GitHub → Settings → Developer settings → Personal access tokens
   - 细粒度 PAT（推荐）：Repository access 只选本仓库；Permissions 勾 `Contents: Read and write`、`Workflows: Read and write`、`Actions: Read and write`
   - 经典 PAT：勾 `repo` + `workflow`
3. 双击 `deploy.bat`，在它打开的黑色窗口里粘贴 Token，**输入只显示 `*`**，回车即开始（直接回车＝取消，`Ctrl+C` 退出）。回车后窗口会立刻显示「已读取 Token（N 位），正在校验…」，随后才是网络请求
4. 脚本自动推送文件并创建一次提交，由 push 事件触发「部署到 GitHub Pages」；约 1~2 分钟后按 `Ctrl+F5` 刷新页面

> 仓库默认分支若不是 `main`，把两个 workflow 里的 `branches: [main]` 改成实际分支名；`deploy.ps1` 会自动跟随仓库返回的默认分支，无需手改。
>
> 一键部署会同步 `.github/workflows/` 下两个 yml（内容相同自动跳过）。若仓库里是自行修订的较新版，先把包里的这两个文件换成仓库版本再运行，避免被覆盖。

脚本只推送白名单里的仓库文件（`static/`、`dist/`、`data/`、两个 workflow、构建脚本、文档等），本地不存在的自动跳过；`管理员账号.txt`、`授权码名单.txt`、zip、预览图、测试脚本**不在白名单**。它先比对每个文件的 git blob sha1，内容相同就跳过，重复运行不会产生空提交。用 PAT 提交会正常触发 push 工作流（仓库自带的 `GITHUB_TOKEN` 才会例外）；脚本还会显式触发一次 `deploy-pages.yml` 作为兜底；两者同时发生时 Pages 的 concurrency 会让两次运行排队，属正常。

Token 只在内存中使用，不写文件、不打印、不进提交信息，窗口关闭即消失。建议选 30 天有效期的 Token。

| 提示 | 处理 |
|---|---|
| Token 无效或已过期 | 重新生成 |
| 权限不足 | 补齐 Contents / Workflows / Actions 读写 |
| 找不到仓库 | 检查仓库名与 PAT 的 Repository access |
| 当前目录没找到待推送文件 | 脚本放错位置，移到解压根目录 |
| 未能自动触发部署 | 文件已推送，去 Actions 手动 Run workflow |
| 仓库分支在部署期间被更新 | 重新运行一次脚本 |

只想推核心五个文件（`static/index.html`、单文件版、`license.json`、两个 workflow）时，运行 `powershell -ExecutionPolicy Bypass -File .\deploy.ps1 -Mode core`；改仓库名或分支可用 `-Owner` / `-Repo` / `-Branch`。

---

---

## 一、仓库目录说明

| 路径 | 作用 |
|---|---|
| `.github/workflows/refresh-data.yml` | 定时抓取数据、重建产物、推送提交 |
| `.github/workflows/deploy-pages.yml` | 把单文件版发布为 Pages 首页 |
| `cron_refresh.py` | 定时工作流入口：轮询等开奖、合并数据、触发构建 |
| `crawler.py` | 抓取四个彩种官方接口；请求经境内云函数转发 |
| `build_single.py` | 把数据烤进 HTML，生成单文件版 |
| `build_static.py` | 生成网址版站点（`dist/static_site/`） |
| `pwa_assets.py` | manifest、图标、Service Worker |
| `static/index.html` | 页面源码（所有功能都在这里） |
| `dist/单文件版/彩票统计.html` | **Pages 实际发布的文件**，数据内嵌 |
| `dist/static_site/data/*.json` | 四彩种数据文件，增量合并的基准 |
| `cloud_proxy.py` | 境内云函数源码（也给到 `tools/` 一份） |
| `云代理部署说明.md` | 云函数逐屏部署、验证与排错 |
| `requirements.txt` | 定时工作流安装的 Python 依赖 |

`dist/` 下的产物要提交进仓库：它既是定时抓取的合并基准，也是 Pages 的发布来源。

---

## 二、一次性配置

### 1. 云代理地址（默认已内置，Secret 可选）

定时工作流内置了默认云函数地址 `https://1517806777-0ev4r7t333.ap-guangzhou.tencentscf.com`，**不建任何 Secret 也能正常抓取和部署**，不会因「未配置 Secret」而中断。
> 页面「数据更新」也内置了同一个地址（源码里的 `DEFAULT_PX`），**普通用户打开网址版就能更新福彩数据，不用配 `proxy.json`，也看不到地址输入框**。管理员仍可在本机填自己的地址覆盖；构建时用 `--proxy=off` 可关闭内置默认。三级来源优先级不变：本机 → 站点 `proxy.json` → 内置默认。


如需换成自己的云函数，仓库 → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**：

- Name：`LOTTERY_PROXY`
- Secret：函数 URL 地址，形如 `https://125xxxxxxx-abcdefgh.ap-guangzhou.tencentscf.com`

Secret 有值时优先于内置默认地址；也可直接改 `refresh-data.yml` 里的 `DEFAULT_PROXY`。末尾**不要带 `?url=`**。云函数的部署步骤见 `云代理部署说明.md`，源码在 `cloud_proxy.py`。

### 2. Pages Source 选 GitHub Actions

仓库 → **Settings** → **Pages** → **Build and deployment** → **Source** 选 **GitHub Actions**。

部署工作流用 `actions/deploy-pages@v4` 上传 Pages Artifact，必须选这一项；不要选 `Deploy from a branch`。

### 3. Workflow permissions

仓库 → **Settings** → **Actions** → **General** → **Workflow permissions** 选 **Read and write permissions**，并保存。

定时工作流需要把更新后的 `dist/` 提交回仓库，只读权限会推送失败。

### 4. 手动跑一次

**Actions** → **定时刷新彩票数据** → **Run workflow** → **Run workflow**。

这一步会验证云函数连通性、抓取四彩种、生成产物并推送，并由工作流显式触发部署工作流。之后 **Actions** → **部署到 GitHub Pages** 跑完，站点即可访问。

---

## 三、云函数（境内转发）

GitHub Actions 的 runner 出口 IP 在境外，彩票站按 IP 段风控，直接抓官方接口会返回 403 / 567。云函数部署在境内，出口 IP 不在被封的段里。

抓取脚本把每个官方请求改写成：

```
<函数地址>?url=<URL 编码后的官方接口地址>
```

云函数代请求官方接口，把原文返回给脚本。`cloud_proxy.py` 里写死了域名白名单，只放行 `www.cwl.gov.cn`、`cwl.gov.cn`、`webapi.sporttery.cn`、`www.sporttery.cn`，避免被当作开放代理滥用。

函数 URL 建议配置：

- 授权类型：**开放**（匿名访问，定时工作流不携带凭证）
- CORS：**不启用**，跨域由源码返回的响应头处理；若启用，Allow-Origin 填 `*`、Allow-Methods 勾 `GET`、Expose-Headers 不要留空
- 执行超时：**60 秒**（默认 3 秒会在冷启动时超时）
- 触发器：保持「暂不创建」，建好函数后单独创建函数 URL

验证：浏览器打开 `https://你的地址/?lot=ssq&n=3`，返回双色球 JSON 即可。详细逐屏配置与排错见 `云代理部署说明.md`。

---

## 四、定时抓取工作流 `refresh-data.yml`

触发方式：

| 方式 | 时间（北京） | 用途 |
|---|---|---|
| schedule | 21:43 | 晚于各彩种开奖时刻，配合轮询等官方出数据 |
| schedule | 次日 09:13 | 兜底，补前一天的漏网之鱼 |
| workflow_dispatch | 手动 | 随时可跑，可指定轮询分钟数（默认 12） |
| push 到 main | 代码变更时 | `dist/**` 与 `*.md` 被排除，不会自我循环 |

工作流步骤：

1. 拉取代码、配置 Python 3.11、安装 `requirements.txt`
2. **检查云代理配置与连通性**：打印地址来源（内置默认 / Secret 覆盖），并把最终值写入 `GITHUB_ENV` 供后续步骤使用；请求 `?lot=ssq&n=1` 确认云函数可达。未配置 Secret 不再中断，自检不通只给警告，由后续抓取与 `CHANGED` / `rc` 判定成败
3. `python3 cron_refresh.py --poll-minutes 12`：按开奖日轮询，直到官方最新期号变化；若仓库里最新一期的开奖日期已经是今天（当期已入库），直接跳过等待，不再重复探测官方接口
4. 提交 `dist/`；无变化时写一个心跳提交（公开仓库 60 天无 activity 会被静默禁用定时任务）
5. 用 `gh workflow run deploy-pages.yml` 显式触发部署工作流
6. 任一彩种抓取失败都让 job 变红，已成功的部分照常写入

`LOTTERY_PROXY` 作为 job 级环境变量注入（Secret 优先、内置默认地址兜底），同一份值被 `crawler.py`（转发请求）和 `build_single.py`（构建期常量）读取。

---

## 五、增量抓取与合并

`cron_refresh.py` 先把仓库里已有的 `dist/static_site/data/*.json` 预填到抓取器的磁盘缓存，再以增量模式运行：

| 彩种 | 每次抓取量 |
|---|---|
| 双色球、福彩3D | 最近 60 期 |
| 大乐透、排列三 | 最近 1 页（100 期） |

抓到的新期与已有全量数据按期号合并去重，奖池序列也合并后截断到最近 120 期。这样云函数只需转发小响应，不会因全量历史过大而超时。

保护逻辑：

- 官方最新期号没变就不写入
- 抓取失败回落到过期缓存时，CI 判定为失败，不拿旧数据冒充新数据
- 抓到的期号比仓库已有的还旧，直接放弃本次更新

---

## 六、构建链与部署

```
refresh-data.yml
  └─ cron_refresh.py
       ├─ crawler.py  ──(经境内云函数)──> 官方接口
       ├─ dist/static_site/data/*.json（合并后的全量数据）
       └─ build_single.py → dist/单文件版/彩票统计.html
                                └─ workflow_dispatch 触发 deploy-pages.yml
                                     └─ _site/index.html → GitHub Pages
```

`deploy-pages.yml` 只做一件事：把 `dist/单文件版/彩票统计.html` 复制成 `_site/index.html`，校验文件里含 `EMBEDDED_DATA` 标记后上传并发布。触发条件是手动 Run，或 `refresh-data.yml` 末尾的 `workflow_dispatch` 调用。

> 使用 `GITHUB_TOKEN` 推送的提交不会触发新的 workflow 运行，也不会触发 Pages 生成。因此 `refresh-data.yml` 在推送后显式调用部署工作流，不能依赖 `on: push` 的 `dist/单文件版/**` 路径过滤。

构建期还会把 Secret 地址写成产物里的 `PX_BUILTIN` 常量，作为页面「手动更新」的兜底代理来源。正常阅读不依赖它。

---

## 七、页面里的数据更新

页面有两条相互独立的更新链路，互不影响：

| 链路 | 由谁触发 | 作用范围 |
|---|---|---|
| **云端定时抓取**（主） | `refresh-data.yml` 定时运行 | 重建产物并发布，所有访客看到同一份数据 |
| **手动更新**（补充） | 访客在菜单点「数据更新」 | 只补齐自己这台设备，刷新后保留 |

菜单 → **数据更新** 面板里有四个操作：

- **只更新体彩**：大乐透 / 排列三官方接口开放跨域，浏览器直连，无需任何配置
- **全部更新**：再加双色球 / 福彩3D，这两个接口不开放跨域，需要境内云函数转发
- **重新加载当前彩种**：重新读取页面数据
- **清除本机新增**：清掉本机的手动更新结果，回到页面自带数据，顶部时间也一并还原为构建时刻

**云代理配置（仅管理员）**：管理员登录后，面板底部出现「云代理地址」输入框，填入函数 URL（末尾不要带 `?url=`）→ 保存到本机 → 点「导出站点配置」下载 `proxy.json` → 把文件放到**站点根目录**（与 `index.html` 同级）并提交。之后普通用户打开页面会自动读取该配置，直接点「全部更新」即可，他们看不到输入框，也不需要登录。

代理来源优先级：**本机（管理员）> 站点 `proxy.json` > 构建期内置**。单文件版读不到 `proxy.json`，可用 `设置云代理并重建.bat` 或 `python build_single.py --proxy=地址` 内置。手动更新的新增期只追加、不改写历史期，并且会避开号码越界等脏数据。

**更新时间同步**：只要某个彩种成功返回有效开奖记录，该彩种数据里的 `updatedAt` 就会写成本次时间，顶部「数据更新于」随之刷新并标注「本机」，「已 N 天未更新」的红色提醒也会消失。这个时间按彩种存在本机（`lottery_ou_upd_<彩种>`），刷新页面、CI 重新发布产物后都不会丢；若新产物自带的时间更晚，则以新产物为准。点「清除本机新增」会连时间戳一起清掉，回到构建时刻。

顶部常驻显示**数据更新于**（默认是构建时刻，本机手动更新后改为本次时间）和最新一期摘要。页面是单文件版，数据已内嵌，离线也能查看历史与全部分析功能；Service Worker 会缓存页面，覆盖发布后若看不到变化，按 **Ctrl+F5** 强制刷新，或清一次站点数据 / 用无痕窗口打开。

---

## 八、验证

| 检查项 | 怎么看 |
|---|---|
| 云代理来源正确 | 定时工作流「检查云代理配置与连通性」打印 `云代理来源：内置默认地址` 或 `仓库 Secret`，并打印 `云函数自检 HTTP 200` |
| 抓取成功 | 定时工作流日志里四彩种都输出期数与最新期号，且 `CHANGED=yes` 或无变化心跳 |
| 产物已提交 | 仓库 `dist/单文件版/彩票统计.html` 的提交时间更新 |
| 部署被触发 | 定时工作流末尾打印 `已触发 部署到 GitHub Pages` |
| 部署成功 | **部署到 GitHub Pages** 工作流绿灯 |
| 页面最新 | 强刷后顶部「数据更新于」为刚才的构建时间，最新一期摘要正确 |
| 手动更新可用 | 菜单「数据更新」能打开面板；点「只更新体彩」返回「已是最新」或新增期数 |
| 手动更新时间已同步 | 更新成功后顶部「数据更新于」变成刚才的时间并标注「本机」，红色陈旧提醒消失；刷新页面仍保持；点「清除本机新增」后还原 |
| 代理对普通用户生效 | 站点根目录放好 `proxy.json` 后，普通账号打开面板显示「已配置云代理」，且没有输入框 |

---

## 九、常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 页面 404 | Pages Source 选成了分支部署，仓库根目录没有 `index.html` | Source 改成 **GitHub Actions**，手动 Run 一次部署工作流 |
| 定时工作流打印「云函数自检未通过」警告 | 默认地址临时不可达、函数 URL 失效或授权类型不对 | 先看日志里的「云代理来源」；浏览器打开根路径看自检 JSON；仍失败则建 Secret 指向自己的函数 |
| 云函数自检失败 | 地址失效、授权类型不是「开放」、超时过短 | 浏览器打开根路径看自检 JSON，再按云代理部署说明排查 |
| 抓取返回 403 / 567 | 云函数出口被上游临时限流，或代理地址指向了境外平台 | 等下一次定时运行；确认云函数在境内云 |
| 数据没变化但工作流全绿 | 官方还没出新期；或抓取回落到过期缓存 | 看日志里 `CHANGED=` 与每个彩种的期号输出 |
| 推送失败 `permission denied` | Workflow permissions 是只读 | 改为 **Read and write permissions** |
| 页面看不到更新 | Service Worker 缓存 | Ctrl+F5，或清站点数据 |
| 点「全部更新」福彩提示需配置代理 | 站点没有 `proxy.json`，也没有构建期内置 | 管理员导出 `proxy.json` 放站点根目录；或先只更新体彩 |
| 手动更新提示网络失败 | 官方接口临时限流、云函数不可达，或页面用 `file://` 打开 | 稍后再点、走网址访问；或等云端定时抓取 |
| 仓库产物已更新但页面数据仍是旧的 | `GITHUB_TOKEN` 推送不会触发部署工作流 | 手动 Run 一次「部署到 GitHub Pages」；长期使用请换成本包里带显式触发步骤的 `refresh-data.yml` |
| 定时任务长期不跑 | 公开仓库 60 天无 activity 被禁用 | 工作流每天写心跳提交；长时间停跑后手动 Run 一次恢复 |

---

## 十、安全

- 定时抓取的云函数地址默认写在 `refresh-data.yml`（公开仓库可见，可用 Secret `LOTTERY_PROXY` 覆盖）；页面手动更新仍按「管理员本机 → 站点 `proxy.json` → 构建期 `PX_BUILTIN`」回落，产物不硬编码地址
- 云函数「授权类型 = 开放」意味着任何人可匿名调用，真正的防线是 `cloud_proxy.py` 里的域名白名单，不是 URL 保密
- **含明文的文件不要提交**：`管理员账号.txt`（明文密码）、`授权码名单.txt`（明文授权码）、改密备忘。`lottery-app.zip` 是本地工程包，别整体传到公开仓库
- **`license.json` 必须提交到仓库根目录**：它只含 `salt`、授权码散列、`admin.hash`、有效期，不含任何明文；这些内容构建时本来就要内嵌进公开页面。定时工作流每次重建产物时都会重新读它，仓库里缺了文件，重建出的页面 `LICENSE = null`，管理员与访问授权入口会一起消失
- 定时工作流一天只跑 1~2 次且只抓增量，避免高频请求触发上游限流

---

## 十一、修改管理员密码

页面里管理员登录后，可以在「管理员 → 修改密码」修改密码。**这个改动只对本机立即生效**：页面是纯静态的，密码散列是构建时写进 HTML 的，浏览器改不了它。

要让 Pages 上所有访客都用新密码，二选一：

**方式 A · 用页面导出的配置**

1. 改密成功页点「下载 license.json」（或「复制完整配置」）
2. 用下载的文件覆盖本地工程里的同名文件。它包含页面内嵌的全部授权字段（`salt` / `expire` / `codes` / `sigSalt` / `admin` / `regUrl`）；如果本地 `license.json` 另有自定义字段，请改用方式 B，避免覆盖时丢失
3. 重新构建并推送：

```bash
python build_single.py
python build_static.py
git add dist/ static/
git commit -m "更新管理员密码"
git push
```

**方式 B · 用本地脚本**

```bash
python make_license.py --admin-pass 你的新密码
python build_single.py
python build_static.py
git add dist/ static/
git commit -m "更新管理员密码"
git push
```

`make_license.py` 会同步更新 `管理员账号.txt`，原有授权码、`salt`、`sigSalt`、登记表地址都保留，不会重新签码。

人工 `git push` 会触发 `deploy-pages.yml` 自动部署；定时工作流用 `GITHUB_TOKEN` 推送时不会触发新的工作流运行，由 `refresh-data.yml` 末尾显式调用部署。部署完成后，本机之前的改密记录因为内嵌散列已变化会自动作废，统一以新的内置密码为准。

改密成功页里的新密码明文只显示一次，刷新即消失，可用「下载账号备忘」留底。`管理员账号.txt`、`授权码名单.txt`、含明文密码的备忘文件都不要提交到公开仓库。

---

## 十二、授权功能与 CI 重建

页面源码 `static/index.html` 里是 `var LICENSE = null;`；`build_single.py` / `build_static.py` 在构建时读仓库根目录的 `license.json`，把它替换成内嵌的授权配置。「管理员」「访问授权」「生成授权码」三个菜单项默认 `display:none`，由 `admInitMenu()` 依据 `LICENSE` 是否存在决定显隐。

因此：

- 产物里 `LICENSE` 有值 → 菜单出现「访问授权」「管理员」，管理员登录后多出「生成授权码」
- 产物里 `LICENSE = null` → 这两项按设计隐藏，页面变成无授权版。**这不是源码被删，也不是浏览器缓存**

`cron_refresh.py` 每次抓到新数据都会调用 `build_single.build()` 重新生成 `dist/单文件版/彩票统计.html`。这一步从**仓库当前工作区**读 `license.json`：仓库里没有该文件，重建产物就是无授权版，随后被提交并发布到 Pages。`refresh-data.yml` 里已加「校验授权配置未被构建丢弃」一步，遇到这种静默丢失会直接报红，不再发布。

**恢复步骤**

1. 把工程包里的 `license.json` 放到仓库根目录（与 `README.md`、`.github/` 同级）并提交
2. 确认 `dist/单文件版/彩票统计.html` 里能搜到 `var LICENSE = {`；搜不到就本地跑一次 `python build_single.py` 再推送
3. 手动 Run 一次「定时刷新彩票数据」，日志应打印「校验授权配置未被构建丢弃」且显示「重建产物内嵌授权: 是」
4. 部署完成后强刷页面（`Ctrl+F5`，或清一次站点数据绕开 `sw.js` 缓存），菜单里应重新出现「访问授权」「管理员」

若不想开启访问授权，删掉仓库根目录的 `license.json` 即可，此时两个菜单项不显示属于预期行为。

### 在未激活页面上完成授权

产物启用授权后，未激活的访客打开页面只会看到授权锁屏。锁屏卡片显示本机 4 位设备码，提示把它发给管理员用于生成授权码；卡片上不放置管理员登录入口。标签栏仍保留一个「菜单」按钮，侧边抽屉里的「访问授权」「管理员」照常可用，管理员从这里登录。

管理员本人在这台设备上首次启用时，按下面走一遍：

1. 记下锁屏页显示的 **4 位本机设备码**
2. 点标签栏「菜单」→「管理员」，用 `管理员账号.txt` 里的账号密码登录
3. 登录后进入完整页面，菜单里点「生成授权码」，在「设备绑定」里填入刚才记下的本机 4 位设备码
4. 设置有效期、点「生成」，复制生成的 16 位绑定码
5. 点「退出管理员」回到锁屏，把码填进激活框，点「激活」

给别人的设备授权时，让对方把他的 4 位设备码发来，在「设备绑定」里替换后生成绑定码发给他即可；生成的码自带到期日，不用重新构建或上传页面。

---

## 附：本地重建产物

在自己电脑上可以不依赖云端工作流重新生成页面：

```bash
python build_single.py                      # 用仓库现有数据生成单文件版
python build_single.py --refresh            # 先抓取再生成（直连，境内网络可用）
python build_single.py --proxy=你的地址     # 构建期内置云函数地址
python build_static.py                      # 生成网址版站点
```

Windows 下可用 `设置云代理并重建.bat`、`刷新数据.bat`、`一键更新并推送.bat`。这些是本地维护工具；页面自身另有「数据更新」面板，用于访客即时补齐最新期。
