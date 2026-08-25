# RTOS Insight Lab

RTOS Insight Lab 是一个面向嵌入式软件工程师面试展示的 AI 项目。它是纯静态网页，部署到 GitHub Pages、Vercel、Netlify、Cloudflare Pages 等平台后，面试官可以直接通过公网链接访问，不需要我的电脑开机，也不需要本地服务器。

## 项目简介

这是一个嵌入式 RTOS 调度与日志诊断分析工具。左侧可以配置任务的优先级、周期、最坏执行时间和栈大小；中间会模拟固定优先级抢占式调度，并用时间线展示任务运行情况；右侧可以输入固件日志，系统会用本地轻量 AI 分类器分析可能的故障类型。

## 主要功能

- 固定优先级抢占式 RTOS 调度模拟。
- 支持编辑任务优先级、周期、WCET 和栈大小。
- 可视化展示任务执行时间线和 deadline 标记。
- 自动分析 CPU 利用率、deadline miss 和栈 margin 风险。
- 内置本地 TinyAI 日志分类器，不调用外部 API。
- 可识别 watchdog、堆内存压力、栈溢出、总线超时、音频 underrun、优先级反转、hardfault/assert 等嵌入式常见问题。
- 支持导出 JSON 诊断报告。

## 为什么适合嵌入式软件岗位

- 项目体现了 RTOS 任务调度、优先级、周期任务、WCET、deadline 等嵌入式基础知识。
- 项目覆盖了固件调试中常见的问题类型，例如 watchdog、heap、stack、I2C/SPI timeout、audio DMA underrun 和 hardfault。
- AI 功能不是简单调用大模型接口，而是在浏览器本地实现了一个 Naive Bayes 文本分类器。
- 项目可以独立部署成公网链接，方便面试官直接体验。

## 如何运行

直接用浏览器打开 `index.html` 即可。

项目没有后端、数据库、构建流程和第三方依赖。

## 如何部署到公网

### GitHub Pages

1. 新建一个 GitHub 仓库，例如 `rtos-insight-lab`。
2. 把本项目所有文件上传到仓库根目录。
3. 进入仓库的 `Settings`。
4. 点击左侧 `Pages`。
5. `Source` 选择 `Deploy from a branch`。
6. `Branch` 选择 `main`，目录选择 `/root`。
7. 保存并等待部署完成。

部署完成后的链接格式：

```text
https://你的GitHub用户名.github.io/rtos-insight-lab/
```

### Vercel 或 Netlify

导入 GitHub 仓库后选择静态部署即可，不需要填写构建命令。

## 面试时可以这样介绍

我做了一个嵌入式软件方向的 AI 项目，叫 RTOS Insight Lab。它可以模拟 RTOS 固定优先级抢占式调度，分析任务的 CPU 利用率、deadline miss 和栈空间风险。

右侧的日志诊断模块实现了一个本地 Naive Bayes 分类器，可以根据固件日志识别 watchdog、堆内存不足、栈风险、总线超时、音频 underrun、优先级反转、hardfault/assert 等问题。所有计算都在浏览器完成，不依赖后端服务或外部 AI 接口。

这个项目的目的不是替代真实调试，而是把 RTOS 时序信息和日志信息整理成一个更直观的首轮诊断结果，帮助开发者更快判断问题方向。

## 演示建议

1. 打开 Bluetooth earbud 场景。
2. 修改 `OTAWriter` 的 WCET，观察 CPU 利用率和调度时间线变化。
3. 切换到 Audio pipeline 场景。
4. 在日志框里输入 `i2s underrun`、`malloc failed`、`hardfault` 等关键词。
5. 点击 `Analyze`，查看 AI 分类结果。
6. 点击 `Export report` 导出诊断报告。

## 技术栈

- HTML
- CSS
- JavaScript
- Canvas
- 固定优先级调度模拟
- 本地 Naive Bayes 文本分类器
