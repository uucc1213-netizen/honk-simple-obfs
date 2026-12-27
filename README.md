# honk-simple-obfs

[daeuniverse/honk](https://github.com/daeuniverse/honk) 的个人分支补丁：给 Shadowsocks 出站加上 **simple-obfs 插件**支持（http / tls 两种模式），官方暂不支持（上游 issue #83 已关闭拒绝）。

## 与官方的区别

只加 simple-obfs 一个插件，其余不动：

- 新增 `crates/honk-outbound/src/proxy/shadowsocks/obfs.rs`：simple-obfs 客户端，framing 照 mihomo 实现，读路径半包安全。
- SS 三条 TCP 拨号路径外层套 obfs；不支持的插件拨号直接报错，不静默裸连。
- 订阅准入放行 obfs 节点（Clash / SIP008 / sing-box / Surge / QX 格式），其它插件仍丢弃并警告。
- UDP 不走 obfs（协议本身只支持 TCP，与 mihomo 相同）：obfs 节点的 UDP 按 SS 原生直连，机场只开 TCP 时 UDP 不通，TCP 不受影响。

当前补丁基于上游 main `62465a1`（v0.1.0-beta.8 + 6 个提交），已在 iStoreOS 软路由生产验证（musl 静态 + 真 eBPF + native-ui 面板，机场节点延迟 88–141ms）。

## 仓库结构

这是补丁仓库，不存整份源码：

- `honk-simple-obfs.patch` — 补丁本体（8 文件）
- `.github/workflows/build-release.yml` — 自动编译发布：克隆上游指定提交 → 贴补丁 → 跑 obfs 测试 → `just build-musl-embedded-ui`（eBPF + musl 静态 + 面板）→ 发 Release 附二进制

## 更新流程（每次官方更新）

1. 上游出新版后，把 workflow 里的 `UPSTREAM_REF` 改成新提交（或手动触发时填 ref）。
2. 触发 workflow；补丁贴不上会在 `git apply` 步骤失败，需手动对齐冲突（大概率在 subscription 准入和 shadowsocks dial 三处）后更新 patch 再推。
3. 编译通过自动发 Release，下载 `honk-core` 替换路由器 `/usr/bin/honk-core` 后重启 Honk。

由维护者（老蘑菇）在每周 Honk 更新检查时手动触发打包发布，不做无人值守自动发布——新版先旁路验证再上生产。

## 注意

- iStoreOS 面板一键升级 Honk 会覆盖自编译版，obfs 随之失效。升级前先按上面流程重编，或接受暂时失去 obfs 节点。
- 替换二进制前备份现行版，出问题覆盖回去重启即回滚。
- 本项目遵循上游 GPL-3.0 许可。
