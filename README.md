<h1 align="center">水境音乐 · LiquidEcho</h1>

<p align="center">
  <b>Liquid Glass Aesthetics × Real-Time WebGL2 Water Ripples × Native iOS AVAudioEngine DSP Music Player</b><br/>
  <sub>液态玻璃视觉 × 实时水波纹交互 × 原生音频引擎的 iOS 音乐播放器 · Apple App 备案中，即将上架 App Store。</sub>
</p>

<p align="center">
  <img alt="App Store Coming Soon" src="https://img.shields.io/badge/App%20Store-Filing%20in%20Progress%20%7C%20%E5%A4%87%E6%A1%88%E4%B8%AD%E5%8D%B3%E5%B0%86%E4%B8%8A%E6%9E%B6-10B981?style=for-the-badge&logo=appstore&logoColor=white">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-iOS%2017%2B-000000?style=for-the-badge&logo=apple">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-5.0-F05138?style=for-the-badge&logo=swift&logoColor=white">
  <img alt="Render" src="https://img.shields.io/badge/Render-WebGL2%20%2F%20GLSL-007ACC?style=for-the-badge">
  <img alt="Audio" src="https://img.shields.io/badge/Audio-AVAudioEngine-5856D6?style=for-the-badge">
  <img alt="License" src="https://img.shields.io/badge/License-Proprietary%20(Showcase%20Only)-64748B?style=for-the-badge">
</p>

<p align="center">
  <a href="#-english">English</a> •
  <a href="#-中文说明">中文说明</a> •
  <a href="#-visual-gallery--界面实拍">Visual Gallery</a>
</p>

<p align="center">
  <img src="./assets/liquidecho_hero.jpg" alt="LiquidEcho — Liquid Glass Water Ripple Showcase" width="100%" />
</p>

---

## 🌍 English

### Overview

**LiquidEcho (水境音乐)** is a local-first music player crafted for **iOS 17+**. Blending **Apple Liquid Glass** aesthetics with a **custom WebGL2 / GLSL real-time water-ripple refraction & caustics shader**, LiquidEcho turns both fingertip gestures and real-time audio drumbeats into luminous ripples gliding across the album surface.

Designed with a strict **Local-First, Privacy-First** philosophy — **no account, no login, no tracking** — it seamlessly imports both your **Apple Music library** and **local lossless audio (`FLAC` / `WAV` / `MP3` / `M4A` / `AAC`)**, powered by a native `AVAudioEngine` real-time DSP pipeline.

> **Status**: Private TestFlight Beta · **Apple App Store ICP filing is in progress — launching soon on the App Store.** *(This repository is a product showcase only; source code is proprietary and not published.)*

### ✨ Key Features

- **Real-Time WebGL2 / GLSL Water Physics**: Touch gestures and live 512-bin audio energy excite physical water waves, optical refraction, and specular caustics at smooth frame rates.
- **Dynamic Scenes & Liquid Glass UI**: Full-bleed pure cover art (Aurora silk glow, Sakura petals, Fireworks orbs, animated Betta fish, natural light scenes) paired with multi-layer frosted glass settings, 8 liquid progress bar styles, customizable top spectrum visualizers, and portrait/landscape adaptive split-glass layouts.
- **Dual Audio Engine & Native DSP**:
  - Local files run through `AVAudioEngine` with 512-bin real-time FFT spectrum analysis and 4 native DSP presets built from `AVAudioUnitEQ`, `AVAudioUnitDelay`, and `AVAudioUnitReverb`: **Original (auto-bypass)**, **Studio (2.6–6.5 kHz vocal clarity)**, **Concert (spacious hall depth)**, and **3D Surround (Haas micro-delay soundstage widening)**.
  - Apple Music tracks play natively via `MPMusicPlayerController` for full DRM compatibility.
- **Effortless Library & Lyrics Import**: One-tap Apple Music library import (All / Downloaded / Pick), one-tap third-party local track discovery & deduplication, batch `.lrc` lyrics auto-matching with tap-to-seek, Lock Screen / Dynamic Island controls, `WidgetKit` desktop widget, and full **简体中文 / English / 日本語** support.

---

## 📸 Visual Gallery · 界面实拍

### 竖屏动态光影与全屏封面水波（Portrait Views）

| 樱花落瓣 · Sakura Ripples | 极光丝绸 · Aurora Silk | 光影烟花 · Caustics Glow |
| :---: | :---: | :---: |
| <img src="./assets/preview_sakura.jpg" alt="Sakura Ripples Portrait" width="240" /> | <img src="./assets/preview_aurora.jpg" alt="Aurora Silk Portrait" width="240" /> | <img src="./assets/preview_fireworks.jpg" alt="Caustics Glow Portrait" width="240" /> |

| 全屏纯净封面 · 水波折射 | 全屏纯净封面 · 晶莹水珠 | 全屏纯净封面 · 柔光涟漪 |
| :---: | :---: | :---: |
| <img src="./assets/preview_album_ripple.jpg" alt="Full-Bleed Cover Ripple" width="240" /> | <img src="./assets/preview_cover_drop.jpg" alt="Full-Bleed Cover Water Drop" width="240" /> | <img src="./assets/preview_cover_soft.jpg" alt="Full-Bleed Cover Soft Ripples" width="240" /> |

### 横屏液态玻璃分栏（Landscape Split-Glass）

<p align="center">
  <img src="./assets/preview_landscape.jpg" alt="Landscape Liquid Glass Split View" width="88%" />
</p>

---

## 🇨🇳 中文说明

### ✨ 项目简介

**水境音乐（LiquidEcho）** 是一款专为 iOS 设计的本地与资料库音乐播放器。它融合了 **Apple Liquid Glass（液态玻璃）** 设计语言与 **WebGL2 实时水波纹折射着色器**，让音乐不仅听得见，还能在指尖触控与频谱律动中呈现出通透的光影涟漪。

应用采用本地优先（Local-First）架构，**无需注册、无需登录**，支持无缝导入 Apple Music 资料库及本地无损音频，并搭载原生 `AVAudioEngine` 实时音频 DSP 音效管线。目前正处于 **Apple App 备案中，即将正式上架 App Store**。

### 🎨 核心特性

#### 1. 液态玻璃与实时水波纹视觉
* **WebGL2 / GLSL 实时渲染引擎**：支持触控激起物理水波涟漪、光学折射与高光焦散效果，随音乐节奏实时律动。
* **多款动态背景场景**：内置全屏纯净封面（极光柔光球与丝绸波纹、樱花落瓣、光影烟花、灵动斗鱼及多款自然光影动态背景），支持暗色/浅色视觉自适应与横竖屏切换。
* **纯正 iOS 液态玻璃设置界面**：采用多层毛玻璃模糊、顶部光学高光渐变与圆角悬浮分组卡片设计，遵循原生 Apple 视觉规范，默认提供去立体感的扁平化 **「流光描边」** 主题图标（支持深色/浅色模式与多款图标切换）。
* **高度可定制的播控视觉**：内置 8 款液态与光学进度条样式、多款顶部动态频谱可视化风格与播控按钮样式，支持上下布局互换。

#### 2. 原生音频引擎与实时音效（DSP）
* **双引擎播放架构**：
  * 本地导入音频（`FLAC` / `WAV` / `MP3` / `M4A` / `AAC` 等）走 `AVAudioEngine` 管线，支持 512-bin 实时频谱分析与后台/锁屏播放。
  * Apple Music 资料库曲目走系统 `MPMusicPlayerController`，保留原生版权与播放体验。
* **内置四档音效模式**（基于 `AVAudioUnitEQ`、`AVAudioUnitDelay`、`AVAudioUnitReverb` 原生串联）：
  * **原声纯净（Original）**：默认关闭且节点自动 Bypass，零额外性能开销。
  * **录音棚（Studio）**：收紧低频、突出 2.6–6.5 kHz 人声清晰度，搭配轻度近场混响，人声贴耳干净。
  * **演唱会（Concert）**：增强低频氛围与高频空气感，结合大厅混响与柔和反射延迟，模拟现场空间感。
  * **三维环绕（3D Surround）**：通过 Haas 微延迟声场拓宽、V 型空间均衡与包裹感混响，佩戴耳机时立体声场更开阔。
  > *注：受 iOS 系统 DRM 保护机制限制，自定义音效仅对从「文件」等途径导入的本地音频实时生效。*

#### 3. 便捷的曲库与歌词导入
* **一键导入 Apple Music**：授权后可选择「导入全部 Apple Music 歌曲（含云端与已下载）」、「仅导入已下载到本地」或「手动挑选」，无需逐首点击。
* **一键导入本机音乐软件歌曲**：自动扫描媒体库及可访问目录中来自第三方音乐软件的可读取曲目并去重；受沙盒限制未导出的文件可无缝唤起系统「文件」选择器批量添加。
* **批量歌词匹配**：支持导出当前歌单曲名清单，以及从「文件」多选导入 `.lrc` 歌词文件自动按歌名匹配，支持点击歌词跳转播放。

#### 4. 系统级体验与隐私
* **锁屏与灵动岛/控制中心**：支持高清封面显示、后台连续播放与系统播控。
* **桌面小组件（Widget）**：内置 `WidgetKit` 桌面小组件扩展，随时查看与控制当前播放状态。
* **隐私友好**：无自建账号体系、无第三方登录，所有播放列表与设置均本地存储。
* **多语言支持**：完整适配 **简体中文 / English / 日本語**。

### 🛠 技术栈

| 层级 | 技术方案 |
| :--- | :--- |
| **原生容器** | Swift 5.0 / SwiftUI / UIKit (`WKWebView` 桥接) |
| **音频引擎** | `AVAudioEngine` / `AVAudioUnitEQ` / `AVAudioUnitDelay` / `AVAudioUnitReverb` / `MediaPlayer` |
| **渲染引擎** | WebGL2 / 自定义 GLSL 片元着色器 / Canvas 频谱绘制 |
| **系统扩展** | WidgetKit 桌面小组件 |
| **最低兼容** | iOS 17.0+ |

### 📦 获取方式
* **App Store（即将上架）**：目前 **Apple App 备案中**，备案通过后将正式上线 App Store。
* **TestFlight 内测**：支持在 App Store 安装 TestFlight 后通过邀请链接抢先体验。

### 🗺 近期版本演进
* **V40**：重构设置界面为纯正 iOS 液态玻璃风格；更新去立体感的扁平化「流光描边」图标；新增一键导入本机音乐软件歌曲入口。
* **V39**：将「流光描边」设为原生主图标；默认关闭播放器暗色遮罩、开启全屏纯净封面与上下布局互换；Apple Music 一键导入支持全部曲目。
* **V38**：新增液态玻璃空状态引导卡片，升级初始默认背景为极光丝绸光影。
* **V37**：集成 `AVAudioEngine` 原生实时音效（录音棚 / 演唱会 / 三维环绕）。

### 📄 许可与说明
* **本仓库仅作闭源产品展示，不公开任何源码**（All Rights Reserved）。
* Apple Music 为 Apple Inc. 的注册商标；受系统 DRM 权限限制，加密流媒体曲目不支持第三方音频 DSP 二次处理。

---

*Crafted by **Pengduo Li (Ethan Lee)** · PhD Candidate in Optical Engineering & Integrated Circuits @ HIT Shenzhen · Apple Developer · **μ² Studio** (`Solid in Science. Fluid in Design.`).*
