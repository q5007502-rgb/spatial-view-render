# 空间出图 Skill

`spatial-view-render` 面向景观或室内方案的固定视图表达。设计者提供底图、目标图种、活动区域、人物要求及必须保留的空间锚点。Skill 按图种处理人物表达，并交付实际图像与检查记录。

## 查看 run01

| 图种 | Rhino 导出底图 | 归档成图 | 图像尺寸 |
| --- | --- | --- | --- |
| 平面 | [底图](examples/input/urban_plan_input.png) | [成图](examples/output/run01/urban_plan_people.png) | 3833 × 3667 |
| 立面 | [底图](examples/input/urban_elevation_input.png) | [成图](examples/output/run01/urban_elevation_people.png) | 6770 × 2738 |
| 轴测 | [底图](examples/input/urban_axonometric_input.png) | [成图](examples/output/run01/urban_axonometric_people.png) | 7000 × 4500 |

三张成图来自同一轮城市白模人物表达。先做立面试图并检查脚点，再完成平面和轴测。本轮允许添加人物及接地阴影，保留原画幅、固定视图、白模材质、体块轮廓和通道。输入 Git 基线为 `8ad085cf7f5b51361a37ec57d5cb4ae50ed122a0`，初次归档的 Skill 正文取自源项目工作区。

## 开始使用

1. 在 Codex 中打开本仓库，检查 [Skill](.agents/skills/spatial-view-render/SKILL.md) 与对应视图。具备可用工具的环境可按 Skill 处理新请求。
2. 提供每张图的底图、图种、要表达的活动、尺度依据和保护对象。可使用下方示例作为将来测试的口令。
3. 先开试图检查，再补齐其余图种。将输出另存到新的运行目录，打开 PNG 逐张核对投影、落点、相对尺度、遮挡与跨图锚点。

> 使用 $spatial-view-render。以 examples/input 中的城市白模平面、立面和轴测底图制作三张含人物的图。平面和轴测在低体块旁的开敞地面安排三名行人，立面在人行前景安排三人。保留画幅、白模材质、体块轮廓和通道。PNG 另存到新的运行目录，逐张核对人物表达与合成范围外的像素。

本仓库为自然语言 Skill。run01 使用 Codex 读取规则、用 Python 和 Pillow 局部合成，并以 NumPy 逐像素核验。查看档案只需 PNG 查看器。按原方法复测需本地文件读写、Python、Pillow 和 NumPy。固定视图已随仓库提供。

## 证据与适用范围

- [测试总表](tests/test-log.md)记录任务书 T1–T3 的证据状态。[run01 原始记录](examples/output/run01/测试记录.md)保留原文及成图链接。
- [run01 立面验证摘录](tests/evidence/run01-立面验证摘录.md)保留已执行工具的返回结果。
- [交付复核](tests/evidence/归档核对.md)记录文件哈希和解码后的像素差异，便于对照原样归档的底图和成图。
- 本轮覆盖三类固定视图上的局部人物表达。材料变化、生成式图像工具及新输入的执行仍待验证。实际身高、人物坐标、轴测人物精确投影及三视图逐人对应需结合 Rhino 模型核验。
- 格式和课堂要求分别参照 [Agent Skills 规范](https://agentskills.io/specification)、《Final Presentation & Submission》任务书和《AIHero-空间出图Skill自然语言撰写指南》。Rhino 导出图与成图均取自原项目的对应存档。
