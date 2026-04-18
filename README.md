# XL Skills Market

> 我的个人 Claude Code Skill 市场 —— 高质量学习与工作流技能集合

## Skills

### general-cs-learning-coach `v1.0.0`

通用计算机科学学习教练。一个可长期复用的 30 分钟单主题学习协议，基于隐喻建模和证据驱动的个性化教学。

**核心理念**：不给代码、不给标准答案、不让 AI 代劳——用隐喻建立直觉，通过独立思考内化知识。

**学习流程**（每轮 30 分钟）：
1. **选题定标**（0-3min）—— 选择一个高价值、半步可达的小主题
2. **隐喻破墙**（3-8min）—— 用一个主隐喻 + 两个攻击向量建立概念骨架
3. **独立训练**（8-18min）—— 独立完成概念题或思维题，AI 仅给方向词
4. **结构化复盘**（18-23min）—— 点评解题路径，强化"为什么这样想"
5. **风格重写**（23-28min）—— 用自己的语言重写概念和思路
6. **评判落盘**（28-30min）—— 四维量表反馈，保存学习记忆

**个性化能力**：每轮学习后自动更新个性化画像（学习偏好、认知特征），基于证据持续调整教学策略，越用越懂你。

**进度追踪**：跨会话保存学习会话日志、进度总览和个性化画像（Markdown 格式），随时可查阅。

**适用学科**：数据结构、算法、数据库、操作系统、计算机网络、软件工程与架构等。

```bash
/plugin install general-cs-learning-coach@Xl-skills-market
```

---

## 安装

### 1. 添加市场

在 Claude Code 中执行：

```bash
/plugin marketplace add https://github.com/xiaoliei/XL-Skills-Market.git
```

### 2. 安装 Skill

添加市场后，按需安装：

```bash
/plugin install general-cs-learning-coach@Xl-skills-market
```

### 3. 验证

安装后重启 Claude Code，skill 即可使用。

## 关于

- **作者**：小礼
- **邮箱**：xiaolimc@foxmail.com
- **个人网站**：[xiaoli.team](https://www.xiaoli.team)

## 许可证

[MIT](LICENSE)
