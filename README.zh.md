# ygocli

**[English](README.md) | 中文**

**面向已准备好、协议版本为 `0x1362` 的 YGOPro 房间的 C++ 文本客户端原型。** 构建的程序叫 `ygomcp`。它作为玩家加入现有房间，通过 MCP stdio 读取局面、回答提示和查看战报。它不能创建房间或运行单机决斗；没有安装包或公开体验服务器。

1. 在 Linux / WSL 按[构建步骤](README.md#build-ygomcp-on-linux-or-wsl)克隆并构建。nlohmann/json 3.12.0 与 SQLite 3.50.4 的来源和校验值已列出，无需初始化 `script` 子模块。
2. 按[首次 stdio 检查](README.md#first-stdio-check-no-room)在独立的纯回环网络命名空间测试初始化、六项工具和一张现场生成的虚构卡片查询。此步骤仅接受 TCP 连接，**没有房间，也没有获准入房**。
3. 若有获准使用的兼容房间，按[接入已准备好的房间](README.md#connect-to-a-prepared-room)启动 `./ygomcp -d … -h … -p … -w … -n … --carddb …`。房主须验证隔离，等两位玩家入房且就绪后开始。用 `ygo_state` 查看提示、`ygo_choose` 回答、`ygo_log` 查看战报。退出码或断开连接不等于胜负。

[阶段验收记录](COMPLETION.md)：此前用相同三处修复、两个真实 `ygomcp` 客户端和另行准备的隔离宿主，自然打到一方 LP 为零，双方正确报告胜负。但干净公开检出仍没有经过验证的端到端宿主构建与隔离建房流程。这是原型阶段结果，不是项目完成声明。

[许可证](LICENSE) · [贡献](CONTRIBUTING.md) · [反馈](https://github.com/ZisIsNotZis/ygocli/issues)
