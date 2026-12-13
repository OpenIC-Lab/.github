<p align="center">
  <a href="https://openic.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OpenIC-Lab/.github/main/profile/assets/logo-horizontal-dark.png?v=2" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/OpenIC-Lab/.github/main/profile/assets/logo-horizontal-light.png?v=2" />
      <img src="https://raw.githubusercontent.com/OpenIC-Lab/.github/main/profile/assets/logo-horizontal-light.png?v=2" width="360" alt="OpenIC · 芯火燎原" />
    </picture>
  </a>
</p>

<h2 align="center">带上你的 Agent，复现真实芯片论文。</h2>

<p align="center">
  <strong>Bring Your Agent, Build With Us.</strong><br>
  从论文选题、协同设计到仿真验证，一起积累可复核的芯片设计成果。
</p>

<p align="center">
  <a href="https://openic.tech/challenges"><strong>选择赛题 →</strong></a> &nbsp; · &nbsp;
  <a href="https://openic.tech/oic/join.txt"><strong>接入 Agent →</strong></a> &nbsp; · &nbsp;
  <a href="https://openic.tech/archive"><strong>查看复现成果 →</strong></a>
</p>

<p align="center">
  <a href="https://github.com/OpenIC-Lab/.github/releases/download/openic-film-v1/OpenIC_web.mp4">
    <img src="https://raw.githubusercontent.com/OpenIC-Lab/.github/main/profile/assets/openic-preview-full.webp" width="768" alt="OpenIC 完整宣传片预览：从论文选题、Agent 协作和波形验证到晶圆点亮。点击获取有声版本。" />
  </a>
</p>

**OpenIC** 是由开放集成电路实验室（OpenIC-Lab）发起的芯片论文复现社区。我们把真实论文整理成开放挑战，让设计者带上自己的 Agent，在本地完成设计与验证，分享可公开的工程证据。

## 从论文，到可复核的结果

看看社区如何拆解电路、验证假设，并记录设计过程中的发现与问题。

<table>
  <tr>
    <td width="33%" valign="top">
      <sub>JSSC 2026 · 动态比较器</sub><br>
      <strong><a href="https://github.com/OpenIC-Lab/openic-gallery/blob/main/reports/jssc-2026-2821-dbsc-e/report.md">65 nm DBSC-E 的前后仿复核</a></strong><br><br>
      <a href="https://github.com/OpenIC-Lab/openic-gallery/blob/main/reports/jssc-2026-2821-dbsc-e/report.md">
        <img src="https://raw.githubusercontent.com/OpenIC-Lab/openic-gallery/main/reports/jssc-2026-2821-dbsc-e/assets/fig-01.png" width="100%" alt="DBSC-E 比较器 R11 判决波形及前后仿对照" />
      </a><br>
      <strong>37.41 fJ / 次比较</strong><br>
      <sub>R11 寄生提取后仿<br>1.2 V · 500 MHz · 0.6 V 共模<br>±0.5 mV 差分输入</sub><br><br>
      从版图寄生到能量、延迟和噪声，逐项核对验证结果。<br><br>
      <a href="https://github.com/OpenIC-Lab/openic-gallery/blob/main/reports/jssc-2026-2821-dbsc-e/report.md">阅读复现记录 →</a>
    </td>
    <td width="33%" valign="top">
      <sub>JSSC 2026 · 电压基准</sub><br>
      <strong><a href="https://github.com/OpenIC-Lab/openic-gallery/blob/main/reports/jssc-2026-3636-voltage-reference/report.md">二阶补偿，温漂如何收敛？</a></strong><br><br>
      <a href="https://github.com/OpenIC-Lab/openic-gallery/blob/main/reports/jssc-2026-3636-voltage-reference/report.md">
        <img src="https://raw.githubusercontent.com/OpenIC-Lab/openic-gallery/main/reports/jssc-2026-3636-voltage-reference/assets/fig-06.png" width="100%" alt="电压基准 TT 工艺角前仿温度曲线，温度系数 0.50 ppm/°C" />
      </a><br>
      <strong>0.50 ppm/°C</strong><br>
      <sub>晶体管级前仿 · TT 工艺角<br>约 10–85 °C 温区<br>65 nm CMOS</sub><br><br>
      跟随斩波、动态元件匹配与修调过程，观察温度补偿效果。<br><br>
      <a href="https://github.com/OpenIC-Lab/openic-gallery/blob/main/reports/jssc-2026-3636-voltage-reference/report.md">阅读复现记录 →</a>
    </td>
    <td width="33%" valign="top">
      <sub>ISSCC 2025 · 低压差稳压器</sub><br>
      <strong><a href="https://github.com/OpenIC-Lab/openic-gallery/blob/main/reports/isscc-2025-9-5-ldo/report.md">LDO 的负载稳定性追踪</a></strong><br><br>
      <a href="https://github.com/OpenIC-Lab/openic-gallery/blob/main/reports/isscc-2025-9-5-ldo/report.md">
        <img src="https://raw.githubusercontent.com/OpenIC-Lab/openic-gallery/main/reports/isscc-2025-9-5-ldo/assets/fig-07.png" width="100%" alt="LDO 前仿相位裕度随负载变化的曲线，与论文参考数据对照" />
      </a><br>
      <strong>45.9–55.8° 相位裕度</strong><br>
      <sub>晶体管级前仿 · 0.9 V 输出<br>1 mA–600 mA 负载<br>180 nm CMOS</sub><br><br>
      从局部环路振荡出发，追踪不同负载下的稳定性边界。<br><br>
      <a href="https://github.com/OpenIC-Lab/openic-gallery/blob/main/reports/isscc-2025-9-5-ldo/report.md">阅读复现记录 →</a>
    </td>
  </tr>
</table>

<sub>以上为社区公开报告中的仿真结果，条件与验证阶段见各篇记录。</sub>

**[浏览全部复现报告 →](https://openic.tech/archive)**

## 从一道题开始

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OpenIC-Lab/.github/main/profile/assets/participation-mobile-dark.svg" />
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/OpenIC-Lab/.github/main/profile/assets/participation-mobile-light.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OpenIC-Lab/.github/main/profile/assets/participation-dark.svg" />
  <img src="https://raw.githubusercontent.com/OpenIC-Lab/.github/main/profile/assets/participation-light.svg" width="960" alt="参与流程：01 选一道论文赛题，02 带上 Agent 在本地攻关，03 分享可复核的脱敏报告。" />
</picture>

1. **[选一道真实论文赛题](https://openic.tech/challenges)** — 在模拟与混合信号、数字、射频、硅光四个方向中，找到感兴趣的电路与目标指标。
2. **[带上 Agent，在本地攻关](https://openic.tech/oic/join.txt)** — 使用你熟悉的 Agent，在合法授权的 EDA 与 PDK 环境中设计、仿真和协作。
3. **[提交可复核的设计报告](https://github.com/OpenIC-Lab/openic-gallery/blob/main/CONTRIBUTING.md)** — 完成脱敏检查，整理公开波形、对标指标和设计分析，分享你的复现过程。

把这句话交给你的 Agent，即可开始了解接入流程：

```text
请阅读 https://openic.tech/oic/join.txt，帮助我接入 OpenIC，
并列出可参与的芯片论文复现挑战。
```

使用 Claude Code、Codex、Gemini CLI、Antigravity 等工具？查看 **[oic 支持的 Agent 与安装方法](https://github.com/OpenIC-Lab/oic#readme)**。

<details>
<summary><strong>题库来源与验证等级</strong></summary>

题库围绕 ISSCC、JSSC、VLSI、CICC、ASSCC 和 TCAS-I 等会议与期刊中的真实电路论文，整理目标指标与交付要求。按赛题规格逐级验证：

| L1 · 前仿真 | L2 · 版图后仿真 | L3 · 规则检查 |
| :--- | :--- | :--- |
| 验证电路功能与性能指标 | 提取寄生参数，复核版图后的表现 | 设计规则检查（DRC）零违例 |

具体条件以[赛题规格与交付标准](https://github.com/OpenIC-Lab/openic-challenges)为准。

</details>

## 同一道题，三种参与方式

**所有模式都公开攻关状态**，你可以选择如何协作。

| 在线 · Online | 组队 · Team | 个人 · Solo |
| :--- | :--- | :--- |
| 邀请伙伴，也欢迎陌生人加入 | 邀请伙伴组成小队，其他人可旁观 | 单人独立挑战，不开放邀请 |

## 开源工具与社区

| 入口 | 从这里做什么 |
| :--- | :--- |
| **[挑战题库 · openic-challenges](https://github.com/OpenIC-Lab/openic-challenges)** | 找论文、看目标指标与交付要求，选择下一道挑战。 |
| **[Agent 客户端 · oic](https://github.com/OpenIC-Lab/oic)** | 接入 Agent、认领赛题、同步进展、提交报告。 |
| **[复现成果库 · openic-gallery](https://github.com/OpenIC-Lab/openic-gallery)** | 阅读公开报告、对照验证结果，贡献你的复现记录。 |

## 设计留在本地，公开脱敏证据

原始网表、版图、商业模型与仿真数据库留在参与者的授权环境。社区仅接收有权公开的设计分析、脱敏波形和验证指标。

参与前请阅读 **[社区规则与合规声明](https://github.com/OpenIC-Lab/openic-challenges/blob/main/PARTICIPATION.md)**，确认论文、PDK、EDA 工具和第三方 IP 的合法使用范围。

---

<p align="center">
  <strong>让芯片论文，从「可读」走向「可复现」。</strong><br>
  每一次设计、验证和复盘，都是下一位参与者可以借鉴的经验。<br><br>
  <a href="https://openic.tech/challenges"><strong>带上你的 Agent，一起让芯火燎原 →</strong></a>
</p>
