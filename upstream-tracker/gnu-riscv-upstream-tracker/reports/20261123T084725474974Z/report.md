# GNU RISC-V 上游更新报告

统计窗口（UTC）：2026-11-15T07:47:38Z 至 2026-11-23T08:47:25Z
生成时间（UTC）：2026-11-23T08:47:25Z

共 65 条相关更新：高 29、中 31、低 5。

优先级和打包候选由规则决定；LLM 辅助分析仅供参考，最终打包需人工评估和构建测试。
提交已合入不代表已经发布；关联 PR 的状态单独列出。

## 仓库采集状态

- RTEMS/sourceware-mirror-binutils-gdb：ok；分支 master
  采集窗口（UTC）：2026-11-15T07:47:38Z 至 2026-11-23T08:47:25Z
- gcc-mirror/gcc：ok；分支 master
  采集窗口（UTC）：2026-11-15T07:47:38Z 至 2026-11-23T08:47:25Z
- sailfishos-mirror/glibc：ok；分支 master
  采集窗口（UTC）：2026-11-15T07:47:38Z 至 2026-11-23T08:47:25Z

## 采集警告

- LLM 请求失败或响应无效，使用规则结果。
- RTEMS/sourceware-mirror-binutils-gdb：轻量标签没有独立时间，只能用所指提交的时间代替。
- gcc-mirror/gcc：轻量标签没有独立时间，只能用所指提交的时间代替。
- 分页在第 1 页停止，元数据覆盖不完整。

## 高优先级

### RISC-V: Tune the jump-table threshold for C9501 and SpacemiT X100

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-21T07:55:58Z
- 作者：majin2020；SHA：0edfdff3040104bb95feebf4c83d4eed71564d5f
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/0edfdff3040104bb95feebf4c83d4eed71564d5f)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:k3、keyword:hardware:spacemit、keyword:hardware:tune、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/case-values-threshold-1.c、path:gcc/testsuite/gcc.target/riscv/case-values-threshold-2.c、path:gcc/testsuite/gcc.target/riscv/case-values-threshold-3.c、path:gcc/testsuite/gcc.target/riscv/case-values-threshold-4.c、path:gcc/testsuite/gcc.target/riscv/case-values-threshold-5.c、path:gcc/testsuite/gcc.target/riscv/case-values-threshold-6.c、path:gcc/testsuite/gcc.target/riscv/rvv/vsetvl/pr126236.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/case-values-threshold-1.c、gcc/testsuite/gcc.target/riscv/case-values-threshold-2.c、gcc/testsuite/gcc.target/riscv/case-values-threshold-3.c、gcc/testsuite/gcc.target/riscv/case-values-threshold-4.c、gcc/testsuite/gcc.target/riscv/case-values-threshold-5.c、gcc/testsuite/gcc.target/riscv/case-values-threshold-6.c、gcc/testsuite/gcc.target/riscv/rvv/vsetvl/pr126236.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[RISC-V\] Drop duplicated Zihpm extension from spacemit-x60 core definition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-21T04:33:40Z
- 作者：JeffreyALaw；SHA：88f95ebe13064c5745d2571bf19b09ba641bf6fe
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/88f95ebe13064c5745d2571bf19b09ba641bf6fe)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:added、keyword:hardware:spacemit、keyword:isa-extension:extension、keyword:profile-abi:profile、keyword:profile-abi:rva22、path:gcc/config/riscv/riscv-cores.def、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-cores.def
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PATCH 1/1\] RISC-V: Add fminmax insn type

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T23:33:35Z
- 作者：tclin914；SHA：f7c5b126b8564cb63c9c106e763036453c1add37
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/f7c5b126b8564cb63c9c106e763036453c1add37)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:spacemit、path:gcc/config/riscv/andes-23-series.md、path:gcc/config/riscv/andes-25-series.md、path:gcc/config/riscv/andes-45-series.md、path:gcc/config/riscv/arcv-rhx100.md、path:gcc/config/riscv/arcv-rmx100.md、path:gcc/config/riscv/generic-ooo.md、path:gcc/config/riscv/generic.md、path:gcc/config/riscv/mips-i8500.md、path:gcc/config/riscv/mips-p8700.md、path:gcc/config/riscv/riscv.md、path:gcc/config/riscv/sifive-7.md、path:gcc/config/riscv/sifive-p400.md、path:gcc/config/riscv/sifive-p600.md、path:gcc/config/riscv/spacemit-x60.md、path:gcc/config/riscv/tt-ascalon-d8.md、path:gcc/config/riscv/xiangshan.md、path:gcc/config/riscv/xt-c908.md、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/andes-23-series.md、gcc/config/riscv/andes-25-series.md、gcc/config/riscv/andes-45-series.md、gcc/config/riscv/arcv-rhx100.md、gcc/config/riscv/arcv-rmx100.md、gcc/config/riscv/generic-ooo.md、gcc/config/riscv/generic.md、gcc/config/riscv/mips-i8500.md、gcc/config/riscv/mips-p8700.md、gcc/config/riscv/riscv.md、gcc/config/riscv/sifive-7.md、gcc/config/riscv/sifive-p400.md、gcc/config/riscv/sifive-p600.md、gcc/config/riscv/spacemit-x60.md、gcc/config/riscv/tt-ascalon-d8.md、gcc/config/riscv/xiangshan.md、gcc/config/riscv/xt-c908.md
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PATCH v2\] RISC-V: Allow IRA to allocate FPR to integer modes

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T23:27:24Z
- 作者：garthlei；SHA：1c6bee45b4c3d9f2500430371ef61d9487a5b8e7
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/1c6bee45b4c3d9f2500430371ef61d9487a5b8e7)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:spacemit、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/constraints.md、path:gcc/config/riscv/riscv.cc、path:gcc/config/riscv/riscv.md、path:gcc/config/riscv/thead.cc、path:gcc/config/riscv/vector.md、path:gcc/testsuite/gcc.target/riscv/fmv-lgamma.c、path:gcc/testsuite/gcc.target/riscv/xtheadmemidx-fpr-int-1.c、path:gcc/testsuite/gcc.target/riscv/xtheadmemidx-fpr-int-2.c、path:gcc/testsuite/gcc.target/riscv/xtheadmemidx-fpr-int.h、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/config/riscv/constraints.md、gcc/config/riscv/riscv.cc、gcc/config/riscv/riscv.md、gcc/config/riscv/thead.cc、gcc/config/riscv/vector.md、gcc/testsuite/gcc.target/riscv/fmv-lgamma.c、gcc/testsuite/gcc.target/riscv/xtheadmemidx-fpr-int-1.c、gcc/testsuite/gcc.target/riscv/xtheadmemidx-fpr-int-2.c、gcc/testsuite/gcc.target/riscv/xtheadmemidx-fpr-int.h
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PATCH\] RISC-V: Add memory-pair scheduling priorities

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T23:09:04Z
- 作者：majin2020；SHA：23022fdcd5ca8439049cca24b8c7d91f8fec9362
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/23022fdcd5ca8439049cca24b8c7d91f8fec9362)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:compiler-option:-mcpu、keyword:compiler-option:option、keyword:compiler-option:options、keyword:hardware:cpu、keyword:hardware:tune、keyword:profile-abi:abi、path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/sched-fusion-default.c、path:gcc/testsuite/gcc.target/riscv/sched-fusion-option-restore.c、path:gcc/testsuite/gcc.target/riscv/sched-fusion-priority-extended.c、path:gcc/testsuite/gcc.target/riscv/sched-fusion-priority-off.c、path:gcc/testsuite/gcc.target/riscv/sched-fusion-priority.c、path:gcc/testsuite/gcc.target/riscv/sched-fusion-unsupported-tune.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/sched-fusion-default.c、gcc/testsuite/gcc.target/riscv/sched-fusion-option-restore.c、gcc/testsuite/gcc.target/riscv/sched-fusion-priority-extended.c、gcc/testsuite/gcc.target/riscv/sched-fusion-priority-off.c、gcc/testsuite/gcc.target/riscv/sched-fusion-priority.c、gcc/testsuite/gcc.target/riscv/sched-fusion-unsupported-tune.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Merge the two zvknhb implicit entries

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T14:07:07Z
- 作者：kito-cheng；SHA：cf958e57a623111053f108e6e8fcc5cd9eb12479
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/cf958e57a623111053f108e6e8fcc5cd9eb12479)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:added、keyword:isa-extension:zvknhb、path:bfd/elfxx-riscv.c、token:risc-v、token:riscv
- 涉及文件：bfd/elfxx-riscv.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add Zbc implies Zbkc and Zvknhb implies Zvknha

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T13:39:56Z
- 作者：kito-cheng；SHA：60667464054da05f9822adf75e99da0daf23fc78
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/60667464054da05f9822adf75e99da0daf23fc78)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:isa-extension:zvknha、keyword:isa-extension:zvknhb、path:bfd/elfxx-riscv.c、path:gas/testsuite/gas/riscv/imply.d、path:gas/testsuite/gas/riscv/imply.s、token:risc-v、token:riscv
- 涉及文件：bfd/elfxx-riscv.c、gas/testsuite/gas/riscv/imply.d、gas/testsuite/gas/riscv/imply.s
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add Ziccid extension

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T13:39:56Z
- 作者：monkchiang；SHA：9caf79667b214062cc9c3f5c4a58c5ac8567b0ae
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/9caf79667b214062cc9c3f5c4a58c5ac8567b0ae)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、functional:adds、keyword:isa-extension:extension、path:bfd/elfxx-riscv.c、path:gas/testsuite/gas/riscv/attribute-ziccid.d、path:gas/testsuite/gas/riscv/march-help.l、token:risc-v、token:riscv
- 涉及文件：bfd/elfxx-riscv.c、gas/testsuite/gas/riscv/attribute-ziccid.d、gas/testsuite/gas/riscv/march-help.l
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add Sdext extension

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T13:39:56Z
- 作者：monkchiang；SHA：da9f1249e9157b33218518227dd51c70395cec24
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/da9f1249e9157b33218518227dd51c70395cec24)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:isa-extension:extension、path:bfd/elfxx-riscv.c、path:gas/testsuite/gas/riscv/imply.d、path:gas/testsuite/gas/riscv/imply.s、path:gas/testsuite/gas/riscv/march-help.l、token:risc-v
- 涉及文件：bfd/elfxx-riscv.c、gas/testsuite/gas/riscv/imply.d、gas/testsuite/gas/riscv/imply.s、gas/testsuite/gas/riscv/march-help.l
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Use zext.h for unsigned halfword extension with Zbkb

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T05:25:24Z
- 作者：pz9115；SHA：a281e745eea86b87466febb2cb6b63548daa31c3
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/a281e745eea86b87466febb2cb6b63548daa31c3)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:enable、functional:extend、keyword:isa-extension:extension、path:gcc/config/riscv/bitmanip.md、path:gcc/config/riscv/riscv.cc、path:gcc/config/riscv/riscv.md、path:gcc/testsuite/gcc.target/riscv/zbkb-zext-h.c、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/config/riscv/bitmanip.md、gcc/config/riscv/riscv.cc、gcc/config/riscv/riscv.md、gcc/testsuite/gcc.target/riscv/zbkb-zext-h.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Use inverted logical instructions for constants with Zbkb

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T05:25:24Z
- 作者：pz9115；SHA：b9d46c62015e8cb2e9b896a1d663cd85a0b4690b
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/b9d46c62015e8cb2e9b896a1d663cd85a0b4690b)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:enable、keyword:isa-extension:zbb、path:gcc/config/riscv/bitmanip.md、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/zbkb-logic-imm.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/bitmanip.md、gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/zbkb-logic-imm.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add the zihpm extension to the rva22u64 profile

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-19T09:02:52Z
- 作者：parras；SHA：3c40c25332c56cc0064a5a848d177ccd1ab44912
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/3c40c25332c56cc0064a5a848d177ccd1ab44912)
- 规则判断：high / profile-abi；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:isa-extension:extension、keyword:profile-abi:profile、keyword:profile-abi:rva22u64、path:gcc/config/riscv/riscv-profiles.def、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-profiles.def
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V Profile 或 ABI相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add support for the Shlcofideleg extension

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-19T08:03:55Z
- 作者：pz9115；SHA：7d157b544f4ad3fd70fc79fad5e726df1ab03dbe
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/7d157b544f4ad3fd70fc79fad5e726df1ab03dbe)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、functional:support、keyword:isa-extension:extension、path:bfd/elfxx-riscv.c、path:gas/testsuite/gas/riscv/imply.d、path:gas/testsuite/gas/riscv/imply.s、path:gas/testsuite/gas/riscv/march-help.l、token:risc-v、token:riscv
- 涉及文件：bfd/elfxx-riscv.c、gas/NEWS、gas/testsuite/gas/riscv/imply.d、gas/testsuite/gas/riscv/imply.s、gas/testsuite/gas/riscv/march-help.l
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add minimal support for Zvdota and Zvbdota extension family

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T14:46:32Z
- 作者：pz9115；SHA：3eaabb026f6cec4f0ff5cde7a6ee21b007e1c316
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/3eaabb026f6cec4f0ff5cde7a6ee21b007e1c316)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、functional:enable、functional:support、keyword:isa-extension:extension、keyword:isa-extension:zvbdot、keyword:isa-extension:zvbdota、keyword:isa-extension:zvdota、path:gcc/common/config/riscv/riscv-common.cc、path:gcc/config/riscv/riscv-ext.def、path:gcc/config/riscv/riscv-ext.opt、path:gcc/doc/riscv-ext.texi、token:risc-v、token:riscv
- 涉及文件：gcc/common/config/riscv/riscv-common.cc、gcc/config/riscv/riscv-ext.def、gcc/config/riscv/riscv-ext.opt、gcc/doc/riscv-ext.texi
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add RVV intrinsics for Zvdota

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T14:46:32Z
- 作者：pz9115；SHA：5b9f963b31192a478638c276151604677b65b7c0
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/5b9f963b31192a478638c276151604677b65b7c0)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、functional:supports、keyword:isa-extension:extension、keyword:isa-extension:zvdota、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/genrvv-type-indexer.cc、path:gcc/config/riscv/riscv-vector-builtins-bases.cc、path:gcc/config/riscv/riscv-vector-builtins-bases.h、path:gcc/config/riscv/riscv-vector-builtins-functions.def、path:gcc/config/riscv/riscv-vector-builtins-shapes.cc、path:gcc/config/riscv/riscv-vector-builtins-shapes.h、path:gcc/config/riscv/riscv-vector-builtins.cc、path:gcc/config/riscv/riscv-vector-builtins.def、path:gcc/config/riscv/riscv-vector-builtins.h、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-altfmt-chain.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-bf16-elen-fail.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-elen-dependency.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-fp8-mode-fail.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-fp8-overloaded-fixed.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-fp8-overloaded.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-i16-require-extension.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-intrinsic.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-lmul.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-no-rm-fail.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-require-extension.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/genrvv-type-indexer.cc、gcc/config/riscv/riscv-vector-builtins-bases.cc、gcc/config/riscv/riscv-vector-builtins-bases.h、gcc/config/riscv/riscv-vector-builtins-functions.def、gcc/config/riscv/riscv-vector-builtins-shapes.cc、gcc/config/riscv/riscv-vector-builtins-shapes.h、gcc/config/riscv/riscv-vector-builtins.cc、gcc/config/riscv/riscv-vector-builtins.def、gcc/config/riscv/riscv-vector-builtins.h、gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-altfmt-chain.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-bf16-elen-fail.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-elen-dependency.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-fp8-mode-fail.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-fp8-overloaded-fixed.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-fp8-overloaded.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-i16-require-extension.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-intrinsic.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-lmul.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-no-rm-fail.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvdota-require-extension.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add RVV intrinsics for Zvbdota

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T14:46:32Z
- 作者：pz9115；SHA：6b58ef48245e22dcb1edfa75137ff0b426c9299b
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/6b58ef48245e22dcb1edfa75137ff0b426c9299b)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:isa-extension:extension、keyword:isa-extension:zvbdota、keyword:vector-crypto-hypervisor:vector、keyword:vector-crypto-hypervisor:vlen、path:gcc/config/riscv/riscv-vector-builtins-bases.cc、path:gcc/config/riscv/riscv-vector-builtins-bases.h、path:gcc/config/riscv/riscv-vector-builtins-functions.def、path:gcc/config/riscv/riscv-vector-builtins-shapes.cc、path:gcc/config/riscv/riscv-vector-builtins-shapes.h、path:gcc/config/riscv/riscv-vector-builtins.cc、path:gcc/config/riscv/riscv-vector-builtins.def、path:gcc/config/riscv/riscv-vector-builtins.h、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-acc-lmul-vlen32-fail.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-acc-lmul-vlen64-fail.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-altfmt-chain.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-avlprop.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-fixed-max.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-invalid.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-scalable.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-vlen128-invalid.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-vlen512-invalid.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-vlen512.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-intrinsic.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-no-overlap.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-no-rm-fail.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-require-extension.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-vector-builtins-bases.cc、gcc/config/riscv/riscv-vector-builtins-bases.h、gcc/config/riscv/riscv-vector-builtins-functions.def、gcc/config/riscv/riscv-vector-builtins-shapes.cc、gcc/config/riscv/riscv-vector-builtins-shapes.h、gcc/config/riscv/riscv-vector-builtins.cc、gcc/config/riscv/riscv-vector-builtins.def、gcc/config/riscv/riscv-vector-builtins.h、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-acc-lmul-vlen32-fail.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-acc-lmul-vlen64-fail.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-altfmt-chain.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-avlprop.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-fixed-max.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-invalid.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-scalable.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-vlen128-invalid.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-vlen512-invalid.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-ci-vlen512.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-intrinsic.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-no-overlap.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-no-rm-fail.c、gcc/testsuite/gcc.target/riscv/rvv/base/zvbdota-require-extension.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add machine patterns for Zvdota and Zvbdota instructions

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T14:46:32Z
- 作者：pz9115；SHA：7e81d9c9f2f5cd7e75f333370939f0cdd1e7ee77
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/7e81d9c9f2f5cd7e75f333370939f0cdd1e7ee77)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、functional:extend、keyword:hardware:spacemit、keyword:isa-extension:extension、keyword:isa-extension:zvbdota、keyword:isa-extension:zvdota、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/andes-23-series.md、path:gcc/config/riscv/andes-25-series.md、path:gcc/config/riscv/andes-45-series.md、path:gcc/config/riscv/arcv-rhx100.md、path:gcc/config/riscv/arcv-rmx100.md、path:gcc/config/riscv/generic-vector-ooo.md、path:gcc/config/riscv/mips-i8500.md、path:gcc/config/riscv/mips-p8700.md、path:gcc/config/riscv/predicates.md、path:gcc/config/riscv/riscv-avlprop.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/config/riscv/riscv.md、path:gcc/config/riscv/sifive-7.md、path:gcc/config/riscv/sifive-p400.md、path:gcc/config/riscv/sifive-p600.md、path:gcc/config/riscv/spacemit-x60.md、path:gcc/config/riscv/tt-ascalon-d8.md、path:gcc/config/riscv/vector-dot.md、path:gcc/config/riscv/vector-iterators.md、path:gcc/config/riscv/vector.md、path:gcc/config/riscv/xiangshan.md、path:gcc/config/riscv/xt-c908.md、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/andes-23-series.md、gcc/config/riscv/andes-25-series.md、gcc/config/riscv/andes-45-series.md、gcc/config/riscv/arcv-rhx100.md、gcc/config/riscv/arcv-rmx100.md、gcc/config/riscv/generic-vector-ooo.md、gcc/config/riscv/mips-i8500.md、gcc/config/riscv/mips-p8700.md、gcc/config/riscv/predicates.md、gcc/config/riscv/riscv-avlprop.cc、gcc/config/riscv/riscv-protos.h、gcc/config/riscv/riscv.md、gcc/config/riscv/sifive-7.md、gcc/config/riscv/sifive-p400.md、gcc/config/riscv/sifive-p600.md、gcc/config/riscv/spacemit-x60.md、gcc/config/riscv/tt-ascalon-d8.md、gcc/config/riscv/vector-dot.md、gcc/config/riscv/vector-iterators.md、gcc/config/riscv/vector.md、gcc/config/riscv/xiangshan.md、gcc/config/riscv/xt-c908.md
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Enable macro-fusion pairs for xt-c9501fdvt

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:51:46Z
- 作者：majin2020；SHA：44f1ea3752118d32c5ea7e88ce33347bf6f63e41
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/44f1ea3752118d32c5ea7e88ce33347bf6f63e41)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、functional:enable、functional:enabled、keyword:hardware:tune、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/autopref-xt-c9501fdvt.c、path:gcc/testsuite/gcc.target/riscv/fusion-add-addi-andi.c、path:gcc/testsuite/gcc.target/riscv/fusion-add-ldst.c、path:gcc/testsuite/gcc.target/riscv/fusion-add-st.c、path:gcc/testsuite/gcc.target/riscv/fusion-addw-adduw-ldst.c、path:gcc/testsuite/gcc.target/riscv/fusion-addw-adduw-st.c、path:gcc/testsuite/gcc.target/riscv/fusion-andi-add-addi.c、path:gcc/testsuite/gcc.target/riscv/fusion-andi-addiw-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-andi-adduw-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-c950-lui-auipc.c、path:gcc/testsuite/gcc.target/riscv/fusion-ldindexed.c、path:gcc/testsuite/gcc.target/riscv/fusion-ldst-pair-dec.c、path:gcc/testsuite/gcc.target/riscv/fusion-ldst-pair-inc.c、path:gcc/testsuite/gcc.target/riscv/fusion-load-dest-equal-rtl-add-ldst.c、path:gcc/testsuite/gcc.target/riscv/fusion-load-dest-equal-rtl-postindex.c、path:gcc/testsuite/gcc.target/riscv/fusion-logic-logic-zbkb.c、path:gcc/testsuite/gcc.target/riscv/fusion-logic-logic.c、path:gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-rv32-zilsd.c、path:gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-ldst-pair.c、path:gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-postindex.c、path:gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-preindex-st.c、path:gcc/testsuite/gcc.target/riscv/fusion-mv-li-andi-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-pair-subreg-prera-positive.c、path:gcc/testsuite/gcc.target/riscv/fusion-postindex-ldst.c、path:gcc/testsuite/gcc.target/riscv/fusion-postindex-st.c、path:gcc/testsuite/gcc.target/riscv/fusion-preindex-load-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-preindex-load.c、path:gcc/testsuite/gcc.target/riscv/fusion-preindex-st.c、path:gcc/testsuite/gcc.target/riscv/fusion-slli-srli.c、path:gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-add-andi.c、path:gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-andi-add.c、path:gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-logic-logic.c、path:gcc/testsuite/gcc.target/riscv/fusion-srli-add-zero-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-srli-add.c、path:gcc/testsuite/gcc.target/riscv/fusion-sub-seqz-snez.c、path:gcc/testsuite/gcc.target/riscv/fusion-word-positive-rtl-slli-srli.c、path:gcc/testsuite/gcc.target/riscv/fusion-word-positive-rtl-srli-add.c、path:gcc/testsuite/gcc.target/riscv/fusion-zilsd-no-overlap.c、path:gcc/testsuite/gcc.target/riscv/fusion-zilsd-overlap.c、token:risc-v、token:riscv、token:rv32
- 涉及文件：gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/autopref-xt-c9501fdvt.c、gcc/testsuite/gcc.target/riscv/fusion-add-addi-andi.c、gcc/testsuite/gcc.target/riscv/fusion-add-ldst.c、gcc/testsuite/gcc.target/riscv/fusion-add-st.c、gcc/testsuite/gcc.target/riscv/fusion-addw-adduw-ldst.c、gcc/testsuite/gcc.target/riscv/fusion-addw-adduw-st.c、gcc/testsuite/gcc.target/riscv/fusion-andi-add-addi.c、gcc/testsuite/gcc.target/riscv/fusion-andi-addiw-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-andi-adduw-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-c950-lui-auipc.c、gcc/testsuite/gcc.target/riscv/fusion-ldindexed.c、gcc/testsuite/gcc.target/riscv/fusion-ldst-pair-dec.c、gcc/testsuite/gcc.target/riscv/fusion-ldst-pair-inc.c、gcc/testsuite/gcc.target/riscv/fusion-load-dest-equal-rtl-add-ldst.c、gcc/testsuite/gcc.target/riscv/fusion-load-dest-equal-rtl-postindex.c、gcc/testsuite/gcc.target/riscv/fusion-logic-logic-zbkb.c、gcc/testsuite/gcc.target/riscv/fusion-logic-logic.c、gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-rv32-zilsd.c、gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-ldst-pair.c、gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-postindex.c、gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-preindex-st.c、gcc/testsuite/gcc.target/riscv/fusion-mv-li-andi-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-pair-subreg-prera-positive.c、gcc/testsuite/gcc.target/riscv/fusion-postindex-ldst.c、gcc/testsuite/gcc.target/riscv/fusion-postindex-st.c、gcc/testsuite/gcc.target/riscv/fusion-preindex-load-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-preindex-load.c、gcc/testsuite/gcc.target/riscv/fusion-preindex-st.c、gcc/testsuite/gcc.target/riscv/fusion-slli-srli.c、gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-add-andi.c、gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-andi-add.c、gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-logic-logic.c、gcc/testsuite/gcc.target/riscv/fusion-srli-add-zero-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-srli-add.c、gcc/testsuite/gcc.target/riscv/fusion-sub-seqz-snez.c、gcc/testsuite/gcc.target/riscv/fusion-word-positive-rtl-slli-srli.c、gcc/testsuite/gcc.target/riscv/fusion-word-positive-rtl-srli-add.c、gcc/testsuite/gcc.target/riscv/fusion-zilsd-no-overlap.c、gcc/testsuite/gcc.target/riscv/fusion-zilsd-overlap.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add descending floating-point load/store pair fusion

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:51:41Z
- 作者：majin2020；SHA：a56a19ee20b6b674952362a5ba261812b78b95e5
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/a56a19ee20b6b674952362a5ba261812b78b95e5)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:tune、path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-fldfst-pair-dec.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-fldfst-pair-dec.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add descending integer load/store pair fusion

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:51:32Z
- 作者：majin2020；SHA：8904680968822dd9416ec4878cd1320d04d43baf
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/8904680968822dd9416ec4878cd1320d04d43baf)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:cpu、path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-ldst-pair-dec.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-ldst-pair-dec.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add ascending integer load/store pair fusion

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:51:28Z
- 作者：majin2020；SHA：abe009e4a16c0f099f6641892552267b7da0a920
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/abe009e4a16c0f099f6641892552267b7da0a920)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:cpu、path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-ldst-pair-inc.c、path:gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-ldst-pair-unaligned.c、path:gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-ldst-pair.c、path:gcc/testsuite/gcc.target/riscv/fusion-pair-subreg-prera-negative.c、path:gcc/testsuite/gcc.target/riscv/fusion-pair-subreg-prera-positive.c、token:risc-v、token:riscv、token:rv32
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-ldst-pair-inc.c、gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-ldst-pair-unaligned.c、gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-ldst-pair.c、gcc/testsuite/gcc.target/riscv/fusion-pair-subreg-prera-negative.c、gcc/testsuite/gcc.target/riscv/fusion-pair-subreg-prera-positive.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add POSTINDEX\_ST macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:51:23Z
- 作者：majin2020；SHA：ff9bc39fae1906702afb6257312fcea20a347456
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/ff9bc39fae1906702afb6257312fcea20a347456)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:cpu、path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-postindex.c、path:gcc/testsuite/gcc.target/riscv/fusion-postindex-st.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-postindex.c、gcc/testsuite/gcc.target/riscv/fusion-postindex-st.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add POSTINDEX\_LD macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:51:19Z
- 作者：majin2020；SHA：3caa9ba317c14a6cc5c8567528f90fac8688b982
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/3caa9ba317c14a6cc5c8567528f90fac8688b982)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:cpu、path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-load-dest-equal-rtl-postindex.c、path:gcc/testsuite/gcc.target/riscv/fusion-postindex-ldst.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-load-dest-equal-rtl-postindex.c、gcc/testsuite/gcc.target/riscv/fusion-postindex-ldst.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add PREINDEX\_ST macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:51:14Z
- 作者：majin2020；SHA：6e66ec4db2db668e5e5bc00bbb634ac5d9d78b6e
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/6e66ec4db2db668e5e5bc00bbb634ac5d9d78b6e)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:cpu、path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-preindex-st.c、path:gcc/testsuite/gcc.target/riscv/fusion-preindex-st.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-memory-rtl-shapes-preindex-st.c、gcc/testsuite/gcc.target/riscv/fusion-preindex-st.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add SRLI\_ADD macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:51:04Z
- 作者：majin2020；SHA：44b0b38f5cf848d73a461cb16029ba71bd44276f
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/44b0b38f5cf848d73a461cb16029ba71bd44276f)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:cpu、path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-srli-add-zero-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-srli-add.c、path:gcc/testsuite/gcc.target/riscv/fusion-word-positive-rtl-srli-add.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-srli-add-zero-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-srli-add.c、gcc/testsuite/gcc.target/riscv/fusion-word-positive-rtl-srli-add.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add SLLI\_SRLI macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:51:00Z
- 作者：majin2020；SHA：049d6912b8e31780a52501468825da0c1368c727
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/049d6912b8e31780a52501468825da0c1368c727)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:cpu、path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-slli-srli.c、path:gcc/testsuite/gcc.target/riscv/fusion-word-positive-rtl-slli-srli.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-slli-srli.c、gcc/testsuite/gcc.target/riscv/fusion-word-positive-rtl-slli-srli.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Refine macro-fusion helper predicates

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:50:30Z
- 作者：majin2020；SHA：1f2794c98059b452a7d5947e7a5e6e587eefde53
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/1f2794c98059b452a7d5947e7a5e6e587eefde53)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:hardware:microarchitecture、path:gcc/config/riscv/riscv-fusion.cc、path:gcc/testsuite/gcc.target/riscv/fusion-lui-addi-prera-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-lui-addi-source-mismatch-postra-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-lui-addi-source-mismatch-rtl.c、token:risc-v、token:riscv、token:rv64
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/testsuite/gcc.target/riscv/fusion-lui-addi-prera-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-lui-addi-source-mismatch-postra-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-lui-addi-source-mismatch-rtl.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Combine Zba shift-add with word rotations

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-17T16:59:57Z
- 作者：pz9115；SHA：ef1af9e6a6cc75c29a575295e685d44fe2a16f60
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/ef1af9e6a6cc75c29a575295e685d44fe2a16f60)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:isa-extension:zba、keyword:isa-extension:zbb、path:gcc/config/riscv/bitmanip.md、path:gcc/testsuite/gcc.target/riscv/zba-shNadd-13.c、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/config/riscv/bitmanip.md、gcc/testsuite/gcc.target/riscv/zba-shNadd-13.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### linux: remove time64 redirects for \_\_TIMESIZE=64 architectures

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-16T17:12:32Z
- 作者：arndb；SHA：744c8db1f865f450699f293eb9d700ff22671297
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/744c8db1f865f450699f293eb9d700ff22671297)
- 规则判断：high / profile-abi；打包候选：是，待人工评估
- 命中规则：functional:support、keyword:profile-abi:abi、path:sysdeps/unix/sysv/linux/riscv/sysdep.h
- 涉及文件：nptl/pthread\_mutex\_lock.c、nptl/pthread\_mutex\_timedlock.c、nptl/pthread\_mutex\_trylock.c、nptl/pthread\_mutex\_unlock.c、sysdeps/unix/sysv/linux/arc/sysdep.h、sysdeps/unix/sysv/linux/loongarch/sysdep.h、sysdeps/unix/sysv/linux/or1k/sysdep.h、sysdeps/unix/sysv/linux/riscv/sysdep.h
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V Profile 或 ABI相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。


## 中优先级

### \[PR rtl-optimization/128910\] Fix incorrect equivalence between SUBREGS with different promotion state

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-21T14:09:43Z
- 作者：JeffreyALaw；SHA：7565093dd76ecbbb9b5e664db38f01680b72ac1a
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/7565093dd76ecbbb9b5e664db38f01680b72ac1a)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、keyword:isa-extension:extension、token:risc-v
- 涉及文件：gcc/cse.cc、gcc/testsuite/gcc.dg/torture/pr128910.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix the memcpy threshold check for runtime lengths

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-21T08:01:40Z
- 作者：majin2020；SHA：ae764adb0ce2ff560542b507799fa28e818f191d
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/ae764adb0ce2ff560542b507799fa28e818f191d)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-string.cc、path:gcc/testsuite/gcc.target/riscv/rvv/base/cpymem-size-threshold-move.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/cpymem-size-threshold.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-string.cc、gcc/testsuite/gcc.target/riscv/rvv/base/cpymem-size-threshold-move.c、gcc/testsuite/gcc.target/riscv/rvv/base/cpymem-size-threshold.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PATCH v2\] middle-end: Fix CRC computation for 24-iteration loops \[PR127984\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T23:56:37Z
- 作者：tantei3；SHA：f97104c61a6cf4770f4d397f91a6e78426720e28
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/f97104c61a6cf4770f4d397f91a6e78426720e28)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、path:gcc/config/riscv/bitmanip.md、token:riscv
- 涉及文件：gcc/builtins.cc、gcc/config/aarch64/aarch64.md、gcc/config/i386/i386.md、gcc/config/loongarch/loongarch.md、gcc/config/riscv/bitmanip.md、gcc/expr.cc、gcc/expr.h、gcc/internal-fn.cc、gcc/testsuite/gcc.dg/pr127984.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PATCH\] RISC-V: Honor the memset threshold in all expansion paths

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T23:03:42Z
- 作者：majin2020；SHA：25c68e98dbafddb029d9d4e1d68c4f76e85ac2bc
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/25c68e98dbafddb029d9d4e1d68c4f76e85ac2bc)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-string.cc、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/setmem-cbo-threshold.c、path:gcc/testsuite/gcc.target/riscv/setmem-pieces-threshold.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-string.cc、gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/setmem-cbo-threshold.c、gcc/testsuite/gcc.target/riscv/setmem-pieces-threshold.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PATCH\] RISC-V: Keep scalar memcmp tail loads within the requested range

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T23:02:00Z
- 作者：majin2020；SHA：5f08a7e7a52c1aa634f7fe4e63ce22350fd85e1a
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/5f08a7e7a52c1aa634f7fe4e63ce22350fd85e1a)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-string.cc、path:gcc/testsuite/gcc.target/riscv/cmpmemsi-tail-safe.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-string.cc、gcc/testsuite/gcc.target/riscv/cmpmemsi-tail-safe.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PATCH 4/5\] RISC-V: Use Zbkc for wide CRC64 updates on RV64

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T22:56:42Z
- 作者：pz9115；SHA：2d5b266733b5bd4157a4be05868ce1f070458e20
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/2d5b266733b5bd4157a4be05868ce1f070458e20)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:correct、keyword:compiler-option:-march、keyword:hardware:spacemit、path:gcc/config/riscv/bitmanip.md、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/crc-rev-zbkc.c、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/config/riscv/bitmanip.md、gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/crc-rev-zbkc.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PATCH v2\] RISC-V: Hoist VXRM assignments despite calls

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T22:49:57Z
- 作者：garthlei；SHA：78d2ef518863a02e9a0d0edcef6e6ecf58b06f85
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/78d2ef518863a02e9a0d0edcef6e6ecf58b06f85)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:correctness、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/pr127086.c、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/rvv/autovec/pr127086.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Reuse legal VTYPE for whole-register moves

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T11:17:24Z
- 作者：garthlei；SHA：6b770d84867c112bbe0db9176da6f860705e99c5
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/6b770d84867c112bbe0db9176da6f860705e99c5)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:regression、path:gcc/config/riscv/riscv-vsetvl.cc、path:gcc/config/riscv/riscv-vsetvl.def、path:gcc/testsuite/gcc.target/riscv/rvv/base/whole-move-vtype-1.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/whole-move-vtype-2.c、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/config/riscv/riscv-vsetvl.cc、gcc/config/riscv/riscv-vsetvl.def、gcc/testsuite/gcc.target/riscv/rvv/base/whole-move-vtype-1.c、gcc/testsuite/gcc.target/riscv/rvv/base/whole-move-vtype-2.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Use rori and xori for a complemented sign bit with Zbkb

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T05:25:24Z
- 作者：pz9115；SHA：27a363607ed79235c112c044daa8501e9d1b4d6d
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/27a363607ed79235c112c044daa8501e9d1b4d6d)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv.md、path:gcc/testsuite/gcc.target/riscv/pr121778-3.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv.md、gcc/testsuite/gcc.target/riscv/pr121778-3.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix big-endian 2\*XLEN scalar register-pair order

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-19T19:37:57Z
- 作者：djtodoro；SHA：2666438724c3364795e733f53115af0f7b018770
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/2666438724c3364795e733f53115af0f7b018770)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、keyword:profile-abi:abi、keyword:profile-abi:psabi、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/abi/rv32be-abi-2xlen-aggregate-return.c、path:gcc/testsuite/gcc.target/riscv/abi/rv32be-abi-2xlen-aggregate.c、path:gcc/testsuite/gcc.target/riscv/abi/rv32be-abi-2xlen-float-incoming.c、path:gcc/testsuite/gcc.target/riscv/abi/rv32be-abi-2xlen-scalar-arg.c、path:gcc/testsuite/gcc.target/riscv/abi/rv32be-abi-2xlen-scalar-return.c、path:gcc/testsuite/gcc.target/riscv/abi/rv64be-abi-2xlen-scalar-incoming.c、path:gcc/testsuite/gcc.target/riscv/abi/rv64be-abi-2xlen-vararg.c、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/abi/rv32be-abi-2xlen-aggregate-return.c、gcc/testsuite/gcc.target/riscv/abi/rv32be-abi-2xlen-aggregate.c、gcc/testsuite/gcc.target/riscv/abi/rv32be-abi-2xlen-float-incoming.c、gcc/testsuite/gcc.target/riscv/abi/rv32be-abi-2xlen-scalar-arg.c、gcc/testsuite/gcc.target/riscv/abi/rv32be-abi-2xlen-scalar-return.c、gcc/testsuite/gcc.target/riscv/abi/rv64be-abi-2xlen-scalar-incoming.c、gcc/testsuite/gcc.target/riscv/abi/rv64be-abi-2xlen-vararg.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### Rename gdb::make\_array\_view to gdb::make\_span

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-19T16:02:40Z
- 作者：tromey；SHA：51f30518b93bc7850fb05fb0c66224a2fea2ce6b
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/51f30518b93bc7850fb05fb0c66224a2fea2ce6b)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:bug、path:gdb/riscv-ravenscar-thread.c、path:gdb/riscv-tdep.c
- 涉及文件：gdb/ada-exp-parser.c、gdb/ada-lang.c、gdb/ada-valprint.c、gdb/alpha-tdep.c、gdb/amd-dbgapi-target.c、gdb/arm-tdep.c、gdb/block.h、gdb/compile/compile-object-run.c、gdb/disasm.c、gdb/dwarf2/attribute.h、gdb/dwarf2/call-site.h、gdb/dwarf2/expr.c、gdb/dwarf2/frame.c、gdb/dwarf2/frame.h、gdb/dwarf2/loc.c、gdb/dwarf2/loc.h、gdb/dwarf2/read-debug-names.c、gdb/dwarf2/read.c、gdb/eval.c、gdb/extract-store-integer.c、gdb/extract-store-integer.h、gdb/f-lang.c、gdb/gdb\_bfd.c、gdb/gdbtypes.h、gdb/guile/scm-value.c、gdb/i386-tdep.c、gdb/i387-tdep.c、gdb/ia64-tdep.c、gdb/infcall.c、gdb/jit.c、gdb/m68k-tdep.c、gdb/mips-tdep.c、gdb/ppc-sysv-tdep.c、gdb/python/py-value.c、gdb/regcache.c、gdb/regcache.h、gdb/remote.c、gdb/riscv-ravenscar-thread.c、gdb/riscv-tdep.c、gdb/rs6000-tdep.c、gdb/unittests/span-selftests.c、gdb/valops.c、gdb/valprint.c、gdb/value.c、gdbserver/regcache.cc、gdbsupport/common-regcache.h、gdbsupport/span.h
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add no-op relax pass 0 to update section VMAs before shortening \[PR34979\]

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-19T08:49:05Z
- 作者：Xeonacid；SHA：20a3bfdbee7e4615e96d779744e25e272beb1f4c
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/20a3bfdbee7e4615e96d779744e25e272beb1f4c)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:bfd/elfnn-riscv.c、path:ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、path:ld/testsuite/ld-riscv-elf/pr34979-rv32.d、path:ld/testsuite/ld-riscv-elf/pr34979-rv64.d、path:ld/testsuite/ld-riscv-elf/pr34979.s、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：bfd/elfnn-riscv.c、ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、ld/testsuite/ld-riscv-elf/pr34979-rv32.d、ld/testsuite/ld-riscv-elf/pr34979-rv64.d、ld/testsuite/ld-riscv-elf/pr34979.s
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### Make insn location an rtx\_insn member

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-19T02:15:17Z
- 作者：tbsaunde；SHA：440515ea003d11ebcd1a1ea1ab537e030727f1b3
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/440515ea003d11ebcd1a1ea1ab537e030727f1b3)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-sr.cc、token:riscv
- 涉及文件：gcc/cfgcleanup.cc、gcc/cfghooks.cc、gcc/cfgloop.cc、gcc/cfgrtl.cc、gcc/combine.cc、gcc/compare-elim.cc、gcc/config/aarch64/aarch64-speculation.cc、gcc/config/arm/arm.cc、gcc/config/avr/avr.cc、gcc/config/bfin/bfin.cc、gcc/config/bpf/bpf.cc、gcc/config/c6x/c6x.cc、gcc/config/i386/i386-features.cc、gcc/config/microblaze/microblaze.cc、gcc/config/mips/mips.cc、gcc/config/nvptx/nvptx.md、gcc/config/riscv/riscv-sr.cc、gcc/config/sh/sh.cc、gcc/config/sparc/sparc.cc、gcc/dumpfile.cc、gcc/emit-rtl.cc、gcc/except.cc、gcc/final.cc、gcc/gcse.cc、gcc/gdbinit.in、gcc/hierarchical\_discriminator.cc、gcc/ifcvt.cc、gcc/ira-emit.cc、gcc/modulo-sched.cc、gcc/print-rtl.cc、gcc/recog.cc、gcc/reorg.cc、gcc/rtl.h、gcc/var-tracking.cc
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix reg overlap for vs1 of vwsub\[u\].wv

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-19T01:27:40Z
- 作者：Incarnation-p-lee；SHA：357b4a26b693fa7b6e6ff8f6609184341737a1f3
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/357b4a26b693fa7b6e6ff8f6609184341737a1f3)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/vector.md、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/vector.md
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix zvfh iterators.

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T20:34:00Z
- 作者：Robin Dapp；SHA：ded50ad7dcf6297a95dcc0a2b59ef31f25d3b68c
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/ded50ad7dcf6297a95dcc0a2b59ef31f25d3b68c)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、keyword:isa-extension:zvfh、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/vector-iterators.md、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/vector-iterators.md
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Always record largest type for conv-dynamic \[PR128841\].

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T20:29:40Z
- 作者：Robin Dapp；SHA：f6ff8dc86aa77532192a70c54a1448dc2a083520
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/f6ff8dc86aa77532192a70c54a1448dc2a083520)
- 规则判断：medium / vector-crypto-hypervisor；打包候选：是，待人工评估
- 命中规则：keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-vector-costs.cc、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/pr128841.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-vector-costs.cc、gcc/testsuite/gcc.target/riscv/rvv/autovec/pr128841.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 向量、密码学或虚拟化相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### riscv: Terminate the frame-pointer chain at entry points \[BZ \#34950\]

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T14:42:56Z
- 作者：dl8sd11；SHA：64a191063925d6b8844f5185e34be19f4d2e49c1
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/64a191063925d6b8844f5185e34be19f4d2e49c1)
- 规则判断：medium / profile-abi；打包候选：是，待人工评估
- 命中规则：keyword:profile-abi:psabi、path:sysdeps/riscv/start.S、path:sysdeps/unix/sysv/linux/riscv/clone.S、path:sysdeps/unix/sysv/linux/riscv/clone3.S、token:risc-v、token:riscv
- 涉及文件：sysdeps/riscv/start.S、sysdeps/unix/sysv/linux/riscv/clone.S、sysdeps/unix/sysv/linux/riscv/clone3.S
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V Profile 或 ABI相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Combine zero-extended word masks with Zbs operations

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T14:41:14Z
- 作者：pz9115；SHA：fb66e0c3e24743e415c50eff069e61a935134e92
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/fb66e0c3e24743e415c50eff069e61a935134e92)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/bitmanip.md、path:gcc/testsuite/gcc.target/riscv/zbs-word-mask-2.c、path:gcc/testsuite/gcc.target/riscv/zbs-word-mask.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/bitmanip.md、gcc/testsuite/gcc.target/riscv/zbs-word-mask-2.c、gcc/testsuite/gcc.target/riscv/zbs-word-mask.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Preserve masks when complementing shift counts

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T14:41:09Z
- 作者：pz9115；SHA：ace34007589579c27cbe0b40575466d351bd049d
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/ace34007589579c27cbe0b40575466d351bd049d)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv.md、path:gcc/testsuite/gcc.target/riscv/pr123838.c、path:gcc/testsuite/gcc.target/riscv/shift-count-complement-1.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv.md、gcc/testsuite/gcc.target/riscv/pr123838.c、gcc/testsuite/gcc.target/riscv/shift-count-complement-1.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add ascending floating-point load/store pair fusion

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:51:36Z
- 作者：majin2020；SHA：146c81019b20e5c74c886a72fc5a1b29cf9767cd
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/146c81019b20e5c74c886a72fc5a1b29cf9767cd)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-fldfst-pair-inc.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-fldfst-pair-inc.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Generalize LDPREINCREMENT macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:51:09Z
- 作者：majin2020；SHA：6c695e3e27d6447289e6faa93cf9f8aaec874d36
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/6c695e3e27d6447289e6faa93cf9f8aaec874d36)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-fusion.cc、path:gcc/testsuite/gcc.target/riscv/fusion-preindex-load-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-preindex-load.c、token:risc-v、token:riscv、token:rv32
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/testsuite/gcc.target/riscv/fusion-preindex-load-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-preindex-load.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add LOGIC\_LOGIC macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:50:56Z
- 作者：majin2020；SHA：c50569c941a47dcc765cc4566663292809af968c
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/c50569c941a47dcc765cc4566663292809af968c)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-logic-logic-zbkb.c、path:gcc/testsuite/gcc.target/riscv/fusion-logic-logic.c、path:gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-logic-logic.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-logic-logic-zbkb.c、gcc/testsuite/gcc.target/riscv/fusion-logic-logic.c、gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-logic-logic.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add ANDI\_ADD macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:50:53Z
- 作者：majin2020；SHA：0355aff1c17cf1411e8d52d9745a3bb62d3e7fc1
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/0355aff1c17cf1411e8d52d9745a3bb62d3e7fc1)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-andi-add-addi.c、path:gcc/testsuite/gcc.target/riscv/fusion-andi-addiw-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-andi-adduw-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-andi-add.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-andi-add-addi.c、gcc/testsuite/gcc.target/riscv/fusion-andi-addiw-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-andi-adduw-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-andi-add.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add ADD\_ANDI macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:50:48Z
- 作者：majin2020；SHA：c4a190440076eb48dcc83536a3065fe0dbcac24b
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/c4a190440076eb48dcc83536a3065fe0dbcac24b)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-add-addi-andi.c、path:gcc/testsuite/gcc.target/riscv/fusion-mv-li-andi-rtl.c、path:gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-add-andi.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-add-addi-andi.c、gcc/testsuite/gcc.target/riscv/fusion-mv-li-andi-rtl.c、gcc/testsuite/gcc.target/riscv/fusion-special-positive-rtl-add-andi.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add ADD\_ST macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:50:45Z
- 作者：majin2020；SHA：e231dd9a5dfaa63df8fa6f11e251eb3b2d1adacc
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/e231dd9a5dfaa63df8fa6f11e251eb3b2d1adacc)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-add-st.c、path:gcc/testsuite/gcc.target/riscv/fusion-addw-adduw-st.c、token:risc-v、token:riscv、token:rv32
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-add-st.c、gcc/testsuite/gcc.target/riscv/fusion-addw-adduw-st.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Generalize LDINDEXED macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:50:40Z
- 作者：majin2020；SHA：0f42dd3a4f89e3dbebb6280b09fb391f64ad4da4
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/0f42dd3a4f89e3dbebb6280b09fb391f64ad4da4)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-fusion.cc、path:gcc/testsuite/gcc.target/riscv/fusion-add-ldst.c、path:gcc/testsuite/gcc.target/riscv/fusion-addw-adduw-ldst.c、path:gcc/testsuite/gcc.target/riscv/fusion-load-dest-equal-rtl-add-ldst.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/testsuite/gcc.target/riscv/fusion-add-ldst.c、gcc/testsuite/gcc.target/riscv/fusion-addw-adduw-ldst.c、gcc/testsuite/gcc.target/riscv/fusion-load-dest-equal-rtl-add-ldst.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add SUB\_SEQZ macro-fusion recognition

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T12:50:34Z
- 作者：majin2020；SHA：16529cbfd47efae4cac0ae23b08683fec8ec5ec7
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/16529cbfd47efae4cac0ae23b08683fec8ec5ec7)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-fusion.cc、path:gcc/config/riscv/riscv-protos.h、path:gcc/testsuite/gcc.target/riscv/fusion-sub-seqz-snez.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-fusion.cc、gcc/config/riscv/riscv-protos.h、gcc/testsuite/gcc.target/riscv/fusion-sub-seqz-snez.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Pass the detected core with -mcpu=native

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-18T08:07:26Z
- 作者：kito-cheng；SHA：72f8433690e893410155a14c22d72dc435b9f9e2
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/72f8433690e893410155a14c22d72dc435b9f9e2)
- 规则判断：medium / hardware；打包候选：是，待人工评估
- 命中规则：keyword:compiler-option:-march、keyword:compiler-option:-mcpu、keyword:compiler-option:options、keyword:hardware:cpu、path:gcc/config/riscv/driver-riscv.cc、path:gcc/config/riscv/riscv.h、path:gcc/testsuite/gcc.target/riscv/mcpu-native-1.c、path:gcc/testsuite/gcc.target/riscv/mcpu-native-1.cpuinfo、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/driver-riscv.cc、gcc/config/riscv/riscv.h、gcc/doc/invoke.texi、gcc/testsuite/gcc.target/riscv/mcpu-native-1.c、gcc/testsuite/gcc.target/riscv/mcpu-native-1.cpuinfo
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### expr: Clear an empty constructor of a poly-sized type \[PR121105\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-17T17:27:57Z
- 作者：Dominic P；SHA：ea7aa335f1708a0f7cac26042bb6b8e2835cf87f
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/ea7aa335f1708a0f7cac26042bb6b8e2835cf87f)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:regression、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr121105.c、token:riscv
- 涉及文件：gcc/expr.cc、gcc/testsuite/g++.target/aarch64/sve/pr121105.C、gcc/testsuite/gcc.target/aarch64/sve/pr121105\_1.c、gcc/testsuite/gcc.target/aarch64/sve/pr121105\_2.c、gcc/testsuite/gcc.target/riscv/rvv/base/pr121105.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Handle SImode masked bit and rotate counts

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-17T16:55:09Z
- 作者：pz9115；SHA：4a92fc1db586e08864a7ed5800cbcc9684178d0d
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/4a92fc1db586e08864a7ed5800cbcc9684178d0d)
- 规则判断：medium / isa-extension；打包候选：是，待人工评估
- 命中规则：keyword:isa-extension:zbb、path:gcc/config/riscv/bitmanip.md、path:gcc/testsuite/gcc.target/riscv/zbb-rol-ror-11.c、path:gcc/testsuite/gcc.target/riscv/zbs-masked-count-1.c、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/config/riscv/bitmanip.md、gcc/testsuite/gcc.target/riscv/zbb-rol-ror-11.c、gcc/testsuite/gcc.target/riscv/zbs-masked-count-1.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix the cost of word packing with Zbkb

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-17T06:03:29Z
- 作者：pz9115；SHA：0b13c6015560dfbcedc8d130623ba126927fba22
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/0b13c6015560dfbcedc8d130623ba126927fba22)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、keyword:isa-extension:zba、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/pack64-zba.c、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/pack64-zba.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。


## 低优先级

### gdb/testsuite: add support for running tests using QEMU

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-20T10:37:52Z
- 作者：janvrany；SHA：4c5680d95a9ba2ba692fb160ba6b2f90b469fdcc
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/4c5680d95a9ba2ba692fb160ba6b2f90b469fdcc)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:tests、low-value:testsuite、test-only、token:risc-v
- 涉及文件：gdb/testsuite/boards/qemu-user.exp
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add more test cases for vwsub\[u\].wv

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-19T01:27:52Z
- 作者：Incarnation-p-lee；SHA：4d2111cf1070ec23be4411def5df926311bdd3b3
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/4d2111cf1070ec23be4411def5df926311bdd3b3)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:test、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr112431-67.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr112431-68.c、test-only、token:risc-v、token:riscv
- 涉及文件：gcc/testsuite/gcc.target/riscv/rvv/base/pr112431-67.c、gcc/testsuite/gcc.target/riscv/rvv/base/pr112431-68.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add test cases for vwsubu.wv vs1 reg overlap

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-19T01:27:41Z
- 作者：Incarnation-p-lee；SHA：245142cf7e6364a4f2774c3636150473c9e0a93b
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/245142cf7e6364a4f2774c3636150473c9e0a93b)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:test、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u16-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u16-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u16-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u16-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u16-mf4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u32-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u32-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u32-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u32-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-mf4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-mf8.c、test-only、token:risc-v、token:riscv
- 涉及文件：gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u16-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u16-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u16-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u16-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u16-mf4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u32-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u32-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u32-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u32-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-mf4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv\_vs1-u8-mf8.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add test cases for vwsub.wv vs1 reg overlap

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-19T01:27:41Z
- 作者：Incarnation-p-lee；SHA：4b41a0b5ad47ed3c7b290dfb1070a48d29005a74
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/4b41a0b5ad47ed3c7b290dfb1070a48d29005a74)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:test、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i16-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i16-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i16-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i16-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i16-mf4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i32-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i32-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i32-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i32-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-mf4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-mf8.c、test-only、token:risc-v、token:riscv
- 涉及文件：gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i16-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i16-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i16-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i16-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i16-mf4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i32-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i32-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i32-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i32-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-mf4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv\_vs1-i8-mf8.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Adjust vwsub\[u\].wv m4 test cases for reg overlap

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-19T01:27:41Z
- 作者：Incarnation-p-lee；SHA：adbac8a0978e1a985dea4ce3c67ab1d381b8688e
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/adbac8a0978e1a985dea4ce3c67ab1d381b8688e)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:test、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv-i16-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv-i32-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv-i8-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv-u16-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv-u32-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv-u8-m4.c、test-only、token:risc-v、token:riscv
- 涉及文件：gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv-i16-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv-i32-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsub\_wv-i8-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv-u16-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv-u32-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsubu\_wv-u8-m4.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。
