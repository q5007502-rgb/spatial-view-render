# spatial-view-render 测试记录

## run01 归档

| 项目 | 已有记录 |
| --- | --- |
| 时间 | 2026-12-10，按已有运行会话的北京时间 |
| 版本 | 输入基线 `8ad085c`。执行时从项目工作区读取中文 Skill，运行时 Skill 的独立提交号待补 |
| 输入 | [平面](../examples/input/urban_plan_input.png)、[立面](../examples/input/urban_elevation_input.png)、[轴测](../examples/input/urban_axonometric_input.png)三张 Rhino 白模视图 |
| 预期 | 每张放置三名行人。按图种表达人物投影与落点，保留原尺寸、白模、轮廓和通道 |
| 实际 | 用 Python 和 Pillow 先合成立面，放大检查后完成平面及轴测。原记录显示 NumPy 比较解码底图与成图，三个合成范围外的变化像素均为 0 |
| 文件 | [平面 PNG](../examples/output/run01/urban_plan_people.png)、[立面 PNG](../examples/output/run01/urban_elevation_people.png)、[轴测 PNG](../examples/output/run01/urban_axonometric_people.png) |
| 观察与修订 | 整图缩小时难辨人物姿态。原记录记载已在 Skill 补上实际展示尺寸检查及必要时用同一位置放大图的规则 |
| 待核验 | 模型身高与坐标、轴测人物精确投影、立面人物在其他视图中的逐人对应 |

## 任务书测试项

| 测试 | 状态 | 可查证据 |
| --- | --- | --- |
| T1 正常输入 | 图像产出与底图保护有记录，显式 Skill 调用与完整执行链待补 | [run01 原始记录](../examples/output/run01/测试记录.md)说明会话直接读取 Skill 文件并执行。[立面工具返回摘录](evidence/run01-立面验证摘录.md)记录实际验证结果 |
| T2 合理变化 | 待补 | 三张成图属于 run01。第二次独立成功执行及其输入、输出与检查记录待补 |
| T3 缺项或边界 | 待补 | 缺关键输入或超出适用范围的实测记录待补 |
| 技能发现 | 待补 | Skill 选择器、自动匹配和显式选中本 Skill 的独立记录待补 |

归档文件从已有资料复制。本次交付核对另见[归档核对](evidence/归档核对.md)，测试轮次仍为一次。
