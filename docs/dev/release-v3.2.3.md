<!-- Copyright 2026 Qianmo AgentNest Team -->
<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->

# 阡陌 v3.2.3 GitHub Release

使用 `demo/env/beta/ops/model-apply.sh` 的节点，建议更新到 v3.2.3。没有 `flock` 时，多个节点同时写入同一台机器的模型配置，可能一起进入写入区。已有 [v3.2.2](./release-v3.2.2.md) 桌面版的用户无需重装。

## 改动

- 在 Ubuntu 26.04.1 上复现了两个进程同时成功取得同一个保护目录的问题。申请和释放目录锁时，改用已有的 Bun 运行时执行一次非递归目录创建。保留持有者校验、20 秒等待上限和已有的 `flock` 路径。
- 调整四份阡陌测试。控制链路用例先确认对端收到了请求再断线。菜单用例等到过渡完成。浏览器用例对已经移除的子框架核对实际的文档阻止事件。证书目录用例为前后两份撤销清单指定递增的签发时间。消息协议、页面行为和证书校验规则没有改动。

基座的两处检查还受运行环境影响。模型选择用例在测试内隔离 EC2 的实例信息。浏览器工具用例随 Puppeteer 使用对应的 Chrome for Testing。在 Chrome 159 上有 9 个 WebMCP 用例失败，在对应的 Chrome 150 上 12 个用例全部通过。此次只调整测试环境，未更改已安装浏览器，也未解决 Chrome 159 对这些接口的支持差异。

## 下载与校验

- 源码为 `atlas-v3.2.3-source.tar.gz`。改动见 [#301](https://github.com/sweetcornna/atlas/pull/301)。
- 桌面应用代码未变，随附 [v3.2.2](https://github.com/sweetcornna/atlas/releases/tag/v3.2.2) 的原版 `Qmo-0.1.0-macos-arm64.dmg`，两份文件逐字节相同。适用于 Apple 芯片和 macOS 11 及以上，使用 ad-hoc 签名，未经 Apple 公证。随包的 `qmo` 仍对应提交 `f0ac9f65`。
- 下载两个文件和 `SHA256SUMS` 到同一目录，运行 `shasum -a 256 -c SHA256SUMS`。

## 验证范围

- Linux 上用现有夹具和模拟服务核对了三项目录锁用例，另跑八轮并发回收，未见写入重叠。
- macOS 上用 Bun 1.4.4 验证故障用例，完成 PostgreSQL 注册表检查、`qm` 与 `qmo` 构建和冒烟检查。已核对磁盘映像、应用签名和三份随包许可文件。
- 未更新内测环境，未用真实节点进行并发写入。桌面版的安装限制和未实测项目见 [v3.2.2 发行说明](./release-v3.2.2.md)。
