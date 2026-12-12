# 腹部肿瘤诊断 Agent · 项目展示页

　　这是腹部肿瘤诊断 Agent 的展示页面，重点介绍 **Harness 守卫 + 证据冲突处理** 方案。页面是纯静态的 `index.html` 加 `assets/` 图像目录，只从 Google Fonts 加载字体（加载失败时自动回退到系统字体），可以直接部署到 GitHub Pages。

> ⚠️ 交互演示为剧本式模拟：病例、证据 ID 与模型输出均为示意，不构成医疗建议。

## 页面结构

　　页面的版式与交互方式参考 [MediPrism](https://baitian1234.github.io/MediPrism/) 项目页，配色改为临床蓝（`#2452c8`）+ 珊瑚橙（`#d1502b`），字体为 Inter / Plus Jakarta Sans / JetBrains Mono，内容全部为本方案。

<div align="center">

| 板块 | 内容 |
|---|---|
| 首屏与概述 | 项目名、一句话定位、四组计数动画数字 |
| 痛点 | 线稿放射图：中心为腹部肿瘤诊疗，四个痛点卫星，悬停高亮断点 |
| 方法 | 双泳道线稿架构图（病例诊断 / 证据冲突处理，经证据账本相连），箭头依次画出、光点沿主流程移动；下方三项核心技术 |
| 演示 | 下划线标签页切换三个病例，阶段进度条 + 执行过程 + 证据账本 + 结构化报告 |
| 评测 | 549 人配对队列的器官分布条形图（可悬停、可看数据表）、四项数据指标、两层指标与三组对照 |

</div>

## 三个演示病例

<div align="center">

| 病例 | 覆盖的路径 |
|---|---|
| A 结肠癌 | PostToolUse 拦截补证、OOD 标注、假冲突对齐、真冲突裁决（IHC 优先于越界 AI）、证据缺口转检查推荐、Stop 终检退回 |
| B 肝占位 | CT 典型后只补一项 AFP 抽血、知识库层级校验（父子疾病不算冲突）、阶段门控早停控费 |
| C 胰腺占位 | 真冲突无法裁决，上报医生，医生选择破局检查或提交 MDT |

</div>

## 需要你补充的内容

- **团队信息**：编辑 `index.html` 中 `<script>` 开头的 `TEAM` 对象，填写成员、指导老师和学校。留空时首屏不显示这一行
- **项目名称**：目前用的是描述性标题「腹部肿瘤诊断 Agent」
- **评测结果**：实测完成后，替换「评测」板块中的「结果待实测」

## 修改演示剧本

　　剧本都集中在 `index.html` 里的 `CASES` 对象中。每个病例由一串步骤组成：

- `S(阶段)`：高亮流程阶段
- `L(角色, 标题, 正文, {tone, tool})`：添加一条执行事件
- `E(...)`：新证据入账
- `U(id, {st})`：更新证据状态
- `ASK(问题, 说明, [选项])`：暂停并等待医生选择
- `V(图像键, {tool, scan, marks, tags, heat, block})`：在阅片区显示一张影像或切片，可带扫描动画、病灶框（`marks` 坐标为图像宽高的百分比）、底部标签和拦截提示

　　每个病例的 `imgs` 定义可用图像，`init` 是开始时就上传的资料；`report` 中的 `figs` 指定报告插图，报告末尾的「证据追溯」根据证据账本自动统计。

## 发布到 GitHub Pages

1. 新建一个 Public 仓库，上传 `index.html`、`README.md` 和 `assets/` 目录
2. 进入 `Settings` → `Pages` → Source 选 `Deploy from a branch`，Branch 选 `main` 和 `/ (root)`
3. 等 1～2 分钟后访问 `https://<用户名>.github.io/<仓库名>/`

## 图像来源与授权

　　演示中的影像与切片来自 Wikimedia Commons 上的真实开放授权图像。`assets/` 中的文件经过裁剪和压缩，页面上的病灶框、概率和标签都是演示用的叠加标注，不代表原图作者的诊断。CC BY-SA 图像的裁剪版本沿用原许可。

<div align="center">

| 文件 | 用途 | 原图 | 作者 | 许可 |
|---|---|---|---|---|
| `a-ct.jpg` | 病例 A 增强 CT | [Kolokolische Invagination des Colon ascendens bei Karzinom 65M - CT - 001](https://commons.wikimedia.org/wiki/File:Kolokolische_Invagination_des_Colon_ascendens_bei_Karzinom_65M_-_CT_-_001.jpg) | Hellerhoff | CC BY-SA 4.0 |
| `a-he.jpg` | 病例 A 活检 H&E | [Colon adenocarcinoma - biopsy, intermed. mag.1](https://commons.wikimedia.org/wiki/File:Colon_adenocarcinoma_-_biopsy,_intermed._mag.1.jpg) | CoRus13 | CC BY-SA 4.0 |
| `a-mlh1.jpg` | 病例 A 免疫组化 MLH1 | [MSI-H colorectal adenocarcinoma - MLH1](https://commons.wikimedia.org/wiki/File:MSI-H_colorectal_adenocarcinoma_-_MLH1.jpg) | CoRus13 | CC BY-SA 4.0 |
| `b-art.jpg` / `b-pv.jpg` | 病例 B 动脉期 / 门脉期 CT | [Arterial and portal venous phase CT of cirrhosis and hepatocellular carcinoma](https://commons.wikimedia.org/wiki/File:Arterial_and_portal_venous_phase_CT_of_cirrhosis_and_hepatocellular_carcinoma.jpg) | Kristie Guite, Louis Hinshaw, Fred Lee | CC BY 3.0 |
| `c-ct.jpg` | 病例 C 增强 CT | [Pankreas-Ca im CT - Coeliacusblockade](https://commons.wikimedia.org/wiki/File:Pankreas-Ca_im_CT_-_Coeliacusblockade.png) | Hellerhoff | CC BY-SA 3.0 |
| `c-fnb.jpg` | 病例 C 重复穿刺细胞学 | [Adenocarcinoma of Pancreas, FNA (5558642298)](https://commons.wikimedia.org/wiki/File:Adenocarcinoma_of_Pancreas,_FNA_(5558642298).jpg) | Ed Uthman | CC BY 2.0 |

</div>
