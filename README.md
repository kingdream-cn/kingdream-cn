# KingDream

![Aim & Advance — 像素小机器人从仿真网格走到机械臂旁并挥手](assets/aim-and-advance.gif)

**[技术博客](https://kingdream-cn.github.io/)** · **[具身智能周刊](https://kingdream-cn.github.io/embodied-ai-weekly/)** · **[RSS 订阅](https://kingdream-cn.github.io/atom.xml)** · **Email：`2730970347@qq.com`**

## 关于我

<table>
  <tr>
    <td width="52%" valign="top">
      <b>目前在做什么</b><br/>
      聚焦 <b>ROS 2、具身智能与机器人开发</b>，推进真机任务编排、仿真训练与开发平台建设，同时持续维护《具身智能周刊》与自动化编刊工具链。
    </td>
    <td width="48%" valign="top">
      <b>技术关注</b><br/>
      ROS 2 · Gazebo / Isaac Sim · 强化学习与 VLM · 计算机视觉 · AI Agent / MCP
    </td>
  </tr>
</table>

## 技术栈

| 方向 | 常用技术与工具 |
| :--- | :--- |
| **机器人与仿真** | `ROS` `ROS 2` `Gazebo` `Isaac Sim` `RViz` |
| **具身智能与算法** | `强化学习 (RL)` `VLM / OVD` `YOLO` `计算机视觉` `LLM / SLM` |
| **AI Agent 与工具链** | `Agent Skill` `MCP Server` `GitHub Actions` `自动化工作流` |
| **语言与环境** | `Python` `C++` `Linux (Ubuntu)` `Git` `Shell` |

## 代表项目

### ⚙️ weekly-craft · 具身智能周刊自动化编刊工具

用 Python CLI 与 Agent Skill 将「GitHub 投稿 → 校验台账 → 辅助编刊 → 可审核出刊包 → 静态发布」拆成可重复执行的流程，把确定性规则交给脚本、把内容取舍留给人。

| 模块 | 实现 |
| :--- | :--- |
| 投稿与校验 | GitHub Issue Form 统一收稿，自动解析字段、校验周期与跨期 URL 去重 |
| 公开/私有分离 | 公开仓库承载投稿入口与已刊站点，私有台账记录审核过程与运营统计 |
| 编刊与预览 | 本地素材池落盘、格式规则校验、单文件 HTML 预览与两段式安全发布 |
| 交互演示 | 提供浏览器端流程节点与出刊产物交互演示页 |

→ 仓库：[github.com/kingdream-cn/weekly-craft](https://github.com/kingdream-cn/weekly-craft)
→ 设计复盘：[我给具身智能周刊写了个编刊工具](https://kingdream-cn.github.io/2026/11/15/weekly-automation-skill/) · [在线流程演示](https://kingdream-cn.github.io/demos/weekly-craft/)

### 📰 embodied-ai-weekly · 具身智能周刊

每周追踪具身智能领域的论文速递、开源项目与行业进展，配合 `weekly-craft` 形成从投稿、审核到 GitHub Pages 发布的完整编刊闭环。

→ 在线阅读：[kingdream-cn.github.io/embodied-ai-weekly](https://kingdream-cn.github.io/embodied-ai-weekly/)
→ 仓库源码：[github.com/kingdream-cn/embodied-ai-weekly](https://github.com/kingdream-cn/embodied-ai-weekly)

### 🤖 八界杯决赛 · 家庭儿童寻宝机器人（持续优化中）

八界杯创新挑战赛「线下创意场景」决赛真机项目：在一周内教具备移动、抓取与语音能力的八界机器人陪孩子玩寻宝——自主识别抓取香囊、前往藏点放置、返回原点播报互动。

- **主流程与点位标定**：负责房间建图、停车点位/朝向标定与全流程任务串联，跑通「收纳筐」与「沙发后方」两种藏法
- **多模态视觉与选点**：接入千问 VLM 结合多视角实拍画面评估候选藏点，并以头部/手部相机协同确认目标
- **SDK 与 ROS 2 工程权衡**：完成 ROS 2 五个功能包原型验证，结合真机可达性与赛期约束反推底盘停靠策略完成闭环落地

→ 完整复盘（含真机实录）：[八界杯决赛复盘｜我们用一周教机器人陪孩子玩寻宝](https://kingdream-cn.github.io/2026/12/15/bajie-treasure-hunt/)

## 最近在写

<!-- BLOG-POST-LIST:START -->
- [八界杯决赛复盘｜我们用一周教机器人陪孩子玩寻宝](https://kingdream-cn.github.io/2026/12/15/bajie-treasure-hunt/)
- [ROS 中的仿真有哪几种](https://kingdream-cn.github.io/2026/12/09/ros-simulation-types/)
- [二十几行写个 MCP server](https://kingdream-cn.github.io/2026/11/21/mcp-llm-to-agent-skill/)
- [我给具身智能周刊写了个编刊工具](https://kingdream-cn.github.io/2026/11/15/weekly-automation-skill/)
- [从确定性编程到「奖励函数编程」](https://kingdream-cn.github.io/2026/10/31/microduck-reward-function-programming/)
<!-- BLOG-POST-LIST:END -->

## 🚧 正在进行 & 下周计划

- **进行中 · `Robotics_DevKit_Platform`**：持续推进机器人开发平台与工程工具链搭建
- **下周启动 · 亚博小车项目**：新建项目仓库，开展移动机器人小车底盘控制与导航实践
- **下周启动 · `ycx-yolo-obb-speaker`**：推进旋转目标检测（YOLO-OBB）与语音交互联动实验
- **持续打磨**：继续优化八界杯机器人寻宝项目，保持《具身智能周刊》与技术博客稳定更新
