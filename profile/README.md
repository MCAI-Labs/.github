![皮哥和沐宸在工作台前调试智慧屏。MCAI Labs · 从一行提示词，到一块智慧屏。](https://raw.githubusercontent.com/MCAI-Labs/.github/main/profile/father-son-workbench.svg)

# MCAI Labs · 沐宸AI 开源实验室

**[沐宸AI 技术网站](https://www.mcai-labs.com/)**　·　[在线读教程](https://www.mcai-labs.com/#courses)　·　[智慧屏专题](https://www.mcai-labs.com/smart-display/)　·　[开源项目](https://www.mcai-labs.com/projects/)

我是[皮哥（@byx-darwin）](https://github.com/byx-darwin)，在深圳做了 15 年研发。沐宸是我儿子的名字。有张照片，他歪着脑袋托着脸，旁边有个大大的问号。后来，我把这个小问号藏进了 MCAI Labs 的字母 M 里。

**保持好奇，动手验证。** 为什么在 MoteMQ 里，172 个字符的主题名能通过，171 个反而超限？这里有我读过的源码、做过的实验，也有走过的弯路。

[读品牌故事《一个爸爸，和一个小问号》](https://www.mcai-labs.com/story/)　·　[动手验证这道题](https://www.mcai-labs.com/ai-coding/ai-001/)

**从一行提示词，到一块智慧屏。** 你可以先让 AI 帮你读懂 MoteMQ 的 MQTT 主题校验代码，再用 Rust 算出一帧图像占多少内存，最后到 MoteFrame 里验证缓冲区大小怎样影响刷屏次数。

## 🧭 从哪一课开始？

**[打开沐宸AI 学习导航](https://github.com/MCAI-Labs/roadmap)**　·　[按编号找教程](https://github.com/MCAI-Labs/roadmap/blob/main/articles/index.md)　·　[智慧屏十阶段计划](https://github.com/MCAI-Labs/embedded-rust/tree/main/projects/smart-display)

- **想学 AI 辅助编程**　先用 AI-001 练习写项目约定，再用 OS-001 对照 Rust 源码核验 AI 的回答。
- **想从零做智慧屏**　先用 RS-001 算一帧的字节数，再用 ER-001 模拟屏幕刷新。前两课只需要电脑。

| 栏目 | 第一次来，从这里开始 |
| --- | --- |
| [🤖 AI 编程实战](https://github.com/MCAI-Labs/ai-coding) | [AI-001 · 我的 AGENTS.md 里，哪些话值得留下？](https://github.com/MCAI-Labs/ai-coding/tree/main/03-context-engineering/ai-001-agents-md) |
| [🦀 Rust 100 讲](https://github.com/MCAI-Labs/rust-course) | [RS-001 · 让第一行 Rust 程序算出一帧有多大](https://github.com/MCAI-Labs/rust-course/tree/main/01-getting-started/rs-001-hello-display) |
| [🔌 Rust 嵌入式](https://github.com/MCAI-Labs/embedded-rust) | [ER-001 · 智慧屏省下 48 字节，要多写几次？](https://github.com/MCAI-Labs/embedded-rust/tree/main/09-graphics/er-001-screen-refresh) |
| [📦 开源工坊](https://github.com/MCAI-Labs/open-source-lab) | [OS-001 · MoteMQ 怎样判断一个主题名能不能用？](https://github.com/MCAI-Labs/open-source-lab/tree/main/projects/motemq/os-001-topic-name) |

## 🔬 智慧屏实验 · 省下 48 字节，要多写几次？

假如 AI 把像素缓冲区缩到原来的四分之一，测试也都过了，你会直接合并吗？我会先问，画完同一幅图要多写几次？

先在电脑上模拟刷新一块 **64 × 8 像素**的区域。RGB565 每个像素占 2 字节。一次能装 32 个像素时，画完 512 个像素要写 16 次。换成 8 个像素的缓冲区，就要写 64 次。

| MoteFrame 配置 | 像素缓冲区 | 完整刷新一次的写入次数 |
| --- | ---: | ---: |
| 默认 | 64 字节 | 16 次 |
| `ui-low-memory` | 16 字节 | 64 次 |

**省了 48 字节，多写了 48 次。** 如果每次写入前都要设置显示窗口，这笔开销就值得在板子上量一量。

<details>
<summary><strong>在电脑上跑两组 Rust 测试，无需开发板</strong></summary>

准备好 Git 和 Rust 1.100.1，在一个还没有 `moteframe` 子目录的目录里运行下面的命令。首次运行需要下载依赖。

```sh
git clone https://github.com/byx-darwin/moteframe.git
cd moteframe
git switch --detach 35b8c91660a8775e00839365a049f406f9531667
cargo test --locked --manifest-path examples/ui-low-memory/Cargo.toml
cargo test --locked --manifest-path examples/ui-low-memory/Cargo.toml --features ui-low-memory
```

两次都应看到 `render.rs` 的 14 项测试通过。打开[刷新测试](https://github.com/byx-darwin/moteframe/blob/35b8c91660a8775e00839365a049f406f9531667/examples/ui-low-memory/tests/render.rs)，搜索 `full_image_uses_actual_selected_array_and_bounded_writes`，看它如何核对像素内容和写入次数。

测试统计的是模拟显示接口的调用次数。真实屏幕的帧率和耗电还得在目标板上测。

</details>

**试着把这句话交给 AI**

> 先别改代码。请找出哪些测试能证明两种配置画出的像素一致，再指出哪些数据还不足以判断真机刷新速度。给出文件路径、测试名和验证方法。

## 🧰 皮哥维护的开源项目

| 项目 | 解决什么问题 | 从哪里读起 |
| --- | --- | --- |
| [MoteFrame · 微构](https://github.com/byx-darwin/moteframe) | 用 Rust 在资源有限的设备上处理显示、存储和蓝牙通信 | [低内存 UI 示例](https://github.com/byx-darwin/moteframe/tree/main/examples/ui-low-memory) |
| [WearBase](https://github.com/byx-darwin/wearbase) | 用 Rust 服务端支撑多个 App 的智能穿戴运营后台 | [服务端架构](https://github.com/byx-darwin/wearbase/blob/dev/docs/architecture.md) |
| [MoteMQ](https://github.com/byx-darwin/motemq) | 面向私有化部署的 Rust MQTT 3.1.1 / 5.0 Broker 与管理控制台 | [本机启动与设备联调](https://github.com/byx-darwin/motemq#readme) |
| [gitflow-cli · rgf](https://github.com/byx-darwin/gitflow-cli) | 用同一套 Rust 命令行工具操作 GitHub、GitLab 和 GitCode | [安装与上手](https://github.com/byx-darwin/gitflow-cli#readme) |

## 🤝 一起做实验

想让我下一篇拆哪段代码？欢迎[在这里提选题](https://github.com/MCAI-Labs/.github/issues/new)。写下你想实现的功能、已经试过的办法，以及卡住的那一步。

发现项目问题，可以到对应仓库提 Issue 或 Pull Request。涉及硬件时，请带上板型、固件版本和复现步骤，贴日志前记得隐去设备标识和凭据。

**微信公众号 · 沐宸AI**　｜　[皮哥 @byx-darwin](https://github.com/byx-darwin)　｜　[查看已有选题](https://github.com/MCAI-Labs/.github/issues)

---

<details>
<summary><strong>English Introduction</strong></summary>

MCAI Labs is the open-source home of 沐宸AI, a WeChat publication by [@byx-darwin](https://github.com/byx-darwin), a software engineer based in Shenzhen. Our Chinese-language tutorials cover AI-assisted coding, Rust programming, embedded systems and IoT. Follow the [smart display project](https://github.com/MCAI-Labs/embedded-rust/tree/main/projects/smart-display) or explore [MQTT topic validation in MoteMQ](https://github.com/MCAI-Labs/open-source-lab/tree/main/projects/motemq/os-001-topic-name).

Browse the [learning roadmap](https://github.com/MCAI-Labs/roadmap) or start with the [display experiment](https://github.com/byx-darwin/moteframe/tree/main/examples/ui-low-memory). Reducing the RGB565 buffer from 64 to 16 bytes increases the number of writes from 16 to 64 for the same 64 × 8 image. You can check both configurations on your computer. Measuring frame time and power consumption requires a real board.

</details>

<div align="center">

**保持好奇，动手验证。**

*Stay curious. Build things. Verify them.*

</div>
