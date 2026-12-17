# FPGA SynthFlow

面向 Xilinx 7 系列的 VS Code FPGA 开发扩展，目前处于内部测试阶段。此仓库用于产品文档、工具资源和反馈。插件源码单独维护。

## 环境配置

1. 在 FPGA SynthFlow 侧栏选择安装基础工具链。选择与 Windows x64 或 Linux x64 匹配的资源。
2. 单独安装目标器件。课程推荐 XC7A200T，首次安装还需 Artix-7 系列库。
3. 使用课程 create_project.tcl 导入设计，检查缺失的学生代码、IP 与顶层。
4. 行为仿真需配置 Icarus Verilog，查看波形请安装 [Surfer](https://marketplace.visualstudio.com/items?itemName=surfer-project.surfer)。

当前实现仅处理部分 XDC 语法，请核对时序报告中被忽略的约束。Xilinx IP 需要课程提供兼容实现。LoongArch64 工具链尚未发布。

[GitHub 资源](https://github.com/1of3ibuprofen/fpga-synthflow/releases) · [Gitee 镜像](https://gitee.com/zhuxujie1/fpga-synthflow/releases)

## 资源来源

资源包从原有 assets-v0.1.4 拆分，基础工具链和器件数据库独立。第三方组件适用各自上游许可。使用前请核对清单中对应的 SHA-256。

- [synthgui](https://github.com/jrrk2/synthgui) 与 [Verilator 综合分支](https://github.com/jrrk2/verilator/tree/synthesis)
- [openXC7 nextpnr](https://github.com/openXC7/nextpnr)
- [Project X-Ray](https://github.com/f4pga/prjxray) 与 [器件数据库](https://github.com/f4pga/prjxray-db)
- [OpenSTA](https://github.com/The-OpenROAD-Project/OpenSTA) 与 [openFPGALoader](https://github.com/trabucayre/openFPGALoader)
