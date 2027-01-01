# sheng NativeMetal/2077 本地集成

> **Language**: 简体中文 | [English](../en/native-metal/SHENG_2077_BUILD.md)

本轮为上游合并、原生 GPU 构建及 boot_b 部署，不是性能基准。代码与文档未推送，未创建 PR。当前：正式镜像构建与boot_b部署通过，已进入桌面会话；观察到渲染报错。

| 输入 | 选择 |
| --- | --- |
| 设备 / 系统 | sheng、SM8550、Adreno 740；macOS 27.3 26C5035r |
| Core | main 1377404，保留本地修改，新增显式 native-metal-source 接入 |
| Device / UEFI / SoC | 9a69dc2 / 工作流锁定4e782bdc / 2dc650c |
| NativeMetal | 官方2077，d3395957b11dab8548d8068484736cc2d59748e2，源码无本地修改 |
| Mesa | 85fda3b36405bcaea8bffc64aa4f2651dc90770d，加Core锁定补丁清单 |
| 工具 | Xcode27.2 SDK、Rust1.98.0、arm64e macOS27 target |

本地 native_metal_source 输入选择原生 producer，保留官方 release、addon 和 owner Trust Cache 收集。三个 local-module、DDR12、原厂音频、笔、指纹原生规则迁移、Data seed/UUID 与 Android A 均保留。

组件已真实编译链接。PAC 重写覆盖74个对象的584个 blr 和93个 br，4KiB签名通过。输出为 arm64e MH_BUNDLE，otool依赖不含 Vulkan、m2v 或 libLLVM。未启用 host-mock 或无AIR编译器模式。

2077前端有五处未使用局部变量及一处未使用函数，保留为可见警告；其他错误、ABI、PAC和签名门禁保持失败即停止。PM4聚合初始化选项对齐上游macOS检查。最初wrapper遗漏Mesa venv PATH，生成工具找不到已安装mako，现已修正。旧Mesa缓存先按旧官方补丁清单重构校验并保全，再由正式prepare创建新锁定源码；没有直接手改resolved source。

性能、120Hz帧率、应用兼容性和长期稳定性未验证，不能沿用早期nm01–nm04a的验收结论。最终构建和部署结果在本页更新。

## 最终构建与设备结果

最终正式入口四阶段全0，boot镜像73,355,264字节，SHA256为
`0b3bcd34031fdabe90e0cdcf20f5bbb184378d8eee0a8900ab6ba4bb8f2148bd`。
通过SSH请求系统原生重启，核对Fastboot身份/B槽/容量后仅刷boot_b。原Data和Android A
保留。设备实际原生GPU二进制SHA256为
`4b7c690c3bdf2af50b0e354d31f6864c897e8f808f1e46983cb1a4bb103cc00c`，
与包中二进制及owner trust对应CDHash一致。

Boot `4975E03E-821E-46C6-82DE-23ED97246749` 的tag为nm2077，console UID501。
WindowServer实际执行原生驱动。统一日志同时出现计算提交
`prepare_inprocess failed: Emit(BoundsOverflow)`，iconservicesagent出现
`tag=cmd no_rp`和命令缓冲失败。这是实测报错，根因尚未诊断；2077源码保持不变。
不能将本轮部署当作渲染正确性、性能或稳定性验收通过；未额外展开GPU开发或跑分循环。
