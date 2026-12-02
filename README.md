<div align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/profile-typing-still.svg">
    <img src="./assets/profile-typing.svg" width="800" alt="Serein1t · Education software and AI applications">
  </picture>
  <p><strong>AI 应用开发 · 教育软件 · 交互设计</strong></p>
  <p>从课件生成讲稿，在虚拟教室验证节能规则，为香港求职者设计申请工作区。<br>香港教育大学</p>
  <p><a href="https://github.com/syt1126/lecture-studio#readme">看备课演示</a> &nbsp;·&nbsp; <a href="https://github.com/syt1126/campus-engineer/blob/main/downloads/CampusEngineer-Windows-v0.3-public.zip">下载教学游戏</a> &nbsp;·&nbsp; <a href="https://hk-graduate-copilot-beta.serein1t.chatgpt.site/">试用 HK Copilot</a></p>
</div>

## 代表作品

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/workflow-traces-still.svg">
  <img src="./assets/workflow-traces.svg" width="660" alt="Lecture Studio 从课件到讲稿；Campus Engineer 读取传感器；HK Copilot 搜索、筛选和跟进职位">
</picture>

### Lecture Studio · 一页课件，三种讲法

面向老师的 Windows 备课工作台。原课件和可编辑讲稿并排显示，老师可以比较三种讲解思路，再把教学材料导出为可编辑的 PowerPoint。产品演示用一张没写排号的电影票，展示一道课堂提问是怎么来的。

[看产品演示 ↗](https://github.com/syt1126/lecture-studio#readme)

### Campus Engineer · 一间空教室，为什么还在耗电？

用 Unity / C# 做的教学游戏。玩家读取传感器，修改节能规则，再用反例检查自己的判断。公开源码版通过 **46 项 Unity 场景集成检查**。

[查看源码与试玩 ↗](https://github.com/syt1126/campus-engineer) · [查看验证记录 ↗](https://github.com/syt1126/campus-engineer/blob/main/docs/VALIDATION.md)

### HK Copilot · 从找到职位到准备申请

面向香港及深圳求职者。把职位搜索、条件筛选、申请资料准备和进度跟进放在一个工作区，方便逐个判断和跟进机会。

[打开公开试用版 ↗](https://hk-graduate-copilot-beta.serein1t.chatgpt.site/)

## 更多项目

- **[StarLink Pro](https://github.com/syt1126/StarLink-Pro-app)** · 观测控制台用 Astrometry.net 解析星图，通过 UDP 把目标坐标发送给 [M5Stack 双轴控制器](https://github.com/syt1126/StarLink_pro)。
- **[Bird Recognizer](https://github.com/syt1126/Bird-Recognizer)** · 用 YOLOv8 识别六种常见鸟类，在 Gradio 网页上标出位置和置信度。

## 技术栈

| 方向 | 技术 | 项目应用 |
| --- | --- | --- |
| AI 与计算机视觉 | `Python` `llama.cpp` `LLM API` `YOLOv8` `OpenCV` `Gradio` `Hugging Face Spaces` | Lecture Studio 接入本机模型和云端接口。Bird Recognizer 完成识别、图像标注和网页演示。 |
| Web 与桌面应用 | `JavaScript` `HTML` `CSS` `Node.js` `Supabase` `Capacitor` `C#` `WebView2` | HK Copilot 的 Web、数据和移动端封装。Lecture Studio 的 Windows 桌面界面。 |
| 游戏与交互 | `Unity` `C#` | Campus Engineer 的传感器模拟、规则实验和 3D 场景交互。 |
| 硬件与通信 | `Flet` `asyncio` `ESP32 / M5Stack` `MicroPython / UiFlow` `UDP` | StarLink Pro 的观测界面、异步星图处理和双轴控制。 |

**也用过**　`C` `C++` `SQL` · `Blender` `3ds Max` `Premiere Pro`
