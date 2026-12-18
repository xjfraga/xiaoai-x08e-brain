# 小爱触屏音箱 Pro 8（X08E）换脑实录

把一台闲置的 Redmi 小爱触屏音箱 Pro 8（型号 X08E，联发科 MT8167，Android 9，2GB 内存）
改造成能接大模型的语音终端：原生小爱保留天气、家居、音乐、闹钟，
开放问题旁路交给大模型回答，用原生嗓子播报。

> 状态：进行中。2026-12-18 晚开工，第一阶段只读探路 + 全量备份，
> 备份双份哈希对不上绝不写任何分区。本文记录全过程，包括失败。

## 为什么不是一键刷机

- open-xiaoai 等成熟项目只支持无屏的 LX06 / OH2P，触屏机型不在名单。
- 同为 MT8167 的触屏家族已有实机先例：X08C 已 ADB 装小智客户端本地唤醒与原厂并存；
  LX04 已 MTK BROM 双备份 eMMC、只写 boot_b + seccfg 首扇区拿到认证 root ADB，
  旁路读原生 ASR 日志接大模型。
- X08E 尚无公开完整教程，本项目是按同芯片路线移植，先探路、后动手。

## 路线

1. **只读探路**：固件版本、USB 枚举、BROM 握手、分区表读取。
2. **全量备份**：eMMC 整片读两遍，SHA256 逐对一致，GPT CRC 通过。
3. **开认证 root ADB**：参照 LX04 方案，只动最小范围，写后双读回验证。
4. **旁路客户端**：读原生语音识别日志，本地规则分流，
   天气/家居/音乐留给原生，开放问题转大模型，原生 TTS 播报，静音门控压抢答。
5. **验收**：物理重启后用嘴问、听答、打断、原生功能复测，逐项记录。

## 能接哪些模型

客户端只认 OpenAI 兼容接口，换模型只改 base_url / model / key 三行：

| 模型 | 接入方式 | 备注 |
|---|---|---|
| 豆包（火山方舟） | OpenAI 兼容 | 首选：已有账号与 key，中文口语好，关思考后首字约 1.5 秒 |
| DeepSeek | OpenAI 兼容 | LX04 先例用的就是它，带联网搜索 |
| 通义千问 Qwen | OpenAI 兼容（百炼） | 维语/中文都行 |
| MiniMax / Kimi | OpenAI 兼容 | LX04 实录主备就是这两家 |
| Gemini | OpenAI 兼容端点 | 需境外出口，家里走东京固定出口 |
| ChatGPT / Claude | 官方 API 或兼容网关 | 需境外出口与付费账号 |
| 本地 Qwen（Ollama） | 局域网 OpenAI 兼容 | 主力机 4060 在线时可用，关机即断，不作主力 |

语音层（如果走小智客户端路线而非旁路日志路线）：
ASR 可选 FunASR 本地 / 豆包流式；TTS 可选豆包流式 / EdgeTTS 免费 / 原生小爱嗓子。
旁路路线直接复用原生 ASR + 原生 TTS，少一层延迟，也少一层故障。

## 安全边界

- 只操作自有设备；不公开序列号、MAC、账号、密钥、内网地址。
- 备份镜像、固件、userdata 永不进仓库（见 .gitignore）。
- 每一步写入前先有可回滚原件与哈希；不确定就停，记录后跳过。

## 过程记录

- [2026-12-18 开工记录](docs/log-2026-12-18.md)
- [今晚施工单](docs/tonight-plan.md)
- [模型选型](docs/models.md)

## 参考

- XiaoSeek LX04：https://github.com/Goldloli/xiaoai-deepseek-lx04
- LX04 MTK root ADB 实录：https://blog.margrop.net/post/xiaomi-lx04-mtk-root-adb-llm-hack/
- X08C 小智改造实录：https://blog.margrop.net/post/xiaomi-x08c-xiaozhi/
- mtkclient：https://github.com/bkerler/mtkclient
- open-xiaoai（仅 LX06/OH2P）：https://github.com/idootop/open-xiaoai

与小米及各模型厂商无官方关联。刷机有变砖风险，后果自负。
