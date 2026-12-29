<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/VRChat-Studio/.github/main/profile/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/VRChat-Studio/.github/main/profile/banner-light.svg" />
    <img alt="VRChat-Studio — VRChat Tooling, Shader Engineering & Media Infrastructure" src="https://raw.githubusercontent.com/VRChat-Studio/.github/main/profile/banner-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
  <img alt="C# / .NET" src="https://img.shields.io/badge/C%23%20%2F%20.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
  <img alt="HLSL / SPIR-V" src="https://img.shields.io/badge/HLSL%20%2F%20SPIR--V-1f6feb?style=flat-square&logo=opengl&logoColor=white" />
  <img alt="Unity" src="https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white" />
  <img alt="VRChat Ecosystem" src="https://img.shields.io/badge/VRChat-Ecosystem-0e8a16?style=flat-square" />
</p>

---

### 关于我们 · About

**VRChat-Studio** 是一个专注于 **VRChat 生态工具链、图形与着色器工程、以及轻量媒体基础设施** 的小型工程组织。我们偏好高性能、零冗余依赖、可维护且经得起实测验证的系统实现。

**VRChat-Studio** is an independent engineering collective building **VRChat ecosystem tooling, shader & graphics pipelines, and lightweight media infrastructure**. We focus on performance, minimal runtime overhead, and practical engineering reliability.

---

### 开源项目 · Open-Source Projects

| 项目 · Repository | 语言 · Language | 说明 · Description |
| :--- | :---: | :--- |
| [**`biliurl`**](https://github.com/VRChat-Studio/biliurl) | ![Rust](https://img.shields.io/badge/Rust-DEA584?style=flat-square&logo=rust&logoColor=black) | 高性能 Rust 统一媒体网关后端，面向网易云音乐 / Bilibili / VRChat ProTV（单二进制内嵌 Web 管理面板、约 10 MB 常驻内存、支持逐字歌词与流媒体代理）。<br/>*High-performance Rust unified media gateway for NetEase Cloud Music, Bilibili, and VRChat ProTV — single binary with embedded Web UI, word-by-word lyrics, and Range streaming.* |
| [**`Ruri.ShaderDecompiler`**](https://github.com/VRChat-Studio/Ruri.ShaderDecompiler) | ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=sharp&logoColor=white) | 跨引擎 Shader 二进制反编译库（基于 [`ShiyumeMeguri/Ruri.ShaderDecompiler`](https://github.com/ShiyumeMeguri/Ruri.ShaderDecompiler) 维护与演进），通过符号注入将编译后的字节码还原为高可读性 HLSL 与 ShaderLab 代码。<br/>*Cross-engine shader binary decompiler (maintained fork of `ShiyumeMeguri/Ruri.ShaderDecompiler`) reconstructing readable HLSL & ShaderLab with symbol injection for Unity and Unreal Engine.* |

---

### 技术方向 · Focus Areas

- **媒体与流媒体网关 · Media & Streaming Infrastructure**
  基于 `Rust`（`axum` / `tokio` / `rusqlite`）构建低占用、单二进制的流媒体与播放列表网关，服务 VRChat ProTV / AVPro / UnityPlayer 播放链路。
- **着色器与图形工具链 · Shader & Graphics Engineering**
  面向 Unity / Unreal Engine 的 D3D11 / SPIR-V 字节码解析、符号还原、ShaderLab 关键字作用域推导与变体编译优化。
- **VRChat 与 Unity 实用工程 · VRChat & Unity Tooling**
  以清晰边界、可复现测试和最小运行时依赖为原则，持续打磨面向创作者与开发者的底层基础设施。

---

### 技术栈 · Tech Stack

<p>
  <img alt="Rust" src="https://img.shields.io/badge/Rust-181717?style=flat-square&logo=rust&logoColor=white" />
  <img alt="Tokio" src="https://img.shields.io/badge/Tokio%20%2F%20Axum-24292f?style=flat-square" />
  <img alt="C#" src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=sharp&logoColor=white" />
  <img alt=".NET" src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
  <img alt="Unity" src="https://img.shields.io/badge/Unity-111111?style=flat-square&logo=unity&logoColor=white" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
  <img alt="FFmpeg" src="https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white" />
</p>

---

<p align="center">
  <sub>Built for the VRChat ecosystem · <strong>VRChat-Studio</strong></sub>
</p>
