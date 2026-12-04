# 👋 我是 guiguzi502

> **湖南大学 · 自动化（本科）｜ 目标：2028 电子信息硕士**

一个正在认真备考、也认真折腾代码的普通人。  
喜欢把**数据管道**和**自动化**做成看得见摸得着的东西。

---

## 🧰 技术栈

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,sqlite,git,github,matplotlib,linux,bash,vscode" />
</p>

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?logo=python&logoColor=white)

---

## 📌 精选项目

### 🔬 dsp-lab · 零依赖数字信号处理实验台

> FFT / FIR / IIR / STFT 全部用 Python 标准库从零实现。**主库不 import numpy**，
> 也不用 matplotlib —— 所有图形是手写 SVG 字符串拼出来的，浏览器直接开。

```
360 个用例全过 · 运行时不装任何第三方包 · 比 numpy 慢 76~161 倍（诚实的代价）
```

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api/pin/?username=guiguzi502&repo=dsp-lab&theme=transparent&hide_border=true" width="420" />
</p>

[![CI](https://github.com/guiguzi502/dsp-lab/actions/workflows/test.yml/badge.svg)](https://github.com/guiguzi502/dsp-lab/actions/workflows/test.yml)
![runtime deps](https://img.shields.io/badge/runtime%20deps-none-success)
![license](https://img.shields.io/badge/license-MIT-blue)

> 做的过程里攒了 20 条实测记录——其中 **8 条是真 bug，7 条是我自己的假设错了**。
> 比如"迭代 FFT 比递归快"在纯 Python 里根本不成立：切片在 C 层跑，递归反而赢。
> 还有 IIR 通带鼓包，网上都说怪浮点精度，实测差 11 个数量级，真凶是漏掉了 `z=-1` 的零点。

### 🌤 weather-collector · 天气数据采集与可视化

> 基于 Open-Meteo 免费 API 的**端到端数据工程小项目**：采集 → 清洗 → SQLite 存储 → 可视化 → **每日自动更新**。

```
13 城天气 · REST API · 63 个单元测试 · GitHub Actions 无人值守 · 年度天气账单 · 全国交互地图 · SVG 天气卡
```

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api/pin/?username=guiguzi502&repo=weather-collector&theme=transparent&hide_border=true" width="420" />
</p>

[![GitHub Stars](https://img.shields.io/github/stars/guiguzi502/weather-collector?style=social)](https://github.com/guiguzi502/weather-collector)
[![CI](https://github.com/guiguzi502/weather-collector/actions/workflows/daily.yml/badge.svg)](https://github.com/guiguzi502/weather-collector/actions/workflows/daily.yml)
![license](https://img.shields.io/badge/license-MIT-blue)

> 这个仓库每天都在自动更新数据——欢迎 **Star** ⭐ 支持，也欢迎提 Issue / 建议！

### 🎯 resume-matcher · 简历 vs JD 匹配分析器

> 上传简历 + 粘贴岗位描述 → 输出**可解释**的匹配报告：匹配分数、命中/缺失技能、改进建议、扣分理由（带原文证据）。

```
Streamlit · LLM 结构化打分(JSON) · 规则引擎兜底(离线可用) · PDF/DOCX/TXT/MD 解析 · 8 个单元测试
```

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api/pin/?username=guiguzi502&repo=resume-matcher&theme=transparent&hide_border=true" width="420" />
</p>

**👉 [在线 Demo](https://resume-matcher-502.streamlit.app)**（免费托管，首次打开约 30 秒冷启动）

[![GitHub Stars](https://img.shields.io/github/stars/guiguzi502/resume-matcher?style=social)](https://github.com/guiguzi502/resume-matcher)
![license](https://img.shields.io/badge/license-MIT-blue)

> 考研人自己写的求职工具——"我自己就用得上"是最诚实的 README。欢迎 **Star** ⭐！

### ⚙️ control-lab · 控制系统在线仿真器

> 不用装 MATLAB，打开网页拖滑块调 PID，实时看阶跃响应、Bode、Nyquist、根轨迹。

```
纯 numpy/scipy 手写 · 传递函数代数 · PID 整定 · 4 种输入信号 · 37 个单元测试
```

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api/pin/?username=guiguzi502&repo=control-lab&theme=transparent&hide_border=true" width="420" />
</p>

[![GitHub Stars](https://img.shields.io/github/stars/guiguzi502/control-lab?style=social)](https://github.com/guiguzi502/control-lab)
![license](https://img.shields.io/badge/license-MIT-blue)

> 内置我本科自控实验的直流电机模型（Kp=3 / Ki=15 / Kd=0.05 / N=100），参数原样搬进来对照。

### 🔬 pattern-lab · 模式识别算法实验台

> 全部算法从零手写，**零 sklearn 依赖**。SVM + SMO 自己实现，严格收敛至 KKT 满足。

```
7 个经典数据集 · 6 种分类算法 · 决策边界可视化 · Parzen 窗 / Fisher / PCA · ROC/AUC · 62 个单元测试
```

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api/pin/?username=guiguzi502&repo=pattern-lab&theme=transparent&hide_border=true" width="420" />
</p>

[![GitHub Stars](https://img.shields.io/github/stars/guiguzi502/pattern-lab?style=social)](https://github.com/guiguzi502/pattern-lab)
![license](https://img.shields.io/badge/license-MIT-blue)

> 手写一遍 SMO 之后，才真的明白"支持向量"是什么意思——只有 α>0 的样本影响决策面。

---

## 🔭 现在在做什么

- 📚 **考研备考中**：数学一、信号与系统、英语（目标 2028 电子信息硕士）
- 🛠 折腾**数据小项目**：天气采集、可视化、自动化流水线
- 🧪 手写**课程算法**：数字信号处理、控制系统仿真、模式识别分类器（不用现成库，为了真懂）
- 🤖 玩转 **AI 工具链**：让 AI 当我的开发搭子

## 📈 GitHub 数据

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=guiguzi502&show_icons=true&theme=transparent&hide_border=true&rank_icon=github&include_all_commits=true" width="440" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=guiguzi502&theme=transparent&hide_border=true&layout=compact&langs_count=8" width="440" />
  <br/>
  <img src="https://ghchart.rshah.org/2E86AB/guiguzi502" width="820" alt="贡献图" />
</p>

---

## ✨ 小目标

- [ ] 天气项目攒到 **100 Star** ⭐
- [ ] 考研上岸 🎓
- [ ] 把"编的项目"全变成真的 ✅（进行中）

## 📮 联系我

- 📧 QQ 邮箱：`264589301@qq.com`
- 💬 欢迎交流考研 / Python / AI 工具

---

*这个 README 会和我的绿格子一起，每天长大一点点。* 🌱
