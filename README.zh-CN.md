# Gemini-chan Elements — Antigravity 元素主题皮肤

[English](README.md) · **简体中文** · [日本語](README.ja.md)

一款为 **Google Antigravity** 打造的四元素主题插件，灵感源自 Gemini 4 的化学元素代号：**Oxygen（`08 O` 氧）**、**Carbon（`06 C` 碳）**、**Neon（`10 Ne` 氖）** 与 **Helium（`02 He` 氦）**。与 **[Gemini-chan & Claude-chan Antigravity 侧边栏桌宠](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet)** 无缝联动。

---

## 效果预览

### Gemini · Oxygen（`08 O`，深色）— v2.1.0 新增
![Gemini Oxygen Animated Home](assets/home-oxygen.webp)

### Gemini · Carbon（`06 C`，深色）
![Gemini Carbon Home](previews/01_carbon_home.png)
![Gemini Carbon Chat and Synced Pet](previews/04_carbon_chat_pet.png)

### Gemini · Neon（`10 Ne`，深色）
![Gemini Neon Home](previews/02_neon_home.png)
![Gemini Neon Chat and Synced Pet](previews/05_neon_chat_pet.png)

### Gemini · Helium（`02 He`，浅色）
![Gemini Helium Home](previews/03_helium_home.png)
![Gemini Helium Chat and Synced Pet](previews/06_helium_chat_pet.png)

---

## 包含主题

| 主题 | 模式 | 元素与光谱 | 配色氛围 |
| --- | --- | --- | --- |
| **Gemini · Oxygen** | 深色 | `08 O` · 水庭轻流与顺磁双环 | 中性护眼深炭灰 `#1A1C20`，搭配氧天蓝 `#3B79B8` 点缀与无缝循环动态 WebP 壁纸 |
| **Gemini · Carbon** | 深色 | `06 C` · 石墨烯与钻石折射 | 低眩光深炭灰 `#1B1C20`，搭配暖金细线与钴蓝点缀 |
| **Gemini · Neon** | 深色 | `10 Ne` · `640 nm` 霓虹放电辉光 | 深靛炭灰 `#1A1C25`，搭配柔光珊瑚红与紫罗兰点缀 |
| **Gemini · Helium** | 浅色 | `02 He` · 冰蓝与 `587.6 nm` D3 暖金 | 清透晨雾灰 `#C4CDDB`，搭配锐利深石板灰文字与极光蓝点缀 |

### 设计细节
- **护眼 WCAG AA 对比度**：以长时间日常编码护眼为先——低眩光深炭灰暗色界面与柔和雾灰浅色界面，避免刺眼纯白文字与突兀的语法高亮。
- **主页与聊天页视觉分离**：在 **New Chat（新建对话）** 主页展示动态 Gemini-chan 壁纸（Oxygen 采用无缝循环动态 WebP；Carbon、Neon、Helium 采用 2K CSS 动态 SVG）；进入对话后，Gemini-chan 会悄悄退场，只保留干净的花枝星环背景，确保正文与代码始终清晰易读。
- **原生 CSS 驱动 SVG 动效**：聊天页提供 Oxygen 的淡雅花枝飘瓣与微泡，或右上角缓慢公转的原子电子层（Carbon `2,4`、Neon `2,8`、Helium `2`）与轻柔漂浮的光尘——零脚本、零 Token 消耗，并完整支持系统的 `prefers-reduced-motion` 减弱动态效果设置。
- **桌宠自动同步配色**：搭配 **[Gemini-chan & Claude-chan Antigravity 侧边栏桌宠](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet)** 时，侧边栏桌宠会自动继承当前启用的主题配色。

---

## 安装方式

### 快速安装（macOS / Linux）

直接克隆到 Antigravity 的全局插件目录：

```bash
git clone https://github.com/OrangeOrcaDraws/gemini-chan-theme.git ~/.gemini/config/plugins/gemini-chan-theme
```

### 快速安装（Windows）

**PowerShell：**

```powershell
git clone https://github.com/OrangeOrcaDraws/gemini-chan-theme.git "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme"
```

**命令提示符（CMD）：**

```cmd
git clone https://github.com/OrangeOrcaDraws/gemini-chan-theme.git "%USERPROFILE%\.gemini\config\plugins\gemini-chan-theme"
```

**未安装 Git（下载 ZIP）：** 点击页面上的 **Code → Download ZIP**，解压到 `%USERPROFILE%\.gemini\config\plugins\gemini-chan-theme\`，确保 `plugin.json` 直接位于该文件夹内（不要多套一层子目录），如未立即显示则重启 Antigravity。

### 更新插件

```bash
# macOS / Linux
git -C ~/.gemini/config/plugins/gemini-chan-theme pull

# Windows (PowerShell)
git -C "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme" pull
```

### 在 Antigravity 中启用

1. 在 Antigravity 中打开 **Plugins**（或 **Settings > Appearance > Preset**）。
2. 找到 **Gemini-chan Elements**，点击 **Gemini · Oxygen**、**Gemini · Carbon**、**Gemini · Neon** 或 **Gemini · Helium** 上的 **Apply**。
3. 打开 **New Conversation（新建对话）** 即可看到 2K 主页动态壁纸；进入任意对话可看到星轨聊天背景与右上角动态原子徽章。

随时可在 **Settings > Appearance > Preset** 中切回 **Default** 或其他预设主题。

---

## 协议与致谢

- **插件配置与 SVG 动画代码**：MIT License（详见 [LICENSE](LICENSE)）。
- **Gemini-chan 插画与壁纸美术**：由 [@OrangeOrcaDraws](https://x.com/OrangeOrcaDraws) 创作，以 CC BY-NC-SA 4.0 协议共享，供个人主题使用。
- LLM-chan 角色设定灵感源自 ZipZipPipe 与开源 LLM-chan 社区（CC BY-NC-SA 4.0）。
