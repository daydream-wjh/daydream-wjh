<div align="center">

# 王嘉豪 · daydream-wjh

**把「只能这么用」的东西，改成能用的工具**

电气工程本科 → 计算机技术硕士 · 配网继电保护工程师 · 业余折腾麻将 AI 与系统工具

<img src="https://komarev.com/ghpvc/?username=daydream-wjh&label=VISITORS&color=2459d3&style=flat-square" alt="visitors">

</div>

---

## 现在

| | |
| --- | --- |
| **本职** | 电力行业，配电网继电保护：定值整定、备自投校验、停电转负荷 |
| **正在做** | [`edp-swap-macos-client`](https://github.com/daydream-wjh/edp-swap-macos-client) —— 一块只有 Windows 驱动的硬件加密 U 盘，让它在 macOS 上能正常读写 |
| **长期在啃** | 非完全信息博弈的工程化：[`mahjong-rl-trainer`](https://github.com/daydream-wjh/mahjong-rl-trainer) 从规则引擎做到 PPO 自我对弈，已经四代 |
| **技术栈** | Python / PyTorch / Java / Spring Cloud / Swift / 逆向与二进制分析 / 单文件前端 |

---

## 🔧 三个代表作

### 1. [edp-swap-macos-client](https://github.com/daydream-wjh/edp-swap-macos-client) · 在 macOS 上驱动一块加密 U 盘

单位配发的 EAGET EDP 加密 U 盘出厂只支持 Windows：靠厂商的内核过滤驱动把加密块设备翻译成盘符，插到 Mac 上只剩一个 10.5 MB 的只读启动区，**56.6 GB 的交换区完全看不见**。

macOS 开了 SIP 不让加载第三方 kext，也没有 Apple 签名的 DriverKit entitlement —— 这条内核路走不通，只能在用户态做等价模拟。

```
Windows：密文扇区 → EdpEDisk.sys（内核过滤驱动）→ 明文块设备 → 盘符
macOS  ：密文扇区 → 用户态 SM4-ECB 解密 → 本机稀疏镜像 → /Volumes/交换区
                                          ↑ 保存时加密写回 + 逐扇区回读校验
```

- 定位到交换区起始 LBA 与 56,598,069,248 字节的长度，摸清 exFAT 元数据版本 `0x206`
- 三种交付形态：Swift 通用二进制挂载器（双击即用）、Python 只读浏览器（零写风险）、读写工作区（带回滚记录）
- 写回前把受影响扇区的原始密文存成本机回滚副本，写完逐扇区回读比对，短读或校验不一致立即失败，**不弹盘、不把坏数据当成功**
- 免密靠一条只允许执行单个二进制的 `sudoers` 规则，不是给整个程序提权；口令只进内存和钥匙串，不写明文、不进日志

> 适合：想看「内核态能力在用户态怎么等价重建」、或者手上有一块厂商只给 Windows 驱动的设备的人。

---

### 2. [mahjong-rl-trainer](https://github.com/daydream-wjh/mahjong-rl-trainer) · 上饶麻将强化学习

Suphx 式牌面特征 + stable-baselines PPO2 + 自定义 ResNet 策略，用专家模型做对手与示范。

- 四层继承的对局内核：`Game2` → `Mcts_game` → `Game_RL` → `MahjongEnv`，实现发牌、定精、吃碰杠胡判定、番型计分
- `gym.Env` 接口：动作空间 `Discrete(34)`（万/条/筒各 9 + 7 张字牌），观测是 `1330 × 34 × 1` 的 one-hot 平面堆叠，额外返回 34 维合法动作掩码
- 四川麻将分支 [`sichuan-mahjong-rl`](https://github.com/daydream-wjh/sichuan-mahjong-rl) 只改动规则层与特征编码，框架完全复用

> 适合：对棋牌 AI、Suphx 特征编码、PPO 在非完全信息博弈上的落地感兴趣的人。

---

### 3. [distribution-alarm-query](https://github.com/daydream-wjh/distribution-alarm-query) · 配电网告警快速查询

<img src="https://raw.githubusercontent.com/daydream-wjh/distribution-alarm-query/main/docs/preview.png" width="720" alt="配电网告警快速查询界面">
<sub>界面中的告警全部来自仓库内的模拟数据，不含任何真实站点信息。</sub>

调度员查一条线路的接地告警，原本要在主站里依次选数据库、设时间、配条件。这个工具把它压成 **选时间 → 选表 → 点查询** 三步。

- **一个 `index.html` 就是全部**：约 2300 行，无构建、无 npm、无后端，拷过去双击就能用
- 覆盖 5 张告警表，支持按字段叠加筛选条件、条件组合保存复用、Excel/CSV 导出与分批全量导出
- 接口返回形态在不同版本主站上不统一，做了 `XML → JSON → 分隔符文本` 多层解析兜底；还能粘贴已有响应文本离线解析，不用反复打接口

> 适合：做电力/工控内部工具，或者想看看「单文件交付」能做成什么样的人。

---

## 🀄 深度项目：麻将 AI 的四代演进

同一套规则内核演进了四代，是写得最久、也最硬的一块。

| 阶段 | 做法 | 仓库 |
| --- | --- | --- |
| ① 规则引擎 | 向听数 + 组合搜索树 + 宝牌番型计算，纯搜索不用模型 | 已并入后续版本 |
| ② 全信息引擎 | 加对手剩余牌概率表（按座位 RT1/RT2/RT3）与牌墙自摸概率，从「只看自己的牌」变成「能算别人手里还有什么」 | [shangrao-mahjong-v6](https://github.com/daydream-wjh/shangrao-mahjong-v6) |
| ③ 深度模型 | 用生产对局切高手动作做样本，90 通道 Suphx 特征 + `ResNet50NoPool`，预测该不该弃胡 / 出牌 / 局面分数 | [shangrao-mahjong-v6](https://github.com/daydream-wjh/shangrao-mahjong-v6) |
| ④ 强化学习 | gymnasium 环境 + Suphx 特征 + PPO 自我对弈，策略网络为自定义 ResNet | [mahjong-rl-trainer](https://github.com/daydream-wjh/mahjong-rl-trainer) · [sichuan-mahjong-rl](https://github.com/daydream-wjh/sichuan-mahjong-rl) |

> 第 ② 代的关键是「危险牌」：某张牌对哪个座位有多危险，必须按座位分别建概率表，用一张全局表就废了。

---

## 📦 仓库索引

### 🖥️ 系统与逆向

| 仓库 | 一句话 |
| --- | --- |
| [edp-swap-macos-client](https://github.com/daydream-wjh/edp-swap-macos-client) | 硬件加密 U 盘的 macOS 用户态读写：SM4 解密、稀疏镜像、加密写回、回读校验 |

### 👁️ 计算机视觉 / 深度学习

| 仓库 | 一句话 |
| --- | --- |
| [mnist-realtime-recognition](https://github.com/daydream-wjh/mnist-realtime-recognition) | 浏览器画板写字 → ResNet18 实时返回预测与置信度，Flask 一键跑 |
| [cgan-mnist](https://github.com/daydream-wjh/cgan-mnist) | 条件 GAN 生成指定类别手写数字，含逐轮样例、检查点与 Gradio 采样界面 |
| [dlib-face-expression-v2](https://github.com/daydream-wjh/dlib-face-expression-v2) | 68 关键点几何特征做 xlsx 数据集，四个分类器横向对比 + PSO 搜 SVM 超参 |
| [dlib-face-expression](https://github.com/daydream-wjh/dlib-face-expression) | 不训练网络，几何比例喂 KNN 做实时表情识别（2019 小组项目，已获软著）· *fork* |
| [brain-hemorrhage-edema-competition](https://github.com/daydream-wjh/brain-hemorrhage-edema-competition) | 脑出血/水肿影像竞赛工作区：四张表的逐字段说明与探索性分析（**建模尚未开始**） |

### 🀄 麻将 AI

| 仓库 | 一句话 |
| --- | --- |
| [mahjong-rl-trainer](https://github.com/daydream-wjh/mahjong-rl-trainer) | 上饶麻将 RL：Suphx 特征 + PPO2 + 自定义 ResNet 策略 |
| [sichuan-mahjong-rl](https://github.com/daydream-wjh/sichuan-mahjong-rl) | 四川麻将分支：定缺、换三张、27 张牌无吃 |
| [shangrao-mahjong-v6](https://github.com/daydream-wjh/shangrao-mahjong-v6) | v6 全信息规则引擎（对手剩余牌概率表）+ 弃胡二分类与局面分数预测 |

### ⚡ 电力业务工具

| 仓库 | 一句话 |
| --- | --- |
| [distribution-alarm-query](https://github.com/daydream-wjh/distribution-alarm-query) | 配电网告警快速查询：单文件网页，多表筛选 + Excel 导出 + 响应离线解析 |

### 🧩 DeepSeek Harness 插件

| 仓库 | 一句话 |
| --- | --- |
| [dsh-opencode-go-usage](https://github.com/daydream-wjh/dsh-opencode-go-usage) | 输入框上方常驻套餐限额读数，三窗口用量 + 重置倒计时；带 12 个用例与 CI |
| [dsh-llm-qianfan](https://github.com/daydream-wjh/dsh-llm-qianfan) | 百度千帆 Token Plan 的 provider 路由：流式文本、推理块、工具调用与用量，模型白名单按网关实际支持整理 |
| [dsh-html-annotate](https://github.com/daydream-wjh/dsh-html-annotate) | 右侧栏 HTML 批注：框选可拖动、八向缩放、方向键微调 · *fork* |

### ☕ Java 后端

| 仓库 | 一句话 |
| --- | --- |
| [shortlink](https://github.com/daydream-wjh/shortlink) | Spring Cloud 多模块短链服务：网关/管理/跳转/聚合 + 访问统计 + Vue3 控制台 |
| [xuecheng-plus](https://github.com/daydream-wjh/xuecheng-plus) | 在线教育微服务群：内容、媒资、搜索、认证、网关，配置托管 Nacos |
| [tlias-smart-learning](https://github.com/daydream-wjh/tlias-smart-learning) | Spring Boot 3 + MyBatis 单体 CRUD：分页查询、JWT 登录、OSS 上传、事务与 AOP |

### 📚 算法与练习

| 仓库 | 一句话 |
| --- | --- |
| [leetcode](https://github.com/daydream-wjh/leetcode) | 202 道力扣 + 18 道卡码网 ACM，按 13 个主题索引，含多解法对照 |
| [puzzle-game](https://github.com/daydream-wjh/puzzle-game) | Java Swing 滑块拼图：3/4/5 三档、可解性校验、计时与纪录、撤销、全自绘界面 |
| [java](https://github.com/daydream-wjh/java) | Java 基础练习：集合、IO、多线程、Socket 聊天室、动态代理 |
| [jedis](https://github.com/daydream-wjh/jedis) | 7 个文件的最小 Maven 工程，演示 Jedis 连 Redis |
| [mmdetection](https://github.com/daydream-wjh/mmdetection) | MMDetection v3.1.0 的个人 fork，仅用于读码学习 · *fork* |

---

## 📖 参考与延伸阅读

我 Star 过的仓库不多，但都是真的会翻回去看的。按主题列一部分：

**麻将 AI 与博弈**

- [windshadow233/Mahjong-AI](https://github.com/windshadow233/Mahjong-AI) —— 基于 Suphx 的立直麻将 AI，特征编码部分最值得对照
- [gulang2019/mahjong](https://github.com/gulang2019/mahjong) —— 北大 RL 课程的麻将工程，框架干净
- [NirvanaKaruma/2024Intro2AI-MahjongAI](https://github.com/NirvanaKaruma/2024Intro2AI-MahjongAI) —— 国标麻将大作业，规则实现参考
- [EdwardPooh/douzero-resnet-2.0](https://github.com/EdwardPooh/douzero-resnet-2.0) —— DouZero 的 ResNet 改造
- [zhuozhiyongde/Fundamentals-of-Artificial-Intelligence-2024Spring-PKU](https://github.com/zhuozhiyongde/Fundamentals-of-Artificial-Intelligence-2024Spring-PKU) · [ailab-pku/SampleCode](https://github.com/ailab-pku/SampleCode) —— 北大 AI 基础课程笔记与样例

**强化学习**

- [thu-ml/tianshou](https://github.com/thu-ml/tianshou) —— 干净的 PyTorch RL 库，读实现比读论文快
- [DLR-RM/stable-baselines3](https://github.com/DLR-RM/stable-baselines3) —— PPO2 的直接来源
- [MorvanZhou/Reinforcement-learning-with-tensorflow](https://github.com/MorvanZhou/Reinforcement-learning-with-tensorflow) —— 中文入门，概念对齐用

**LLM 工具链**

- [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) —— DSH 本体，插件机制的规格来源
- [chatanywhere/GPT_API_free](https://github.com/chatanywhere/GPT_API_free) —— 免费的 OpenAI 兼容转发，调 demo 时省事

**网络与客户端**

- [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) · [concord-net/FlClash](https://github.com/concord-net/FlClash) —— Tauri / Flutter 两套跨端客户端，Tauri 那套的进程模型可以参考
- [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) —— 规则集维护方式

---

## 🤝 支持

如果这里的某个仓库帮你省了点时间、或者给过你思路，**点个 ⭐ Star** 是最直接的支持 —— 也让我知道接下来该把精力放在哪个项目上。

有问题、建议，或者发现某份文档跟代码对不上，开个 issue 就行，我都会看。

<sub>所有仓库的 README 都是照着代码实际内容写的，包括已知问题、未完成的部分和踩过的坑，不会只写漂亮话。</sub>