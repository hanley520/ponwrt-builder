# ponwrt-builder（独立构建仓库 · 已推送待构建）

> 状态（2026-12-20）：**远端 `hanley520/ponwrt-builder`（Public）已建仓并推送 main，SHA `31f7712`（18 文件），本地分支 `main` 已追踪 `origin/main`；尚未 dispatch 构建**。私钥 Secret `PONWRT_APK_PRIVATE_KEY` 待配（可选，见下）。本地历史 `594bfe9`→`8ffbe03`→`31f7712`。
> 决策依据：上级 `../`（即 `上游更新与编译/`）的编译文档、项目根 `../../00-索引.md`；评估结论见 2026-12-20 会话（fork ahead 28 / behind 0，源码树与上游仅 3 类差异）。

独立构建仓库：**只放定制件，不放 OpenWrt 源码**。源码在 Actions 里从 fork `hanley520/ponwrt` 按 `SOURCE` 固定 SHA 拉到 `openwrt/` 子目录，再用本仓库文件单向覆盖。这样上游随便更新、fork 随便 Sync，**本仓库永不产生同步冲突**。

对照兄弟仓：`../新SoC评估与替换调研/zwrt-builder/`（双机型）、`../新SoC评估与替换调研/rtl9617c-builder/`（单机型）。本仓沿用 rtl9617c-builder 的单机型骨架。

## 为什么拆（收益）

1. **源码升级只改 `SOURCE` 一个 SHA**，不用 fetch→merge→push→触发 CI 那一套。
2. **ccache key 绑源码 SHA + `run_id`**（修复当前 fork 的 `github.sha` 缺陷）：改 builder 文档/配置不会让缓存失效；同一源码 SHA 下改 config 还能增量写回。这直击 v1.6 编译从 89min 涨到 205min 的根因。
3. Release 发在 builder 仓，用 `github.token`，不需要跨仓 PAT。
4. fork `hanley520/ponwrt` 退为纯上游镜像，只 fast-forward，不再往里塞定制件，永不再 merge 冲突。

## 文件清单（17 个）

| 路径 | 作用 |
|---|---|
| `.github/workflows/release.yml` | 构建 workflow。① clone fork 到 `SOURCE` 固定 SHA 到 `openwrt/`；② 覆盖 configs/feeds/vendor NPU 包；③ apt 403 删微软源；④ ccache restore 绑源码 SHA、key 末尾 `run_id`；⑤ manifest 逐包校验（含 NPU 包）；⑥ 失败上传逐包日志；⑦ Release 发本仓 |
| `configs/release.config` | 定制层（fork 现网基线）：WG/smartdns/xray/iw/nlbwmon/node-exporter/sftp/npu 全包（pbr 已于 12-24 取消） + 只编 `fiberhome_hg5585f-ct`（关 14 个机型，含 #144 的 hg5385f-ct）+ 关三个 404 feed 源 |
| `feeds.conf.default` | 与上游逐行一致的 7 条 feed；覆盖是为了不随 fork 漂移。**airoha_npu feed 行已删**，NPU 包改走 vendor |
| `package/luci-app-airoha-npu/` | vendor 的 NPU 状态页，12 个文件（Makefile / LICENSE / README + status.js + 3 po + rpcd + init.d + uci-defaults + menu.d + acl.d），方案 A 落地 |
| `SOURCE` | 源码 SHA：`a7907636fd1aeaca95bb87c8ad2e781eab799d9a`（fork HEAD = v1.6.1 基线，ahead 28 / behind 0）。可用 workflow 输入 `source_sha` 临时覆盖 |
| `.gitattributes` | `* text=auto eol=lf` |

## 与 fork 现网 workflow 的关键差异

| 项 | 旧（`hanley520/ponwrt` release.yml） | 新（本 builder） |
|---|---|---|
| 源码 | checkout 自身仓库，随 merge/push 滚动 | clone fork 到 `SOURCE` 指定 SHA，再单向覆盖定制件 |
| 触发 | `workflow_dispatch` | `workflow_dispatch`（新增 `source_sha` 输入） |
| 目录 | 源码在根 | 源码在 `openwrt/` 子目录，所有 build 步骤加 `working-directory` |
| NPU 包 | 靠 feed（曾因目录名≠包名被 defconfig 静默丢弃） | vendor 到 `package/`，无 feed 依赖 |
| 包校验 | 无 | manifest 逐包校验 + NPU 包硬校验，缺包即止 |
| ccache key | `ponwrt-ccache-${{ matrix.target }}-${{ github.sha }}` | `ponwrt-ccache-${{ matrix.target }}-${{ env.SOURCE_SHA }}-${{ github.run_id }}` |
| Release | 旧仓 | builder 仓（`github.token`） |
| SOURCE.txt | 无 | 每机型产出，release job 校验一致后合并 |

## 建仓与推送（✅ 已完成于 2026-12-20）

1. ✅ 已建 `hanley520/ponwrt-builder`（Public、非 fork、默认分支 `main`）。
2. ✅ 18 文件（含 `.github/` 隐藏目录）已推到 `main`，SHA `31f7712`；`.gitattributes` 保证 LF 存储。
3. ⏳ **待配（可选）**：Settings → Secrets and variables → Actions → 加 `PONWRT_APK_PRIVATE_KEY`，值 = 旧仓同名 Secret 全文（含 `-----BEGIN...END-----`）。**私钥绝不入库**。详见下方「签名 key 说明」。
4. fork `hanley520/ponwrt` 保持纯上游镜像：升级只做 fast-forward，不再加定制 commit。

### 签名 key 说明（是否需要添加后再构建）

- **不配也能出包**：`release.config` 无签名配置，且 workflow 的 `Load repository signing key` 是条件步骤（`if [ -n "$PONWRT_APK_PRIVATE_KEY" ]`），Secret 为空就跳过，Build/Release 照常成功。
- **影响范围**：配了只是让**在线 apk 仓库可验签**（`apk add` 不报 untrusted）；`sysupgrade.itb` 刷机镜像本身不依赖它。三个 builder 的 workflow 都是同一套条件逻辑，行为一致。
- **建议**：若设备后续会 `apk add` 在线装包，就把旧 fork 的 Secret 值原样复制到 builder 仓（同名 `PONWRT_APK_PRIVATE_KEY`）；若只用固件内置包、不在线装包，可先不配、直接构建验证。

出包（建仓推送后）：

```sh
TOKEN=$(printf "protocol=https\nhost=github.com\n\n" | git credential fill | sed -n 's/^password=//p')
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/hanley520/ponwrt-builder/actions/workflows/release.yml/dispatches \
  -d '{"ref":"main","inputs":{"tag":"v1.6.2","prerelease":"true"}}'
```

- `tag`：Release 标签，首个验证版建议 `v1.6.2`。
- `source_sha`：可选；留空读 `SOURCE`，填了临时覆盖（40 位 SHA）。

产物：`ponwrt-an7581.tar.zst`、`SOURCE.txt`、`sha256sums`，平铺在 Release 页（沿用 fork 现网 tar.zst 打包，与升级脚本兼容）。

## 源码升级流程

1. fork `hanley520/ponwrt` 仅作纯上游镜像：`git fetch upstream master` 后 fast-forward push。
2. 把新的 HEAD SHA 写进 `SOURCE`（40 位）。
3. 若上游改了 release.config 依赖的设备符号（加新机型）或 feeds：更新本仓 `configs/release.config` / `feeds.conf.default`。
4. 若上游改了 NPU 状态页依赖的源码接口：更新本仓 `package/luci-app-airoha-npu/`（12 文件）。
5. push builder 仓再 dispatch。**上游新提交只是「可用」，不自动进包**。

## 首版验证清单（v1.6.2，待执行）

- [ ] dispatch `v1.6.2`，Build an7581 + Create release 全绿
- [ ] `SOURCE.txt` = `Built from source a7907636fd1a...`（或新钉的 SHA）
- [ ] 解包 `ponwrt-an7581.tar.zst`，`bin/targets/airoha/an7581/` 下只有 `fiberhome_hg5585f-ct` 的镜像（无 an7583、无其余 13 机型）
- [ ] manifest 含全部自建包：`luci-app-airoha-npu`、`xray-core`、`smartdns`、`iw`、`nlbwmon`、`node-exporter-lua` 7 子包、`openssh-sftp-server`、WG 四件套
- [ ] workflow 的 Verify 步骤未报 `Package missing from image`
- [ ] ccache：第二轮同 SHA 构建 restore 命中（日志见 `Cache ccache` 的 `Cache restored`）
- [ ] 刷机后 `cat /tmp/sysinfo/board_name` = `fiberhome,hg5585f-ct`，LuCI 有「Airoha NPU」状态页

## v1.6.2 实测与修复（2026-12-22）

- dispatch `v1.6.2` 全绿（run 50643966286），Release 资产在，已刷到 254；Build/Verify 清单均通过（manifest 只列基础 rootfs，设备包需解 squashfs 判）。
- **踩坑**：从 Windows 工作区 `git add` 的 `package/luci-app-airoha-npu/root/` 三个脚本全是 `100644`（丢可执行位），固件里 rpcd 脚本 644 → rpcd 不加载 → ubus 无 `luci.airoha_npu`，NPU 状态页全空。已 `git update-index --chmod=+x` + workflow overlay 步骤加 `chmod 755` 兜底。**下次构建起生效**；设备端可先 `chmod 755 /usr/libexec/rpcd/luci.airoha_npu /etc/init.d/airoha-npu && /etc/init.d/rpcd restart` 临时修。
- 教训：以后从 Windows 往仓库加任何 `root/` 下脚本、`/etc/init.d`、`uci-defaults`，必须确认 git 模式是 `100755`（`git ls-files -s`）。

## v1.6.3-beta.1（2026-12-25，仅带 146 的 WED/NPU 实验版）

- 目的：验证 Enceka `wifi/pbs05-retry-fixes` 的 **146**（`mt7916-release-split-98k-amsdu`）能否消除 `wed=Y npu=1` 下 P7/WDMA 持续丢包。SOURCE 与 release.config 设备选择都不动（单变量）。
- 注入方式：`overlay/mt76/146-*.patch` → workflow overlay 拷到 `openwrt/package/kernel/mt76/patches/120-mt7916-release-split-98k-amsdu.patch`（走 mt76 自带 patches/ 的 quilt 自动应用，不改 Makefile；100-/110- 同机制）。
- 同批带入的既有改动：vendor NPU 页升 Enceka 1.4.0（po 改名 `airoha-npu.po`）、release.config 加 iw/curl/openssl-util/tar/block-mount 并删 pbr、`0cea2f1`（rpcd 等脚本 755）起 workflow chmod 兜底生效。
- 验收：刷后改回 `wed_enable=Y npu_enable=1`，同负载 3 分钟看 `devmem 0x1fb5013c` 增量（目标：由 ~62/s 降到接近 0）+ 微信视频实测。

## 边界

- 2026-12-20 已建仓并 push main；2026-12-22 已 dispatch v1.6.2 并刷机验证（NPU 脚本权限问题见上节，已本地提交待下次构建）。
- 旧 fork 与 v1.6.1 构建继续跑完不受影响；本仓与 v1.6.1 产物并存。
- push 用 GitHub 凭据（token 不落盘）；首次 HTTPS 隧道瞬时 502，重试即成功。
