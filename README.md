# Agent Skills

> 两个 Skill 已拆分为独立项目，后续请分别访问 [pcb-design-review](https://github.com/Dcluzi/pcb-design-review) 和 [decompose-problems](https://github.com/Dcluzi/decompose-problems)。本仓库保留拆分前的文件与历史记录。

两套可独立使用的中文技能。先把目标拆成能验收的任务，再针对具体工程执行和复核。

| 技能 | 适用场景 | 入口 |
| --- | --- | --- |
| decompose-problems | 从实际问题提取约束、依赖、任务卡和验收方法 | [拆解流程](decompose-problems/SKILL.md) · [案例](decompose-problems/references/examples.md) |
| pcb-design-review | 设计原理图，审查元件布局、走线与制造文件，对比改版差异 | [工作流程](pcb-design-review/SKILL.md) · [检查规则](pcb-design-review/references/rules.md) · [资料来源](pcb-design-review/references/sources.md) |

## 使用

将所需技能的完整目录复制到支持 SKILL.md 的 Agent 技能目录中，保留脚本、参考资料与示例的相对路径。也可以直接阅读入口文档，按其中的流程操作。

**拆解项目**

> 用 $decompose-problems 把“两轮机器人直线行驶时右偏”拆成可独立核验的小问题。我只有编码器日志。请区分现在能算的指标和需要实车测量的数据，给出第一批任务卡。

**复核 PCB 改版**

> 用 $pcb-design-review 只读对比两版 KiCad 工程。预计只移动了连接器 J1，请检查其他变化，按风险列出证据、受影响的网络和复验步骤。

## 运行 PCB 示例

参见 [KiCad 操作手册](pcb-design-review/references/kicad.md)。生成示例板需要 KiCad CLI、元件库以及能导入匹配版本 pcbnew 的 Python 环境。可先运行以下命令检查环境。

```bash
kicad-cli version
python3 -c "import pcbnew as k; print(k.GetBuildVersion())"
```

若系统有多个 Python，请在后续命令中使用通过检查的解释器。将示例输出放在新目录，保留原工程。ERC 和 DRC 只覆盖已配置的检查项，投板前仍需核实器件、工艺及实物测试要求。

## 许可证

本仓库内容按 GNU 通用公共许可证第三版（GPL-3.0-only）授权，详情见 [LICENSE](LICENSE)。
