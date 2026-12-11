# COROOM · AI 协作全屋机械臂

> 腾不出手时端着 Pad 跟着你，人走后替你收拾全屋。

![COROOM Hero Poster](media/COROOM_Hero_Poster.jpg)

---

## 核心思路（H2 LAB · CODESK 同系列）

**COROOM** 将 **CODESK** 的“桌面即机器人”扩展到整个房间：

- **CoGiRo 全天花板八绳水平交叉构型**：8 套伺服绞盘全藏在天花板四角（每角 2 套），墙壁零占用、地面零轨道；8 根高强迪尼玛/伞绳在水平面上交叉拉住一个轻量扁平碳纤维动平台，实现全屋 6 自由度抗晃定位与 2m+ 超大垂直行程。
- **倒置轻型 6 轴协作臂**：悬挂在扁平动平台下方；人手上拿着零件腾不出手时，让它端着 Pad / 笔记本 / 照明灯悬浮在身旁跟随；人离开后，自动整理全屋物品。
- **四角视觉闭环 + 在线多模态大模型**：天花板四角 4 台广角相机既实时追踪平台顶部视觉 Tracker 做闭环校正，也为在线多模态大模型提供全屋视角，纯 Agent 自然语言交互。

---

## 仓库文件说明

- **`media/COROOM_Hero_Poster.jpg`**：项目宣传主图（CoGiRo 全天花板八绳构型 + 纯 Agent 交互界面）
- **`media/coroom_cogiro_cad_ref.png`**：CoGiRo 8 绳水平交叉 3D 几何参考图
- **`docs/idea_paper_a4.html`**：H2 LAB 官方 VI 标准 A4 上墙 Idea Paper（含目标会议信息与学术 References，浏览器打开即可一键打印 / 导出 A4 PDF）

---

## References

1. Gouttefarde et al., *Geometry Selection of a Redundantly Actuated Cable-Suspended Parallel Robot (CoGiRo)*, **IEEE T-RO**, 2015.
2. Bury, Izard, Gouttefarde & Lamiraux, *Continuous Collision Detection for a Robotic Arm Mounted on a CDPR*, **IROS**, 2019.
3. Dallej, Gouttefarde, Andreff et al., *Vision-Based Modeling and Control of Large-Dimension CDPRs*, **IROS**, 2012.
4. Pott, *Cable-Driven Parallel Robots: Theory and Application*, **Springer STAR Vol. 120**, 2018.

---

*H2 LAB (ShanghaiTech) · Open Idea · 2026.12.12 ·  companion project to [CODESK](https://github.com/NextBG/CODESK).*
