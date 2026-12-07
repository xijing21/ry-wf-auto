# GNU RISC-V 上游更新报告

统计窗口（UTC）：2026-11-29T09:38:57Z 至 2026-12-07T09:37:58Z
生成时间（UTC）：2026-12-07T09:37:58Z

共 52 条相关更新：高 8、中 35、低 9。

优先级和打包候选由规则决定；LLM 辅助分析仅供参考，最终打包需人工评估和构建测试。
提交已合入不代表已经发布；关联 PR 的状态单独列出。

## 仓库采集状态

- RTEMS/sourceware-mirror-binutils-gdb：ok；分支 master
  采集窗口（UTC）：2026-11-29T09:38:57Z 至 2026-12-07T09:37:58Z
- gcc-mirror/gcc：ok；分支 master
  采集窗口（UTC）：2026-11-29T09:38:57Z 至 2026-12-07T09:37:58Z
- sailfishos-mirror/glibc：ok；分支 master
  采集窗口（UTC）：2026-11-29T09:38:57Z 至 2026-12-07T09:37:58Z

## 采集警告

- LLM 请求失败或响应无效，使用规则结果。
- RTEMS/sourceware-mirror-binutils-gdb：轻量标签没有独立时间，只能用所指提交的时间代替。
- gcc-mirror/gcc：轻量标签没有独立时间，只能用所指提交的时间代替。
- 分页在第 1 页停止，元数据覆盖不完整。

## 高优先级

### RISC-V: Move unaligned access support from tune to CPU features

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T07:12:49Z
- 作者：kito-cheng；SHA：7f81a926addc8cbe665879b0feeb8f23b23de2f1
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/7f81a926addc8cbe665879b0feeb8f23b23de2f1)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、functional:support、keyword:compiler-option:-mcpu、keyword:compiler-option:options、keyword:hardware:cpu、keyword:hardware:tune、keyword:vector-crypto-hypervisor:vector、path:gcc/common/config/riscv/riscv-common.cc、path:gcc/config/riscv/driver-riscv.cc、path:gcc/config/riscv/gen-riscv-mcpu-texi.cc、path:gcc/config/riscv/riscv-cores.def、path:gcc/config/riscv/riscv-protos.h、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/cpymem-32-ooo.c、path:gcc/testsuite/gcc.target/riscv/cpymem-64-ooo.c、path:gcc/testsuite/gcc.target/riscv/cpymem-pieces-threshold.c、path:gcc/testsuite/gcc.target/riscv/load-no-shift.c、path:gcc/testsuite/gcc.target/riscv/mcpu-unaligned-1.c、path:gcc/testsuite/gcc.target/riscv/movmem-scalar-32.c、path:gcc/testsuite/gcc.target/riscv/movmem-scalar-64.c、path:gcc/testsuite/gcc.target/riscv/predef-align-3.c、path:gcc/testsuite/gcc.target/riscv/predef-align-8.c、path:gcc/testsuite/gcc.target/riscv/setmem-scalar-64.c、token:risc-v、token:riscv
- 涉及文件：gcc/common/config/riscv/riscv-common.cc、gcc/config/riscv/driver-riscv.cc、gcc/config/riscv/gen-riscv-mcpu-texi.cc、gcc/config/riscv/riscv-cores.def、gcc/config/riscv/riscv-protos.h、gcc/config/riscv/riscv.cc、gcc/doc/invoke.texi、gcc/testsuite/gcc.target/riscv/cpymem-32-ooo.c、gcc/testsuite/gcc.target/riscv/cpymem-64-ooo.c、gcc/testsuite/gcc.target/riscv/cpymem-pieces-threshold.c、gcc/testsuite/gcc.target/riscv/load-no-shift.c、gcc/testsuite/gcc.target/riscv/mcpu-unaligned-1.c、gcc/testsuite/gcc.target/riscv/movmem-scalar-32.c、gcc/testsuite/gcc.target/riscv/movmem-scalar-64.c、gcc/testsuite/gcc.target/riscv/predef-align-3.c、gcc/testsuite/gcc.target/riscv/predef-align-8.c、gcc/testsuite/gcc.target/riscv/setmem-scalar-64.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Do not let -mtune allow misaligned accesses \[PR126640\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T07:12:49Z
- 作者：kito-cheng；SHA：a0b9eb2dc14273e0dae3f79d01ba01d13b586c47
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/a0b9eb2dc14273e0dae3f79d01ba01d13b586c47)
- 规则判断：high / compiler-option；打包候选：是，待人工评估
- 命中规则：functional:add、functional:support、keyword:compiler-option:-march、keyword:compiler-option:-mcpu、keyword:compiler-option:option、keyword:compiler-option:options、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv.cc、path:gcc/config/riscv/riscv.opt、path:gcc/testsuite/gcc.target/riscv/cpymem-32-ooo.c、path:gcc/testsuite/gcc.target/riscv/cpymem-64-ooo.c、path:gcc/testsuite/gcc.target/riscv/load-no-shift.c、path:gcc/testsuite/gcc.target/riscv/movmem-scalar-32.c、path:gcc/testsuite/gcc.target/riscv/movmem-scalar-64.c、path:gcc/testsuite/gcc.target/riscv/pr126640-1.c、path:gcc/testsuite/gcc.target/riscv/pr126640-2.c、path:gcc/testsuite/gcc.target/riscv/predef-align-1.c、path:gcc/testsuite/gcc.target/riscv/predef-align-7.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/pr122445.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/pr126640-1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/pr126640-2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/pr126640-3.c、path:gcc/testsuite/gcc.target/riscv/setmem-scalar-32.c、path:gcc/testsuite/gcc.target/riscv/setmem-scalar-64.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv.cc、gcc/config/riscv/riscv.opt、gcc/doc/invoke.texi、gcc/testsuite/gcc.target/riscv/cpymem-32-ooo.c、gcc/testsuite/gcc.target/riscv/cpymem-64-ooo.c、gcc/testsuite/gcc.target/riscv/load-no-shift.c、gcc/testsuite/gcc.target/riscv/movmem-scalar-32.c、gcc/testsuite/gcc.target/riscv/movmem-scalar-64.c、gcc/testsuite/gcc.target/riscv/pr126640-1.c、gcc/testsuite/gcc.target/riscv/pr126640-2.c、gcc/testsuite/gcc.target/riscv/predef-align-1.c、gcc/testsuite/gcc.target/riscv/predef-align-7.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/pr122445.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/pr126640-1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/pr126640-2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/pr126640-3.c、gcc/testsuite/gcc.target/riscv/setmem-scalar-32.c、gcc/testsuite/gcc.target/riscv/setmem-scalar-64.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 编译选项相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Tune return scheduling for RAS prediction

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-03T05:44:30Z
- 作者：garthlei；SHA：0151a7bf5e3d237a12f263cc62ee49c390b67f78
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/0151a7bf5e3d237a12f263cc62ee49c390b67f78)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、functional:adds、functional:optimize、keyword:compiler-option:options、keyword:hardware:cpu、keyword:hardware:spacemit、keyword:hardware:tune、path:gcc/config/riscv/riscv-protos.h、path:gcc/config/riscv/riscv.cc、path:gcc/config/riscv/riscv.md、path:gcc/testsuite/gcc.target/riscv/return-ras-tune.c、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/config/riscv/riscv-protos.h、gcc/config/riscv/riscv.cc、gcc/config/riscv/riscv.md、gcc/testsuite/gcc.target/riscv/return-ras-tune.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Remove spurious Zalasr dependencies

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-03T04:38:02Z
- 作者：majin2020；SHA：09ec5b6500f68d54853ad2a3cbd28c099907eb5c
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/09ec5b6500f68d54853ad2a3cbd28c099907eb5c)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、functional:support、keyword:isa-extension:extension、keyword:isa-extension:zabha、path:bfd/elfxx-riscv.c、path:gas/testsuite/gas/riscv/zalasr-no-other-atomics-rv32.d、path:gas/testsuite/gas/riscv/zalasr-no-other-atomics-rv64.d、path:gas/testsuite/gas/riscv/zalasr-no-other-atomics.l、path:gas/testsuite/gas/riscv/zalasr-no-other-atomics.s、path:gas/testsuite/gas/riscv/zalasr-other-atomics.d、path:gas/testsuite/gas/riscv/zalasr-standalone-rv32.d、path:gas/testsuite/gas/riscv/zalasr-standalone-rv64.d、path:gas/testsuite/gas/riscv/zalasr-standalone.s、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：bfd/elfxx-riscv.c、gas/testsuite/gas/riscv/zalasr-no-other-atomics-rv32.d、gas/testsuite/gas/riscv/zalasr-no-other-atomics-rv64.d、gas/testsuite/gas/riscv/zalasr-no-other-atomics.l、gas/testsuite/gas/riscv/zalasr-no-other-atomics.s、gas/testsuite/gas/riscv/zalasr-other-atomics.d、gas/testsuite/gas/riscv/zalasr-standalone-rv32.d、gas/testsuite/gas/riscv/zalasr-standalone-rv64.d、gas/testsuite/gas/riscv/zalasr-standalone.s
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Support the ELF atomic ABI attribute

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-02T12:33:14Z
- 作者：majin2020；SHA：9bd59f3804bc5752059459567dcfe8816873dada
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/9bd59f3804bc5752059459567dcfe8816873dada)
- 规则判断：high / profile-abi；打包候选：是，待人工评估
- 命中规则：functional:support、keyword:profile-abi:abi、keyword:profile-abi:psabi、path:bfd/elfxx-riscv.c、path:gas/config/tc-riscv.c、path:gas/doc/c-riscv.texi、path:gas/testsuite/gas/riscv/attribute-atomic-abi-a6c.d、path:gas/testsuite/gas/riscv/attribute-atomic-abi-a6s.d、path:gas/testsuite/gas/riscv/attribute-atomic-abi-a7.d、path:gas/testsuite/gas/riscv/attribute-atomic-abi.s、path:include/elf/riscv.h、path:ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-a6c.d、path:ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-a6s.d、path:ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-a7.d、path:ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-incompatible-reverse.d、path:ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-incompatible.d、path:ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-invalid.d、path:ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi.s、path:ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、token:risc-v、token:riscv
- 涉及文件：bfd/elfxx-riscv.c、binutils/readelf.c、gas/config/tc-riscv.c、gas/doc/c-riscv.texi、gas/testsuite/gas/riscv/attribute-atomic-abi-a6c.d、gas/testsuite/gas/riscv/attribute-atomic-abi-a6s.d、gas/testsuite/gas/riscv/attribute-atomic-abi-a7.d、gas/testsuite/gas/riscv/attribute-atomic-abi.s、include/elf/riscv.h、ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-a6c.d、ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-a6s.d、ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-a7.d、ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-incompatible-reverse.d、ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-incompatible.d、ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi-invalid.d、ld/testsuite/ld-riscv-elf/attr-merge-atomic-abi.s、ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V Profile 或 ABI相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Record perm types.

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-01T20:07:20Z
- 作者：Robin Dapp；SHA：4f37557e26c2dde45965550beee43b9e5b7df882
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/4f37557e26c2dde45965550beee43b9e5b7df882)
- 规则判断：high / vector-crypto-hypervisor；打包候选：是，待人工评估
- 命中规则：functional:add、functional:adds、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-protos.h、path:gcc/config/riscv/riscv-v.cc、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-protos.h、gcc/config/riscv/riscv-v.cc
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 向量、密码学或虚拟化相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Determine perm costs.

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-01T20:07:20Z
- 作者：Robin Dapp；SHA：cb51f2a6f7a040c28d5569fb6fab1efdbd347459
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/cb51f2a6f7a040c28d5569fb6fab1efdbd347459)
- 规则判断：high / vector-crypto-hypervisor；打包候选：是，待人工评估
- 命中规则：functional:add、functional:adds、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-vector-costs.cc、path:gcc/config/riscv/riscv-vector-costs.h、path:gcc/testsuite/gcc.dg/vect/costmodel/riscv/rvv/pr113112-5.c、path:gcc/testsuite/gcc.dg/vect/costmodel/riscv/rvv/vec-perm-cost-1.c、path:gcc/testsuite/gcc.dg/vect/costmodel/riscv/rvv/vec-perm-cost-2.c、path:gcc/testsuite/gcc.dg/vect/costmodel/riscv/rvv/vec-perm-cost-3.c、path:gcc/testsuite/gcc.dg/vect/costmodel/riscv/rvv/vec-perm-cost-4.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-vector-costs.cc、gcc/config/riscv/riscv-vector-costs.h、gcc/testsuite/gcc.dg/vect/costmodel/riscv/rvv/pr113112-5.c、gcc/testsuite/gcc.dg/vect/costmodel/riscv/rvv/vec-perm-cost-1.c、gcc/testsuite/gcc.dg/vect/costmodel/riscv/rvv/vec-perm-cost-2.c、gcc/testsuite/gcc.dg/vect/costmodel/riscv/rvv/vec-perm-cost-3.c、gcc/testsuite/gcc.dg/vect/costmodel/riscv/rvv/vec-perm-cost-4.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 向量、密码学或虚拟化相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Pass unpunned vectype to record\_type\_sizes

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-30T11:54:11Z
- 作者：ZhongyaoChen；SHA：ffadb028553449b082911f7359965be7559e0f39
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/ffadb028553449b082911f7359965be7559e0f39)
- 规则判断：high / vector-crypto-hypervisor；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-vector-costs.cc、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/dyn-lmul-conv-3.c、token:risc-v、token:riscv、token:rv64
- 涉及文件：gcc/config/riscv/riscv-vector-costs.cc、gcc/testsuite/gcc.target/riscv/rvv/autovec/dyn-lmul-conv-3.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 向量、密码学或虚拟化相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。


## 中优先级

### RISC-V: Do not use a structured binding in riscv\_arch\_help

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-07T06:27:19Z
- 作者：kito-cheng；SHA：3eabdd6fe7bfece3594f233db9e1f860f190263b
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/3eabdd6fe7bfece3594f233db9e1f860f190263b)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/common/config/riscv/riscv-common.cc、token:risc-v、token:riscv
- 涉及文件：gcc/common/config/riscv/riscv-common.cc
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Install riscv-errata.def for plugins

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-07T06:18:07Z
- 作者：kito-cheng；SHA：32b6d5b8b8bf1e0dad93f56701fc997f96035287
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/32b6d5b8b8bf1e0dad93f56701fc997f96035287)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/t-riscv、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/t-riscv
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### adjust gnat P A C K A G E . N A M E S

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-05T05:00:44Z
- 作者：Alexandre Oliva；SHA：57a885697df591df58ad731998e9b8f9b3e7c05c
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/57a885697df591df58ad731998e9b8f9b3e7c05c)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/ada/libgnarl/s-linux\_\_riscv.ads、token:riscv
- 涉及文件：contrib/gnat-check-unit-name、gcc/ada/exp\_dist.adb、gcc/ada/gen\_il-internals.adb、gcc/ada/gen\_il-internals.ads、gcc/ada/gnat\_cuda.adb、gcc/ada/gnat\_cuda.ads、gcc/ada/libgnarl/s-linux.ads、gcc/ada/libgnarl/s-linux\_\_alpha.ads、gcc/ada/libgnarl/s-linux\_\_android-aarch64.ads、gcc/ada/libgnarl/s-linux\_\_android-arm.ads、gcc/ada/libgnarl/s-linux\_\_hppa.ads、gcc/ada/libgnarl/s-linux\_\_loongarch.ads、gcc/ada/libgnarl/s-linux\_\_mips.ads、gcc/ada/libgnarl/s-linux\_\_riscv.ads、gcc/ada/libgnarl/s-linux\_\_sparc.ads、gcc/ada/libgnarl/s-proinf.adb、gcc/ada/libgnarl/s-proinf.ads、gcc/ada/libgnarl/s-qnx.ads、gcc/ada/libgnarl/s-taprop.ads、gcc/ada/libgnat/a-iteint.ads、gcc/ada/libgnat/a-llizti.ads、gcc/ada/libgnat/a-lllwti.ads、gcc/ada/libgnat/a-lllzti.ads、gcc/ada/libgnat/a-nallfl.ads、gcc/ada/libgnat/a-nallfl\_\_wraplf.ads、gcc/ada/libgnat/a-ncelfu.ads、gcc/ada/libgnat/a-nlcefu.ads、gcc/ada/libgnat/a-nllcef.ads、gcc/ada/libgnat/a-nllrar.ads、gcc/ada/libgnat/a-nscefu.ads、gcc/ada/libgnat/a-nubinu.ads、gcc/ada/libgnat/a-ssizti.ads、gcc/ada/libgnat/a-stwisu.ads、gcc/ada/libgnat/a-stzfix.adb、gcc/ada/libgnat/a-stzsup.ads、gcc/ada/libgnat/a-szuzti\_\_shared.adb、gcc/ada/libgnat/a-wichun.adb、gcc/ada/libgnat/a-wtcoio.adb、gcc/ada/libgnat/a-wtcoio.ads、gcc/ada/libgnat/a-wtfiau.adb、gcc/ada/libgnat/a-wtfiau.ads、gcc/ada/libgnat/a-zchuni.adb、gcc/ada/libgnat/a-zchuni.ads、gcc/ada/libgnat/a-ztcoio.adb、gcc/ada/libgnat/a-ztcoio.ads、gcc/ada/libgnat/a-ztfiau.adb、gcc/ada/libgnat/a-ztfiau.ads、gcc/ada/libgnat/a-ztinau.adb、gcc/ada/libgnat/a-ztinau.ads、gcc/ada/libgnat/g-bubsor.adb、gcc/ada/libgnat/g-socpol\_\_dummy.ads、gcc/ada/libgnat/g-zspche.adb、gcc/ada/libgnat/s-bitfie.ads、gcc/ada/libgnat/s-crc32.adb、gcc/ada/libgnat/s-crc32.ads、gcc/ada/libgnat/s-expint.ads、gcc/ada/libgnat/s-fofi128.ads、gcc/ada/libgnat/s-imglllw.ads、gcc/ada/libgnat/s-io.ads、gcc/ada/libgnat/s-regpat.adb、gcc/ada/libgnat/s-shasto.adb、gcc/ada/libgnat/s-stausa.adb、gcc/ada/libgnat/s-stausa.ads、gcc/ada/libgnat/s-tsmona.adb、gcc/ada/libgnat/s-tsmona\_\_linux.adb、gcc/ada/libgnat/s-tsmona\_\_mingw.adb、gcc/ada/mdll-fil.adb、gcc/ada/mdll-fil.ads、gcc/ada/mdll-utl.adb、gcc/ada/mdll-utl.ads、gcc/ada/namet-sp.ads、gcc/ada/osint-b.adb、gcc/ada/osint-b.ads、gcc/ada/osint-c.adb、gcc/ada/osint-c.ads、gcc/ada/osint-l.adb、gcc/ada/osint-l.ads、gcc/ada/osint-m.adb、gcc/ada/osint-m.ads、gcc/ada/repinfo-input.adb、gcc/ada/repinfo-input.ads、gcc/ada/switch-b.adb、gcc/ada/switch-b.ads、gcc/ada/switch-c.adb、gcc/ada/switch-c.ads、gcc/ada/switch-m.adb、gcc/ada/switch-m.ads
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### riscv: Handle character conversion in RVV strrchr

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T23:34:17Z
- 作者：majin2020；SHA：381f4eac627ccdc8cff56d4739441db85b676b17
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/381f4eac627ccdc8cff56d4739441db85b676b17)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/riscv/rvv/strrchr.S、token:riscv
- 涉及文件：string/test-strrchr.c、sysdeps/riscv/rvv/strrchr.S
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Preserve the full barrier for legacy \_\_sync CAS with Zacas

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T14:32:51Z
- 作者：majin2020；SHA：1152d3b97ae14cd02630e7f8c902e8b76e89fbf2
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/1152d3b97ae14cd02630e7f8c902e8b76e89fbf2)
- 规则判断：medium / isa-extension；打包候选：是，待人工评估
- 命中规则：keyword:isa-extension:zacas、path:gcc/config/riscv/sync.md、path:gcc/testsuite/gcc.target/riscv/amo/zalasr-cas-rvwmo-a6s.c、path:gcc/testsuite/gcc.target/riscv/amo/zalasr-cas-ztso-a6s.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/sync.md、gcc/testsuite/gcc.target/riscv/amo/zalasr-cas-rvwmo-a6s.c、gcc/testsuite/gcc.target/riscv/amo/zalasr-cas-ztso-a6s.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix ICEs in atomic/prefetch instructions \[PR129072\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T14:32:51Z
- 作者：LukeZhuang；SHA：5cc4b17816b01d1d33b7d07dd827b4d5a6173238
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/5cc4b17816b01d1d33b7d07dd827b4d5a6173238)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、path:gcc/config/riscv/constraints.md、path:gcc/config/riscv/predicates.md、path:gcc/testsuite/gcc.target/riscv/address-from-fpr.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/constraints.md、gcc/config/riscv/predicates.md、gcc/testsuite/gcc.target/riscv/address-from-fpr.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Match atomic load operands and lengths to the Zalasr mapping

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T14:32:50Z
- 作者：majin2020；SHA：10b8ecf293a5293218ba893fcfcf5f8870120927
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/10b8ecf293a5293218ba893fcfcf5f8870120927)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/constraints.md、path:gcc/config/riscv/riscv-protos.h、path:gcc/config/riscv/riscv.cc、path:gcc/config/riscv/sync-rvwmo.md、path:gcc/config/riscv/sync-ztso.md、path:gcc/testsuite/gcc.target/riscv/amo/zalasr-rvwmo-load-acquire-length.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/constraints.md、gcc/config/riscv/riscv-protos.h、gcc/config/riscv/riscv.cc、gcc/config/riscv/sync-rvwmo.md、gcc/config/riscv/sync-ztso.md、gcc/testsuite/gcc.target/riscv/amo/zalasr-rvwmo-load-acquire-length.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Match atomic store operands to the Zalasr instruction

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T14:32:50Z
- 作者：majin2020；SHA：2b088852acf976c43c0c26db8db670eb0b8e7417
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/2b088852acf976c43c0c26db8db670eb0b8e7417)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:correct、path:gcc/config/riscv/constraints.md、path:gcc/config/riscv/riscv-protos.h、path:gcc/config/riscv/riscv.cc、path:gcc/config/riscv/sync-rvwmo.md、path:gcc/config/riscv/sync-ztso.md、path:gcc/testsuite/gcc.target/riscv/amo/zalasr-sync-release-offset.c、path:gcc/testsuite/gcc.target/riscv/amo/zalasr-without-a.c、path:gcc/testsuite/gcc.target/riscv/amo/zalasr-ztso-release-offset.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/constraints.md、gcc/config/riscv/riscv-protos.h、gcc/config/riscv/riscv.cc、gcc/config/riscv/sync-rvwmo.md、gcc/config/riscv/sync-ztso.md、gcc/testsuite/gcc.target/riscv/amo/zalasr-sync-release-offset.c、gcc/testsuite/gcc.target/riscv/amo/zalasr-without-a.c、gcc/testsuite/gcc.target/riscv/amo/zalasr-ztso-release-offset.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Exclude XTheadMemIdx addresses from scalar atomics \[PR127503\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T14:32:50Z
- 作者：majin2020；SHA：7e7cf425999bf7dd6bf342108b726670a52ff6d7
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/7e7cf425999bf7dd6bf342108b726670a52ff6d7)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/sync-rvwmo.md、path:gcc/config/riscv/sync-ztso.md、path:gcc/testsuite/gcc.target/riscv/amo/atomic-load-offset-rvwmo.c、path:gcc/testsuite/gcc.target/riscv/amo/atomic-load-offset-ztso.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/sync-rvwmo.md、gcc/config/riscv/sync-ztso.md、gcc/testsuite/gcc.target/riscv/amo/atomic-load-offset-rvwmo.c、gcc/testsuite/gcc.target/riscv/amo/atomic-load-offset-ztso.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### linux: Add cachestat

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T13:37:59Z
- 作者：zatrazz；SHA：f4c37d952b9a58463daca7a7a9f18665bb7f68e8
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/f4c37d952b9a58463daca7a7a9f18665bb7f68e8)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、path:sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist
- 涉及文件：NEWS、sysdeps/unix/sysv/linux/Makefile、sysdeps/unix/sysv/linux/Versions、sysdeps/unix/sysv/linux/aarch64/libc.abilist、sysdeps/unix/sysv/linux/alpha/libc.abilist、sysdeps/unix/sysv/linux/arc/libc.abilist、sysdeps/unix/sysv/linux/arm/be/libc.abilist、sysdeps/unix/sysv/linux/arm/le/libc.abilist、sysdeps/unix/sysv/linux/bits/mman\_ext.h、sysdeps/unix/sysv/linux/csky/libc.abilist、sysdeps/unix/sysv/linux/hppa/libc.abilist、sysdeps/unix/sysv/linux/i386/libc.abilist、sysdeps/unix/sysv/linux/loongarch/ilp32/libc.abilist、sysdeps/unix/sysv/linux/loongarch/lp64/libc.abilist、sysdeps/unix/sysv/linux/m68k/coldfire/libc.abilist、sysdeps/unix/sysv/linux/m68k/m680x0/libc.abilist、sysdeps/unix/sysv/linux/microblaze/be/libc.abilist、sysdeps/unix/sysv/linux/microblaze/le/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/fpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n32/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n64/libc.abilist、sysdeps/unix/sysv/linux/or1k/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/fpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/be/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/le/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist、sysdeps/unix/sysv/linux/s390/libc.abilist、sysdeps/unix/sysv/linux/sh/be/libc.abilist、sysdeps/unix/sysv/linux/sh/le/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc32/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc64/libc.abilist、sysdeps/unix/sysv/linux/syscalls.list、sysdeps/unix/sysv/linux/tst-cachestat.c、sysdeps/unix/sysv/linux/x86\_64/64/libc.abilist、sysdeps/unix/sysv/linux/x86\_64/x32/libc.abilist
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### linux: Add listns

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T13:37:57Z
- 作者：zatrazz；SHA：94d68c0e404cffa7046900f3b1bfc99134c9cd18
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/94d68c0e404cffa7046900f3b1bfc99134c9cd18)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、path:sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist
- 涉及文件：NEWS、sysdeps/unix/sysv/linux/Makefile、sysdeps/unix/sysv/linux/Versions、sysdeps/unix/sysv/linux/aarch64/libc.abilist、sysdeps/unix/sysv/linux/alpha/libc.abilist、sysdeps/unix/sysv/linux/arc/libc.abilist、sysdeps/unix/sysv/linux/arm/be/libc.abilist、sysdeps/unix/sysv/linux/arm/le/libc.abilist、sysdeps/unix/sysv/linux/csky/libc.abilist、sysdeps/unix/sysv/linux/hppa/libc.abilist、sysdeps/unix/sysv/linux/i386/libc.abilist、sysdeps/unix/sysv/linux/loongarch/ilp32/libc.abilist、sysdeps/unix/sysv/linux/loongarch/lp64/libc.abilist、sysdeps/unix/sysv/linux/m68k/coldfire/libc.abilist、sysdeps/unix/sysv/linux/m68k/m680x0/libc.abilist、sysdeps/unix/sysv/linux/microblaze/be/libc.abilist、sysdeps/unix/sysv/linux/microblaze/le/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/fpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n32/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n64/libc.abilist、sysdeps/unix/sysv/linux/or1k/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/fpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/be/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/le/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist、sysdeps/unix/sysv/linux/s390/libc.abilist、sysdeps/unix/sysv/linux/sh/be/libc.abilist、sysdeps/unix/sysv/linux/sh/le/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc32/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc64/libc.abilist、sysdeps/unix/sysv/linux/sys/nsfs.h、sysdeps/unix/sysv/linux/syscalls.list、sysdeps/unix/sysv/linux/tst-listns.c、sysdeps/unix/sysv/linux/x86\_64/64/libc.abilist、sysdeps/unix/sysv/linux/x86\_64/x32/libc.abilist
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### linux: Add ioprio\_get and ioprio\_set

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T13:37:55Z
- 作者：zatrazz；SHA：fc2971a494fb5c571b631daf47192efe6428d7fd
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/fc2971a494fb5c571b631daf47192efe6428d7fd)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、path:sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist
- 涉及文件：NEWS、sysdeps/unix/sysv/linux/Makefile、sysdeps/unix/sysv/linux/Versions、sysdeps/unix/sysv/linux/aarch64/libc.abilist、sysdeps/unix/sysv/linux/alpha/libc.abilist、sysdeps/unix/sysv/linux/arc/libc.abilist、sysdeps/unix/sysv/linux/arm/be/libc.abilist、sysdeps/unix/sysv/linux/arm/le/libc.abilist、sysdeps/unix/sysv/linux/csky/libc.abilist、sysdeps/unix/sysv/linux/hppa/libc.abilist、sysdeps/unix/sysv/linux/i386/libc.abilist、sysdeps/unix/sysv/linux/loongarch/ilp32/libc.abilist、sysdeps/unix/sysv/linux/loongarch/lp64/libc.abilist、sysdeps/unix/sysv/linux/m68k/coldfire/libc.abilist、sysdeps/unix/sysv/linux/m68k/m680x0/libc.abilist、sysdeps/unix/sysv/linux/microblaze/be/libc.abilist、sysdeps/unix/sysv/linux/microblaze/le/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/fpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n32/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n64/libc.abilist、sysdeps/unix/sysv/linux/or1k/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/fpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/be/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/le/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist、sysdeps/unix/sysv/linux/s390/libc.abilist、sysdeps/unix/sysv/linux/sh/be/libc.abilist、sysdeps/unix/sysv/linux/sh/le/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc32/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc64/libc.abilist、sysdeps/unix/sysv/linux/sys/ioprio.h、sysdeps/unix/sysv/linux/syscalls.list、sysdeps/unix/sysv/linux/tst-ioprio.c、sysdeps/unix/sysv/linux/x86\_64/64/libc.abilist、sysdeps/unix/sysv/linux/x86\_64/x32/libc.abilist
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### linux: Add memfd\_secret

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T13:37:53Z
- 作者：zatrazz；SHA：0fb02bf38f805fbf711839e4623541a085a915ad
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/0fb02bf38f805fbf711839e4623541a085a915ad)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、path:sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist、token:riscv
- 涉及文件：NEWS、manual/llio.texi、sysdeps/unix/sysv/linux/Makefile、sysdeps/unix/sysv/linux/Versions、sysdeps/unix/sysv/linux/aarch64/libc.abilist、sysdeps/unix/sysv/linux/alpha/libc.abilist、sysdeps/unix/sysv/linux/arc/libc.abilist、sysdeps/unix/sysv/linux/arm/be/libc.abilist、sysdeps/unix/sysv/linux/arm/le/libc.abilist、sysdeps/unix/sysv/linux/bits/mman-shared.h、sysdeps/unix/sysv/linux/csky/libc.abilist、sysdeps/unix/sysv/linux/hppa/libc.abilist、sysdeps/unix/sysv/linux/i386/libc.abilist、sysdeps/unix/sysv/linux/loongarch/ilp32/libc.abilist、sysdeps/unix/sysv/linux/loongarch/lp64/libc.abilist、sysdeps/unix/sysv/linux/m68k/coldfire/libc.abilist、sysdeps/unix/sysv/linux/m68k/m680x0/libc.abilist、sysdeps/unix/sysv/linux/memfd\_secret.c、sysdeps/unix/sysv/linux/microblaze/be/libc.abilist、sysdeps/unix/sysv/linux/microblaze/le/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/fpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n32/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n64/libc.abilist、sysdeps/unix/sysv/linux/or1k/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/fpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/be/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/le/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist、sysdeps/unix/sysv/linux/s390/libc.abilist、sysdeps/unix/sysv/linux/sh/be/libc.abilist、sysdeps/unix/sysv/linux/sh/le/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc32/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc64/libc.abilist、sysdeps/unix/sysv/linux/tst-memfd\_secret.c、sysdeps/unix/sysv/linux/x86\_64/64/libc.abilist、sysdeps/unix/sysv/linux/x86\_64/x32/libc.abilist
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### linux: Add quotactl\_fd

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T13:37:51Z
- 作者：zatrazz；SHA：639377dfda5200f8dc98dffd535a0232d2e3b393
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/639377dfda5200f8dc98dffd535a0232d2e3b393)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、path:sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist
- 涉及文件：NEWS、sysdeps/unix/sysv/linux/Makefile、sysdeps/unix/sysv/linux/Versions、sysdeps/unix/sysv/linux/aarch64/libc.abilist、sysdeps/unix/sysv/linux/alpha/libc.abilist、sysdeps/unix/sysv/linux/arc/libc.abilist、sysdeps/unix/sysv/linux/arm/be/libc.abilist、sysdeps/unix/sysv/linux/arm/le/libc.abilist、sysdeps/unix/sysv/linux/csky/libc.abilist、sysdeps/unix/sysv/linux/hppa/libc.abilist、sysdeps/unix/sysv/linux/i386/libc.abilist、sysdeps/unix/sysv/linux/loongarch/ilp32/libc.abilist、sysdeps/unix/sysv/linux/loongarch/lp64/libc.abilist、sysdeps/unix/sysv/linux/m68k/coldfire/libc.abilist、sysdeps/unix/sysv/linux/m68k/m680x0/libc.abilist、sysdeps/unix/sysv/linux/microblaze/be/libc.abilist、sysdeps/unix/sysv/linux/microblaze/le/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/fpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n32/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n64/libc.abilist、sysdeps/unix/sysv/linux/or1k/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/fpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/be/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/le/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist、sysdeps/unix/sysv/linux/s390/libc.abilist、sysdeps/unix/sysv/linux/sh/be/libc.abilist、sysdeps/unix/sysv/linux/sh/le/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc32/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc64/libc.abilist、sysdeps/unix/sysv/linux/sys/quota.h、sysdeps/unix/sysv/linux/syscalls.list、sysdeps/unix/sysv/linux/tst-quotactl\_fd.c、sysdeps/unix/sysv/linux/x86\_64/64/libc.abilist、sysdeps/unix/sysv/linux/x86\_64/x32/libc.abilist
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### linux: Add file\_getattr and file\_setattr

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T13:37:49Z
- 作者：zatrazz；SHA：f90bc9eb22f7a73632a4aa825ca0732e53886259
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/f90bc9eb22f7a73632a4aa825ca0732e53886259)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、path:sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist
- 涉及文件：NEWS、sysdeps/unix/sysv/linux/Makefile、sysdeps/unix/sysv/linux/Versions、sysdeps/unix/sysv/linux/aarch64/libc.abilist、sysdeps/unix/sysv/linux/alpha/libc.abilist、sysdeps/unix/sysv/linux/arc/libc.abilist、sysdeps/unix/sysv/linux/arm/be/libc.abilist、sysdeps/unix/sysv/linux/arm/le/libc.abilist、sysdeps/unix/sysv/linux/csky/libc.abilist、sysdeps/unix/sysv/linux/hppa/libc.abilist、sysdeps/unix/sysv/linux/i386/libc.abilist、sysdeps/unix/sysv/linux/loongarch/ilp32/libc.abilist、sysdeps/unix/sysv/linux/loongarch/lp64/libc.abilist、sysdeps/unix/sysv/linux/m68k/coldfire/libc.abilist、sysdeps/unix/sysv/linux/m68k/m680x0/libc.abilist、sysdeps/unix/sysv/linux/microblaze/be/libc.abilist、sysdeps/unix/sysv/linux/microblaze/le/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/fpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n32/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n64/libc.abilist、sysdeps/unix/sysv/linux/or1k/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/fpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/be/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/le/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist、sysdeps/unix/sysv/linux/s390/libc.abilist、sysdeps/unix/sysv/linux/sh/be/libc.abilist、sysdeps/unix/sysv/linux/sh/le/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc32/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc64/libc.abilist、sysdeps/unix/sysv/linux/sys/file\_attr.h、sysdeps/unix/sysv/linux/syscalls.list、sysdeps/unix/sysv/linux/tst-file\_attr.c、sysdeps/unix/sysv/linux/x86\_64/64/libc.abilist、sysdeps/unix/sysv/linux/x86\_64/x32/libc.abilist
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### linux: Add setxattrat, getxattrat, listxattrat, and removexattrat

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T13:37:48Z
- 作者：zatrazz；SHA：ff17d07d9415ca6d027ceec737f31ff22f5ad31f
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/ff17d07d9415ca6d027ceec737f31ff22f5ad31f)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、path:sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist
- 涉及文件：NEWS、bits/xattr\_ext.h、misc/Makefile、misc/sys/xattr.h、sysdeps/unix/sysv/linux/Makefile、sysdeps/unix/sysv/linux/Versions、sysdeps/unix/sysv/linux/aarch64/libc.abilist、sysdeps/unix/sysv/linux/alpha/libc.abilist、sysdeps/unix/sysv/linux/arc/libc.abilist、sysdeps/unix/sysv/linux/arm/be/libc.abilist、sysdeps/unix/sysv/linux/arm/le/libc.abilist、sysdeps/unix/sysv/linux/bits/xattr\_ext.h、sysdeps/unix/sysv/linux/csky/libc.abilist、sysdeps/unix/sysv/linux/hppa/libc.abilist、sysdeps/unix/sysv/linux/i386/libc.abilist、sysdeps/unix/sysv/linux/loongarch/ilp32/libc.abilist、sysdeps/unix/sysv/linux/loongarch/lp64/libc.abilist、sysdeps/unix/sysv/linux/m68k/coldfire/libc.abilist、sysdeps/unix/sysv/linux/m68k/m680x0/libc.abilist、sysdeps/unix/sysv/linux/microblaze/be/libc.abilist、sysdeps/unix/sysv/linux/microblaze/le/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/fpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n32/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n64/libc.abilist、sysdeps/unix/sysv/linux/or1k/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/fpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/be/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/le/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist、sysdeps/unix/sysv/linux/s390/libc.abilist、sysdeps/unix/sysv/linux/sh/be/libc.abilist、sysdeps/unix/sysv/linux/sh/le/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc32/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc64/libc.abilist、sysdeps/unix/sysv/linux/syscalls.list、sysdeps/unix/sysv/linux/tst-xattrat.c、sysdeps/unix/sysv/linux/x86\_64/64/libc.abilist、sysdeps/unix/sysv/linux/x86\_64/x32/libc.abilist
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### linux: Add open\_tree\_attr

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T13:37:47Z
- 作者：zatrazz；SHA：aa07c2e33c1e7e55bcbe0d0b390bd1fd0f4b9e8c
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/aa07c2e33c1e7e55bcbe0d0b390bd1fd0f4b9e8c)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、path:sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist
- 涉及文件：NEWS、sysdeps/unix/sysv/linux/Versions、sysdeps/unix/sysv/linux/aarch64/libc.abilist、sysdeps/unix/sysv/linux/alpha/libc.abilist、sysdeps/unix/sysv/linux/arc/libc.abilist、sysdeps/unix/sysv/linux/arm/be/libc.abilist、sysdeps/unix/sysv/linux/arm/le/libc.abilist、sysdeps/unix/sysv/linux/csky/libc.abilist、sysdeps/unix/sysv/linux/hppa/libc.abilist、sysdeps/unix/sysv/linux/i386/libc.abilist、sysdeps/unix/sysv/linux/loongarch/ilp32/libc.abilist、sysdeps/unix/sysv/linux/loongarch/lp64/libc.abilist、sysdeps/unix/sysv/linux/m68k/coldfire/libc.abilist、sysdeps/unix/sysv/linux/m68k/m680x0/libc.abilist、sysdeps/unix/sysv/linux/microblaze/be/libc.abilist、sysdeps/unix/sysv/linux/microblaze/le/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/fpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n32/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n64/libc.abilist、sysdeps/unix/sysv/linux/or1k/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/fpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/be/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/le/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist、sysdeps/unix/sysv/linux/s390/libc.abilist、sysdeps/unix/sysv/linux/sh/be/libc.abilist、sysdeps/unix/sysv/linux/sh/le/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc32/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc64/libc.abilist、sysdeps/unix/sysv/linux/sys/mount.h、sysdeps/unix/sysv/linux/syscalls.list、sysdeps/unix/sysv/linux/tst-mount.c、sysdeps/unix/sysv/linux/x86\_64/64/libc.abilist、sysdeps/unix/sysv/linux/x86\_64/x32/libc.abilist
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### linux: Add fchroot

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T13:37:46Z
- 作者：zatrazz；SHA：35780907260dd4a9d88621a518b413b506a993c5
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/35780907260dd4a9d88621a518b413b506a993c5)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、path:sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist
- 涉及文件：NEWS、sysdeps/unix/sysv/linux/Makefile、sysdeps/unix/sysv/linux/Versions、sysdeps/unix/sysv/linux/aarch64/libc.abilist、sysdeps/unix/sysv/linux/alpha/libc.abilist、sysdeps/unix/sysv/linux/arc/libc.abilist、sysdeps/unix/sysv/linux/arm/be/libc.abilist、sysdeps/unix/sysv/linux/arm/le/libc.abilist、sysdeps/unix/sysv/linux/bits/unistd\_ext.h、sysdeps/unix/sysv/linux/csky/libc.abilist、sysdeps/unix/sysv/linux/hppa/libc.abilist、sysdeps/unix/sysv/linux/i386/libc.abilist、sysdeps/unix/sysv/linux/loongarch/ilp32/libc.abilist、sysdeps/unix/sysv/linux/loongarch/lp64/libc.abilist、sysdeps/unix/sysv/linux/m68k/coldfire/libc.abilist、sysdeps/unix/sysv/linux/m68k/m680x0/libc.abilist、sysdeps/unix/sysv/linux/microblaze/be/libc.abilist、sysdeps/unix/sysv/linux/microblaze/le/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/fpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n32/libc.abilist、sysdeps/unix/sysv/linux/mips/mips64/n64/libc.abilist、sysdeps/unix/sysv/linux/or1k/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/fpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc32/nofpu/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/be/libc.abilist、sysdeps/unix/sysv/linux/powerpc/powerpc64/le/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv32/libc.abilist、sysdeps/unix/sysv/linux/riscv/rv64/libc.abilist、sysdeps/unix/sysv/linux/s390/libc.abilist、sysdeps/unix/sysv/linux/sh/be/libc.abilist、sysdeps/unix/sysv/linux/sh/le/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc32/libc.abilist、sysdeps/unix/sysv/linux/sparc/sparc64/libc.abilist、sysdeps/unix/sysv/linux/syscalls.list、sysdeps/unix/sysv/linux/tst-fchroot.c、sysdeps/unix/sysv/linux/x86\_64/64/libc.abilist、sysdeps/unix/sysv/linux/x86\_64/x32/libc.abilist
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### Update syscall lists for Linux 7.3

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T13:30:31Z
- 作者：zatrazz；SHA：99e379bd22f1f0f235a794cee7458047af4e8393
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/99e379bd22f1f0f235a794cee7458047af4e8393)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/unix/sysv/linux/riscv/rv32/arch-syscall.h、path:sysdeps/unix/sysv/linux/riscv/rv64/arch-syscall.h
- 涉及文件：sysdeps/unix/sysv/linux/aarch64/arch-syscall.h、sysdeps/unix/sysv/linux/alpha/arch-syscall.h、sysdeps/unix/sysv/linux/arc/arch-syscall.h、sysdeps/unix/sysv/linux/arm/arch-syscall.h、sysdeps/unix/sysv/linux/csky/arch-syscall.h、sysdeps/unix/sysv/linux/hppa/arch-syscall.h、sysdeps/unix/sysv/linux/i386/arch-syscall.h、sysdeps/unix/sysv/linux/loongarch/ilp32/arch-syscall.h、sysdeps/unix/sysv/linux/loongarch/lp64/arch-syscall.h、sysdeps/unix/sysv/linux/m68k/arch-syscall.h、sysdeps/unix/sysv/linux/microblaze/arch-syscall.h、sysdeps/unix/sysv/linux/mips/mips32/arch-syscall.h、sysdeps/unix/sysv/linux/mips/mips64/n32/arch-syscall.h、sysdeps/unix/sysv/linux/mips/mips64/n64/arch-syscall.h、sysdeps/unix/sysv/linux/or1k/arch-syscall.h、sysdeps/unix/sysv/linux/powerpc/powerpc32/arch-syscall.h、sysdeps/unix/sysv/linux/powerpc/powerpc64/arch-syscall.h、sysdeps/unix/sysv/linux/riscv/rv32/arch-syscall.h、sysdeps/unix/sysv/linux/riscv/rv64/arch-syscall.h、sysdeps/unix/sysv/linux/s390/arch-syscall.h、sysdeps/unix/sysv/linux/sh/arch-syscall.h、sysdeps/unix/sysv/linux/sparc/sparc32/arch-syscall.h、sysdeps/unix/sysv/linux/sparc/sparc64/arch-syscall.h、sysdeps/unix/sysv/linux/syscall-names.list、sysdeps/unix/sysv/linux/x86\_64/64/arch-syscall.h、sysdeps/unix/sysv/linux/x86\_64/x32/arch-syscall.h
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Clear MASK\_STRICT\_ALIGN when it is not given

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T07:12:48Z
- 作者：kito-cheng；SHA：cd2e2842e36b53158acadb00c72bfaefd5d705cb
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/cd2e2842e36b53158acadb00c72bfaefd5d705cb)
- 规则判断：medium / compiler-option；打包候选：是，待人工评估
- 命中规则：keyword:compiler-option:options、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/strict-align-attr-1.c、path:gcc/testsuite/gcc.target/riscv/strict-align-attr-2.c、path:gcc/testsuite/gcc.target/riscv/strict-align-pragma-1.c、path:gcc/testsuite/gcc.target/riscv/strict-align-pragma-2.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/strict-align-attr-1.c、gcc/testsuite/gcc.target/riscv/strict-align-attr-2.c、gcc/testsuite/gcc.target/riscv/strict-align-pragma-1.c、gcc/testsuite/gcc.target/riscv/strict-align-pragma-2.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 编译选项相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix ICEs in conv-dynamic.

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-03T08:52:57Z
- 作者：Robin Dapp；SHA：3803fd74714d9220c1399a3d9107c10757ae6f61
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/3803fd74714d9220c1399a3d9107c10757ae6f61)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-vector-costs.cc、path:gcc/config/riscv/riscv-vector-costs.h、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/dyn-lmul-conv-4.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-vector-costs.cc、gcc/config/riscv/riscv-vector-costs.h、gcc/testsuite/gcc.target/riscv/rvv/autovec/dyn-lmul-conv-4.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Cost unaligned vector access similar to aligned.

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-03T08:52:57Z
- 作者：Robin Dapp；SHA：b0f95c446b084af0e2fdb94d7c84dea5e0b2f57d
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/b0f95c446b084af0e2fdb94d7c84dea5e0b2f57d)
- 规则判断：medium / vector-crypto-hypervisor；打包候选：是，待人工评估
- 命中规则：keyword:vector-crypto-hypervisor:vector、keyword:vector-crypto-hypervisor:vectorization、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/align-3.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/align-4.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/rvv/autovec/align-3.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/align-4.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 向量、密码学或虚拟化相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Set alignment for VLS modes. \[PR127597\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-03T08:52:57Z
- 作者：Robin Dapp；SHA：feecc8d1aa45b9c268a1a21a86437e5a9d8750b8
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/feecc8d1aa45b9c268a1a21a86437e5a9d8750b8)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fixes、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-modes.def、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-1.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-2.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-3.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-4.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-5.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-6.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-7.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-8.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-modes.def、gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-1.c、gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-2.c、gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-3.c、gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-4.c、gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-5.c、gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-6.c、gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-7.c、gcc/testsuite/gcc.target/riscv/rvv/base/pr127597-8.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix sm4ed/sm4ks fallback macros

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-03T02:57:23Z
- 作者：majin2020；SHA：188ea54c81bd4616cbf29fe695b7a4565775b9a1
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/188ea54c81bd4616cbf29fe695b7a4565775b9a1)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、keyword:vector-crypto-hypervisor:crypto、path:gcc/config/riscv/riscv\_crypto.h、path:gcc/testsuite/gcc.target/riscv/scalar\_crypto\_intrinsic-sm4-expr.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv\_crypto.h、gcc/testsuite/gcc.target/riscv/scalar\_crypto\_intrinsic-sm4-expr.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Allow legal register overlap for vwsll.vv and vwsll.vi

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-03T00:37:00Z
- 作者：Incarnation-p-lee；SHA：ea964eff8b9419d187bdebbceae3dfb86d1f53c4
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/ea964eff8b9419d187bdebbceae3dfb86d1f53c4)
- 规则判断：medium / vector-crypto-hypervisor；打包候选：是，待人工评估
- 命中规则：keyword:vector-crypto-hypervisor:crypto、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/vector-crypto.md、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/vector-crypto.md
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 向量、密码学或虚拟化相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Split the xiangshan automaton

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-02T08:42:25Z
- 作者：kito-cheng；SHA：4f7a67626e349627d454453e5544f37f5644c498
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/4f7a67626e349627d454453e5544f37f5644c498)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/xiangshan.md、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/xiangshan.md
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Split the tt\_ascalon\_d8 automaton

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-02T08:42:24Z
- 作者：kito-cheng；SHA：4486924e9444ac3830c04cbacd7c3605b353dfcb
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/4486924e9444ac3830c04cbacd7c3605b353dfcb)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/tt-ascalon-d8.md、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/tt-ascalon-d8.md
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix LMUL and live-reg estimation for unrolled loops

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-02T01:17:57Z
- 作者：ZhongyaoChen；SHA：f6a3d8dc9c8467dc7b7a9f41687372a880892707
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/f6a3d8dc9c8467dc7b7a9f41687372a880892707)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-vector-costs.cc、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/dyn-lmul-conv-unroll-1.c、token:risc-v、token:riscv、token:rv64
- 涉及文件：gcc/config/riscv/riscv-vector-costs.cc、gcc/testsuite/gcc.target/riscv/rvv/autovec/dyn-lmul-conv-unroll-1.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: GCC fails to process &lt;riscv\_vector.h&gt; when targeting the valid zve32f\_zvl256b ISA combination in C++. \[PR126803\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-01T20:07:21Z
- 作者：MilanTripkovic02；SHA：6e129b4b4b832aea462fffba41a8c138c16d11dc
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/6e129b4b4b832aea462fffba41a8c138c16d11dc)
- 规则判断：medium / vector-crypto-hypervisor；打包候选：是，待人工评估
- 命中规则：keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/g++.target/riscv/pr126803.C、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv.cc、gcc/testsuite/g++.target/riscv/pr126803.C
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 向量、密码学或虚拟化相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Coalesce elements for vector permutations

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-01T09:22:36Z
- 作者：garthlei；SHA：9231b4a7a8c47ba3b4e73e2eafd14bf89cd6ef9d
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/9231b4a7a8c47ba3b4e73e2eafd14bf89cd6ef9d)
- 规则判断：medium / vector-crypto-hypervisor；打包候选：是，待人工评估
- 命中规则：keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-v.cc、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/pr126550-2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-interleave-evenodd-2x-run.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-interleave-evenodd-2x-xxtvarith-run.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-interleave-evenodd-2x-xxtvarith.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-interleave-evenodd-2x.c、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/config/riscv/riscv-v.cc、gcc/testsuite/gcc.target/riscv/rvv/autovec/pr126550-2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-interleave-evenodd-2x-run.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-interleave-evenodd-2x-xxtvarith-run.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-interleave-evenodd-2x-xxtvarith.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-interleave-evenodd-2x.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 向量、密码学或虚拟化相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Honor the memcpy threshold for by-pieces copies \[PR129059\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-01T02:55:08Z
- 作者：majin2020；SHA：41f0f5e148fd9bd97ee49ca3e82fbd635b3acfa2
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/41f0f5e148fd9bd97ee49ca3e82fbd635b3acfa2)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/cpymem-pieces-threshold.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/cpymem-small-threshold-strict.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/cpymem-pieces-threshold.c、gcc/testsuite/gcc.target/riscv/rvv/base/cpymem-small-threshold-strict.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### riscv: Avoid zero VL on RVV memset exit

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-30T22:34:43Z
- 作者：majin2020；SHA：170d89669fcad33c384424df0432ab926bf963cd
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/170d89669fcad33c384424df0432ab926bf963cd)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:sysdeps/riscv/rvv/memset.S、token:riscv
- 涉及文件：sysdeps/riscv/rvv/memset.S
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### vect: Pass ninputs to perm costing.

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-30T15:25:30Z
- 作者：Robin Dapp；SHA：cfc814d74d0ea194ffb035061e029c2796f18876
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/cfc814d74d0ea194ffb035061e029c2796f18876)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:bug、keyword:bugfix:fix、token:riscv
- 涉及文件：gcc/tree-vect-slp.cc、gcc/tree-vect-stmts.cc、gcc/tree-vectorizer.h
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Compute shift factor for poly\_int synthesis \[PR129054\].

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-30T15:22:33Z
- 作者：Robin Dapp；SHA：4e244f93dbc479830e4293a68220f9a2ccc203ac
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/4e244f93dbc479830e4293a68220f9a2ccc203ac)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv.cc、path:gcc/config/riscv/riscv.h、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/pr129054.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv.cc、gcc/config/riscv/riscv.h、gcc/testsuite/gcc.target/riscv/rvv/autovec/pr129054.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### stdlib: Avoid abort PLT with clang

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-30T13:32:06Z
- 作者：zatrazz；SHA：eb01c272c8d7c681367e00ac47465bafe4ff07e8
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/eb01c272c8d7c681367e00ac47465bafe4ff07e8)
- 规则判断：medium / other；打包候选：否
- 命中规则：token:rv64
- 涉及文件：sysdeps/generic/symbol-hacks.h
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。


## 低优先级

### center titles in GNAT comments

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-05T05:00:40Z
- 作者：Alexandre Oliva；SHA：5f03ff5c7dd3a150e01cf64cd710fdb02b70616d
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/5f03ff5c7dd3a150e01cf64cd710fdb02b70616d)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:comments、path:gcc/ada/libgnarl/s-linux\_\_riscv.ads、path:gcc/ada/libgnat/system-linux-riscv.ads、token:riscv
- 涉及文件：contrib/gnat-recenter-boilerplate、gcc/ada/cstreams.c、gcc/ada/gcc-interface/cuintp.cc、gcc/ada/gcc-interface/system.ads、gcc/ada/libgnarl/a-dynpri.adb、gcc/ada/libgnarl/a-interr.ads、gcc/ada/libgnarl/a-intnam\_\_dummy.ads、gcc/ada/libgnarl/a-intnam\_\_rtems.ads、gcc/ada/libgnarl/a-intnam\_\_vxworks.ads、gcc/ada/libgnarl/a-retide.adb、gcc/ada/libgnarl/a-retide.ads、gcc/ada/libgnarl/a-tasatt.adb、gcc/ada/libgnarl/a-taside.adb、gcc/ada/libgnarl/s-inmaop\_\_hwint.adb、gcc/ada/libgnarl/s-inmaop\_\_posix.adb、gcc/ada/libgnarl/s-interr\_\_dummy.adb、gcc/ada/libgnarl/s-linux.ads、gcc/ada/libgnarl/s-linux\_\_alpha.ads、gcc/ada/libgnarl/s-linux\_\_hppa.ads、gcc/ada/libgnarl/s-linux\_\_loongarch.ads、gcc/ada/libgnarl/s-linux\_\_mips.ads、gcc/ada/libgnarl/s-linux\_\_riscv.ads、gcc/ada/libgnarl/s-linux\_\_sparc.ads、gcc/ada/libgnarl/s-osinte\_\_cheribsd.ads、gcc/ada/libgnarl/s-osinte\_\_dragonfly.adb、gcc/ada/libgnarl/s-osinte\_\_dragonfly.ads、gcc/ada/libgnarl/s-osinte\_\_freebsd.adb、gcc/ada/libgnarl/s-osinte\_\_freebsd.ads、gcc/ada/libgnarl/s-osinte\_\_gnu.ads、gcc/ada/libgnarl/s-osinte\_\_kfreebsd-gnu.ads、gcc/ada/libgnarl/s-osinte\_\_rtems.adb、gcc/ada/libgnarl/s-osinte\_\_rtems.ads、gcc/ada/libgnarl/s-osinte\_\_vxworks.adb、gcc/ada/libgnarl/s-osinte\_\_vxworks.ads、gcc/ada/libgnarl/s-qnx.ads、gcc/ada/libgnarl/s-taprop.ads、gcc/ada/libgnarl/s-taprop\_\_linux.adb、gcc/ada/libgnarl/s-taprop\_\_vxworks.adb、gcc/ada/libgnarl/s-tasdeb.adb、gcc/ada/libgnarl/s-tasdeb.ads、gcc/ada/libgnarl/s-taskin.ads、gcc/ada/libgnarl/s-taspri\_\_solaris.ads、gcc/ada/libgnarl/s-taspri\_\_vxworks.ads、gcc/ada/libgnarl/s-tasque.adb、gcc/ada/libgnarl/s-tasren.adb、gcc/ada/libgnarl/s-tasuti.ads、gcc/ada/libgnarl/s-tpoben.adb、gcc/ada/libgnarl/s-tpoben.ads、gcc/ada/libgnarl/s-tposen.adb、gcc/ada/libgnarl/s-vxwext.adb、gcc/ada/libgnarl/s-vxwext.ads、gcc/ada/libgnarl/s-vxwext\_\_kernel-smp.adb、gcc/ada/libgnarl/s-vxwext\_\_kernel.adb、gcc/ada/libgnarl/s-vxwext\_\_kernel.ads、gcc/ada/libgnarl/s-vxwext\_\_rtp-smp.adb、gcc/ada/libgnarl/s-vxwext\_\_rtp.adb、gcc/ada/libgnarl/s-vxwext\_\_rtp.ads、gcc/ada/libgnarl/s-vxwork\_\_aarch64.ads、gcc/ada/libgnarl/s-vxwork\_\_arm.ads、gcc/ada/libgnarl/s-vxwork\_\_ppc.ads、gcc/ada/libgnarl/s-vxwork\_\_x86.ads、gcc/ada/libgnat/a-diocst.adb、gcc/ada/libgnat/a-siocst.adb、gcc/ada/libgnat/a-stunau.adb、gcc/ada/libgnat/a-stunau.ads、gcc/ada/libgnat/a-stunau\_\_shared.adb、gcc/ada/libgnat/a-swunau.adb、gcc/ada/libgnat/a-swunau.ads、gcc/ada/libgnat/a-swunau\_\_shared.adb、gcc/ada/libgnat/a-szunau.adb、gcc/ada/libgnat/a-szunau.ads、gcc/ada/libgnat/a-szunau\_\_shared.adb、gcc/ada/libgnat/a-tiflau.adb、gcc/ada/libgnat/a-wtcstr.adb、gcc/ada/libgnat/a-wtedit.adb、gcc/ada/libgnat/a-wtflau.adb、gcc/ada/libgnat/a-ztcstr.adb、gcc/ada/libgnat/a-ztedit.adb、gcc/ada/libgnat/a-ztflau.adb、gcc/ada/libgnat/g-binenv.adb、gcc/ada/libgnat/g-binenv.ads、gcc/ada/libgnat/i-vxwork.ads、gcc/ada/libgnat/i-vxwork\_\_x86.ads、gcc/ada/libgnat/s-assert.adb、gcc/ada/libgnat/s-assert.ads、gcc/ada/libgnat/s-carsi8.adb、gcc/ada/libgnat/s-carsi8.ads、gcc/ada/libgnat/s-carun8.adb、gcc/ada/libgnat/s-carun8.ads、gcc/ada/libgnat/s-casi128.adb、gcc/ada/libgnat/s-casi128.ads、gcc/ada/libgnat/s-casi16.adb、gcc/ada/libgnat/s-casi16.ads、gcc/ada/libgnat/s-casi32.adb、gcc/ada/libgnat/s-casi32.ads、gcc/ada/libgnat/s-casi64.adb、gcc/ada/libgnat/s-casi64.ads、gcc/ada/libgnat/s-caun128.adb、gcc/ada/libgnat/s-caun128.ads、gcc/ada/libgnat/s-caun16.adb、gcc/ada/libgnat/s-caun16.ads、gcc/ada/libgnat/s-caun32.adb、gcc/ada/libgnat/s-caun32.ads、gcc/ada/libgnat/s-caun64.adb、gcc/ada/libgnat/s-caun64.ads、gcc/ada/libgnat/s-crtl.adb、gcc/ada/libgnat/s-crtl.ads、gcc/ada/libgnat/s-crtl\_\_mingw.adb、gcc/ada/libgnat/s-imager.adb、gcc/ada/libgnat/s-imgrea.adb、gcc/ada/libgnat/s-scaval.adb、gcc/ada/libgnat/s-scaval.ads、gcc/ada/libgnat/s-scaval\_\_128.adb、gcc/ada/libgnat/s-scaval\_\_128.ads、gcc/ada/libgnat/s-stausa.adb、gcc/ada/libgnat/s-stausa.ads、gcc/ada/libgnat/s-strcom.adb、gcc/ada/libgnat/s-strcom.ads、gcc/ada/libgnat/s-unstyp.ads、gcc/ada/libgnat/s-vercon.adb、gcc/ada/libgnat/s-vercon.ads、gcc/ada/libgnat/s-win32.ads、gcc/ada/libgnat/s-winext.ads、gcc/ada/libgnat/system-aix.ads、gcc/ada/libgnat/system-darwin-arm.ads、gcc/ada/libgnat/system-darwin-ppc.ads、gcc/ada/libgnat/system-darwin-x86.ads、gcc/ada/libgnat/system-djgpp.ads、gcc/ada/libgnat/system-dragonfly-x86\_64.ads、gcc/ada/libgnat/system-freebsd.ads、gcc/ada/libgnat/system-gnu.ads、gcc/ada/libgnat/system-hpux-ia64.ads、gcc/ada/libgnat/system-hpux.ads、gcc/ada/libgnat/system-linux-alpha.ads、gcc/ada/libgnat/system-linux-arm.ads、gcc/ada/libgnat/system-linux-hppa.ads、gcc/ada/libgnat/system-linux-ia64.ads、gcc/ada/libgnat/system-linux-loongarch.ads、gcc/ada/libgnat/system-linux-m68k.ads、gcc/ada/libgnat/system-linux-mips.ads、gcc/ada/libgnat/system-linux-ppc.ads、gcc/ada/libgnat/system-linux-riscv.ads、gcc/ada/libgnat/system-linux-s390.ads、gcc/ada/libgnat/system-linux-sh4.ads、gcc/ada/libgnat/system-linux-sparc.ads、gcc/ada/libgnat/system-linux-x86.ads、gcc/ada/libgnat/system-lynxos178-ppc.ads、gcc/ada/libgnat/system-lynxos178-x86.ads、gcc/ada/libgnat/system-mingw.ads、gcc/ada/libgnat/system-qnx-arm.ads、gcc/ada/libgnat/system-rtems.ads、gcc/ada/libgnat/system-solaris-sparc.ads、gcc/ada/libgnat/system-solaris-x86.ads、gcc/ada/libgnat/system-vxworks-ppc-kernel.ads、gcc/ada/libgnat/system-vxworks-ppc-rtp-smp.ads、gcc/ada/libgnat/system-vxworks-ppc-rtp.ads、gcc/ada/libgnat/system-vxworks7-aarch64-rtp-smp.ads、gcc/ada/libgnat/system-vxworks7-aarch64.ads、gcc/ada/libgnat/system-vxworks7-arm-rtp-smp.ads、gcc/ada/libgnat/system-vxworks7-arm.ads、gcc/ada/libgnat/system-vxworks7-ppc-kernel.ads、gcc/ada/libgnat/system-vxworks7-ppc-rtp-smp.ads、gcc/ada/libgnat/system-vxworks7-ppc64-kernel.ads、gcc/ada/libgnat/system-vxworks7-ppc64-rtp-smp.ads、gcc/ada/libgnat/system-vxworks7-x86-kernel.ads、gcc/ada/libgnat/system-vxworks7-x86-rtp-smp.ads、gcc/ada/libgnat/system-vxworks7-x86\_64-kernel.ads、gcc/ada/libgnat/system-vxworks7-x86\_64-rtp-smp.ads、gcc/ada/targparm.adb、gcc/ada/targparm.ads
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### recenter gnat comments - stricter

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-05T05:00:32Z
- 作者：Alexandre Oliva；SHA：7631e3d1eb5561ca766af90653903c6a9496ed88
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/7631e3d1eb5561ca766af90653903c6a9496ed88)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:comments、path:gcc/ada/libgnarl/s-linux\_\_riscv.ads、path:gcc/ada/libgnat/system-linux-riscv.ads、token:riscv
- 涉及文件：contrib/gnat-recenter-boilerplate、gcc/ada/accessibility.adb、gcc/ada/accessibility.ads、gcc/ada/ada\_get\_targ.adb、gcc/ada/adabkend.ads、gcc/ada/adaint.c、gcc/ada/adaint.h、gcc/ada/ali-util.adb、gcc/ada/ali-util.ads、gcc/ada/ali.adb、gcc/ada/ali.ads、gcc/ada/alloc.ads、gcc/ada/aspects.adb、gcc/ada/aspects.ads、gcc/ada/atree.adb、gcc/ada/atree.ads、gcc/ada/atree.h、gcc/ada/back\_end.adb、gcc/ada/back\_end.ads、gcc/ada/backend\_utils.adb、gcc/ada/backend\_utils.ads、gcc/ada/bcheck.adb、gcc/ada/bcheck.ads、gcc/ada/binde.adb、gcc/ada/binde.ads、gcc/ada/binderr.adb、gcc/ada/binderr.ads、gcc/ada/bindgen.adb、gcc/ada/bindgen.ads、gcc/ada/bindo-augmentors.adb、gcc/ada/bindo-augmentors.ads、gcc/ada/bindo-builders.adb、gcc/ada/bindo-builders.ads、gcc/ada/bindo-diagnostics.adb、gcc/ada/bindo-diagnostics.ads、gcc/ada/bindo-elaborators.adb、gcc/ada/bindo-elaborators.ads、gcc/ada/bindo-validators.adb、gcc/ada/bindo-validators.ads、gcc/ada/bindusg.adb、gcc/ada/bindusg.ads、gcc/ada/butil.adb、gcc/ada/butil.ads、gcc/ada/casing.adb、gcc/ada/casing.ads、gcc/ada/checks.adb、gcc/ada/checks.ads、gcc/ada/cio.c、gcc/ada/clean.adb、gcc/ada/clean.ads、gcc/ada/comperr.adb、gcc/ada/comperr.ads、gcc/ada/contracts.adb、gcc/ada/contracts.ads、gcc/ada/csets.adb、gcc/ada/csets.ads、gcc/ada/cstand.adb、gcc/ada/cstand.ads、gcc/ada/cstreams.c、gcc/ada/debug.adb、gcc/ada/debug.ads、gcc/ada/debug\_a.adb、gcc/ada/debug\_a.ads、gcc/ada/einfo-utils.adb、gcc/ada/einfo-utils.ads、gcc/ada/einfo.adb、gcc/ada/einfo.ads、gcc/ada/elists.adb、gcc/ada/elists.ads、gcc/ada/env.h、gcc/ada/err\_vars.ads、gcc/ada/errid-diagnostic\_repository.ads、gcc/ada/errid-restriction\_repository.ads、gcc/ada/errid-switch\_repository.adb、gcc/ada/errid-switch\_repository.ads、gcc/ada/errid.adb、gcc/ada/errid.ads、gcc/ada/errout.adb、gcc/ada/errout.ads、gcc/ada/erroutc-pretty\_emitter.adb、gcc/ada/erroutc-pretty\_emitter.ads、gcc/ada/erroutc-sarif\_emitter.adb、gcc/ada/erroutc-sarif\_emitter.ads、gcc/ada/erroutc.adb、gcc/ada/erroutc.ads、gcc/ada/errutil.adb、gcc/ada/errutil.ads、gcc/ada/eval\_fat.adb、gcc/ada/eval\_fat.ads、gcc/ada/exit.c、gcc/ada/exp\_aggr.adb、gcc/ada/exp\_aggr.ads、gcc/ada/exp\_atag.adb、gcc/ada/exp\_atag.ads、gcc/ada/exp\_attr.adb、gcc/ada/exp\_attr.ads、gcc/ada/exp\_cg.adb、gcc/ada/exp\_ch10.ads、gcc/ada/exp\_ch11.adb、gcc/ada/exp\_ch11.ads、gcc/ada/exp\_ch12.adb、gcc/ada/exp\_ch12.ads、gcc/ada/exp\_ch13.adb、gcc/ada/exp\_ch13.ads、gcc/ada/exp\_ch2.adb、gcc/ada/exp\_ch2.ads、gcc/ada/exp\_ch3.adb、gcc/ada/exp\_ch3.ads、gcc/ada/exp\_ch4.adb、gcc/ada/exp\_ch4.ads、gcc/ada/exp\_ch5.adb、gcc/ada/exp\_ch5.ads、gcc/ada/exp\_ch6.adb、gcc/ada/exp\_ch6.ads、gcc/ada/exp\_ch7.adb、gcc/ada/exp\_ch7.ads、gcc/ada/exp\_ch8.adb、gcc/ada/exp\_ch8.ads、gcc/ada/exp\_ch9.adb、gcc/ada/exp\_ch9.ads、gcc/ada/exp\_code.adb、gcc/ada/exp\_code.ads、gcc/ada/exp\_dbug.adb、gcc/ada/exp\_dbug.ads、gcc/ada/exp\_disp.adb、gcc/ada/exp\_disp.ads、gcc/ada/exp\_dist.adb、gcc/ada/exp\_dist.ads、gcc/ada/exp\_fixd.adb、gcc/ada/exp\_fixd.ads、gcc/ada/exp\_imgv.adb、gcc/ada/exp\_imgv.ads、gcc/ada/exp\_intr.adb、gcc/ada/exp\_intr.ads、gcc/ada/exp\_pakd.adb、gcc/ada/exp\_pakd.ads、gcc/ada/exp\_prag.adb、gcc/ada/exp\_prag.ads、gcc/ada/exp\_sel.adb、gcc/ada/exp\_sel.ads、gcc/ada/exp\_smem.adb、gcc/ada/exp\_smem.ads、gcc/ada/exp\_spark.adb、gcc/ada/exp\_spark.ads、gcc/ada/exp\_strm.adb、gcc/ada/exp\_strm.ads、gcc/ada/exp\_tss.adb、gcc/ada/exp\_tss.ads、gcc/ada/exp\_unst.adb、gcc/ada/exp\_unst.ads、gcc/ada/exp\_util.adb、gcc/ada/exp\_util.ads、gcc/ada/expander.adb、gcc/ada/expander.ads、gcc/ada/fe.h、gcc/ada/final.c、gcc/ada/fmap.adb、gcc/ada/fmap.ads、gcc/ada/fname-sf.adb、gcc/ada/fname-sf.ads、gcc/ada/fname-uf.adb、gcc/ada/fname-uf.ads、gcc/ada/fname.adb、gcc/ada/fname.ads、gcc/ada/freeze.adb、gcc/ada/freeze.ads、gcc/ada/frontend.adb、gcc/ada/frontend.ads、gcc/ada/gcc-interface/ada-tree.h、gcc/ada/gcc-interface/ada.h、gcc/ada/gcc-interface/cuintp.cc、gcc/ada/gcc-interface/decl.cc、gcc/ada/gcc-interface/gigi.h、gcc/ada/gcc-interface/lang-specs.h、gcc/ada/gcc-interface/misc.cc、gcc/ada/gcc-interface/system.ads、gcc/ada/gcc-interface/targtyps.cc、gcc/ada/gcc-interface/trans.cc、gcc/ada/gcc-interface/utils.cc、gcc/ada/gcc-interface/utils2.cc、gcc/ada/gen\_il-fields.ads、gcc/ada/gen\_il-gen-gen\_entities.adb、gcc/ada/gen\_il-gen-gen\_nodes.adb、gcc/ada/gen\_il-gen.adb、gcc/ada/gen\_il-gen.ads、gcc/ada/gen\_il-internals.adb、gcc/ada/gen\_il-internals.ads、gcc/ada/gen\_il-main.adb、gcc/ada/gen\_il-types.ads、gcc/ada/gen\_il.adb、gcc/ada/gen\_il.ads、gcc/ada/generate\_minimal\_reproducer.adb、gcc/ada/get\_scos.adb、gcc/ada/get\_scos.ads、gcc/ada/get\_targ.adb、gcc/ada/get\_targ.ads、gcc/ada/ghost.adb、gcc/ada/ghost.ads、gcc/ada/gnat1drv.adb、gcc/ada/gnat1drv.ads、gcc/ada/gnat\_cuda.adb、gcc/ada/gnat\_cuda.ads、gcc/ada/gnatbind.adb、gcc/ada/gnatbind.ads、gcc/ada/gnatchop.adb、gcc/ada/gnatclean.adb、gcc/ada/gnatcmd.adb、gcc/ada/gnatcmd.ads、gcc/ada/gnatdll.adb、gcc/ada/gnatkr.adb、gcc/ada/gnatkr.ads、gcc/ada/gnatlink.adb、gcc/ada/gnatlink.ads、gcc/ada/gnatls.adb、gcc/ada/gnatls.ads、gcc/ada/gnatmake.ads、gcc/ada/gnatname.adb、gcc/ada/gnatname.ads、gcc/ada/gnatprep.adb、gcc/ada/gnatprep.ads、gcc/ada/gnatvsn.adb、gcc/ada/gnatvsn.ads、gcc/ada/gprep.adb、gcc/ada/gprep.ads、gcc/ada/hostparm.ads、gcc/ada/impunit.ads、gcc/ada/indepsw-aix.adb、gcc/ada/indepsw-gnu.adb、gcc/ada/indepsw.adb、gcc/ada/indepsw.ads、gcc/ada/init.c、gcc/ada/initialize.c、gcc/ada/inline.adb、gcc/ada/inline.ads、gcc/ada/itypes.adb、gcc/ada/itypes.ads、gcc/ada/json\_utils.adb、gcc/ada/json\_utils.ads、gcc/ada/krunch.adb、gcc/ada/krunch.ads、gcc/ada/layout.adb、gcc/ada/layout.ads、gcc/ada/lib-list.adb、gcc/ada/lib-load.adb、gcc/ada/lib-load.ads、gcc/ada/lib-sort.adb、gcc/ada/lib-util.adb、gcc/ada/lib-util.ads、gcc/ada/lib-writ.adb、gcc/ada/lib-writ.ads、gcc/ada/lib-xref-spark\_specific.adb、gcc/ada/lib-xref.adb、gcc/ada/lib-xref.ads、gcc/ada/lib.adb、gcc/ada/lib.ads、gcc/ada/libgnarl/a-astaco.adb、gcc/ada/libgnarl/a-dispat.adb、gcc/ada/libgnarl/a-dispat.ads、gcc/ada/libgnarl/a-dynpri.adb、gcc/ada/libgnarl/a-etgrbu.ads、gcc/ada/libgnarl/a-exetim\_\_default.ads、gcc/ada/libgnarl/a-exetim\_\_mingw.ads、gcc/ada/libgnarl/a-extiin.ads、gcc/ada/libgnarl/a-extiti.ads、gcc/ada/libgnarl/a-interr.adb、gcc/ada/libgnarl/a-interr.ads、gcc/ada/libgnarl/a-intnam.ads、gcc/ada/libgnarl/a-intnam\_\_aix.ads、gcc/ada/libgnarl/a-intnam\_\_bsd.ads、gcc/ada/libgnarl/a-intnam\_\_darwin.ads、gcc/ada/libgnarl/a-intnam\_\_dummy.ads、gcc/ada/libgnarl/a-intnam\_\_hpux.ads、gcc/ada/libgnarl/a-intnam\_\_linux.ads、gcc/ada/libgnarl/a-intnam\_\_lynxos.ads、gcc/ada/libgnarl/a-intnam\_\_mingw.ads、gcc/ada/libgnarl/a-intnam\_\_qnx.ads、gcc/ada/libgnarl/a-intnam\_\_rtems.ads、gcc/ada/libgnarl/a-intnam\_\_solaris.ads、gcc/ada/libgnarl/a-intnam\_\_vxworks.ads、gcc/ada/libgnarl/a-reatim.adb、gcc/ada/libgnarl/a-reatim.ads、gcc/ada/libgnarl/a-retide.adb、gcc/ada/libgnarl/a-retide.ads、gcc/ada/libgnarl/a-stcoed.ads、gcc/ada/libgnarl/a-synbar.adb、gcc/ada/libgnarl/a-synbar.ads、gcc/ada/libgnarl/a-synbar\_\_posix.adb、gcc/ada/libgnarl/a-synbar\_\_posix.ads、gcc/ada/libgnarl/a-sytaco.adb、gcc/ada/libgnarl/a-sytaco.ads、gcc/ada/libgnarl/a-taside.adb、gcc/ada/libgnarl/a-taside.ads、gcc/ada/libgnarl/a-tasini.adb、gcc/ada/libgnarl/a-tasini.ads、gcc/ada/libgnarl/a-taster.adb、gcc/ada/libgnarl/g-boubuf.adb、gcc/ada/libgnarl/g-boubuf.ads、gcc/ada/libgnarl/g-signal.adb、gcc/ada/libgnarl/g-signal.ads、gcc/ada/libgnarl/s-inmaop.ads、gcc/ada/libgnarl/s-inmaop\_\_dummy.adb、gcc/ada/libgnarl/s-inmaop\_\_hwint.adb、gcc/ada/libgnarl/s-inmaop\_\_posix.adb、gcc/ada/libgnarl/s-interr.adb、gcc/ada/libgnarl/s-interr.ads、gcc/ada/libgnarl/s-interr\_\_dummy.adb、gcc/ada/libgnarl/s-interr\_\_hwint.adb、gcc/ada/libgnarl/s-interr\_\_sigaction.adb、gcc/ada/libgnarl/s-interr\_\_vxworks.adb、gcc/ada/libgnarl/s-interr\_\_vxworks.ads、gcc/ada/libgnarl/s-intman.ads、gcc/ada/libgnarl/s-intman\_\_android.adb、gcc/ada/libgnarl/s-intman\_\_cheribsd.adb、gcc/ada/libgnarl/s-intman\_\_dummy.adb、gcc/ada/libgnarl/s-intman\_\_lynxos.adb、gcc/ada/libgnarl/s-intman\_\_mingw.adb、gcc/ada/libgnarl/s-intman\_\_posix.adb、gcc/ada/libgnarl/s-intman\_\_qnx.adb、gcc/ada/libgnarl/s-intman\_\_rtems.adb、gcc/ada/libgnarl/s-intman\_\_rtems.ads、gcc/ada/libgnarl/s-intman\_\_solaris.adb、gcc/ada/libgnarl/s-intman\_\_susv3.adb、gcc/ada/libgnarl/s-intman\_\_vxworks.adb、gcc/ada/libgnarl/s-intman\_\_vxworks.ads、gcc/ada/libgnarl/s-linux.ads、gcc/ada/libgnarl/s-linux\_\_alpha.ads、gcc/ada/libgnarl/s-linux\_\_android-aarch64.ads、gcc/ada/libgnarl/s-linux\_\_android-arm.ads、gcc/ada/libgnarl/s-linux\_\_hppa.ads、gcc/ada/libgnarl/s-linux\_\_loongarch.ads、gcc/ada/libgnarl/s-linux\_\_mips.ads、gcc/ada/libgnarl/s-linux\_\_riscv.ads、gcc/ada/libgnarl/s-linux\_\_sparc.ads、gcc/ada/libgnarl/s-mudido.adb、gcc/ada/libgnarl/s-mudido.ads、gcc/ada/libgnarl/s-mudido\_\_affinity.adb、gcc/ada/libgnarl/s-osinte\_\_aix.adb、gcc/ada/libgnarl/s-osinte\_\_aix.ads、gcc/ada/libgnarl/s-osinte\_\_android.ads、gcc/ada/libgnarl/s-osinte\_\_cheribsd.ads、gcc/ada/libgnarl/s-osinte\_\_darwin.adb、gcc/ada/libgnarl/s-osinte\_\_darwin.ads、gcc/ada/libgnarl/s-osinte\_\_dragonfly.adb、gcc/ada/libgnarl/s-osinte\_\_dragonfly.ads、gcc/ada/libgnarl/s-osinte\_\_dummy.ads、gcc/ada/libgnarl/s-osinte\_\_freebsd.adb、gcc/ada/libgnarl/s-osinte\_\_freebsd.ads、gcc/ada/libgnarl/s-osinte\_\_gnu.adb、gcc/ada/libgnarl/s-osinte\_\_gnu.ads、gcc/ada/libgnarl/s-osinte\_\_hpux.ads、gcc/ada/libgnarl/s-osinte\_\_kfreebsd-gnu.ads、gcc/ada/libgnarl/s-osinte\_\_linux.ads、gcc/ada/libgnarl/s-osinte\_\_lynxos178.adb、gcc/ada/libgnarl/s-osinte\_\_lynxos178e.ads、gcc/ada/libgnarl/s-osinte\_\_mingw.ads、gcc/ada/libgnarl/s-osinte\_\_posix.adb、gcc/ada/libgnarl/s-osinte\_\_qnx.adb、gcc/ada/libgnarl/s-osinte\_\_qnx.ads、gcc/ada/libgnarl/s-osinte\_\_rtems.adb、gcc/ada/libgnarl/s-osinte\_\_rtems.ads、gcc/ada/libgnarl/s-osinte\_\_solaris.adb、gcc/ada/libgnarl/s-osinte\_\_solaris.ads、gcc/ada/libgnarl/s-osinte\_\_vxworks.adb、gcc/ada/libgnarl/s-osinte\_\_vxworks.ads、gcc/ada/libgnarl/s-proinf.adb、gcc/ada/libgnarl/s-qnx.ads、gcc/ada/libgnarl/s-solita.adb、gcc/ada/libgnarl/s-solita.ads、gcc/ada/libgnarl/s-stusta.adb、gcc/ada/libgnarl/s-stusta.ads、gcc/ada/libgnarl/s-taasde.adb、gcc/ada/libgnarl/s-taasde.ads、gcc/ada/libgnarl/s-tadeca.adb、gcc/ada/libgnarl/s-tadeca.ads、gcc/ada/libgnarl/s-tadert.adb、gcc/ada/libgnarl/s-tadert.ads、gcc/ada/libgnarl/s-taenca.adb、gcc/ada/libgnarl/s-taenca.ads、gcc/ada/libgnarl/s-taprob.adb、gcc/ada/libgnarl/s-taprob.ads、gcc/ada/libgnarl/s-taprop.ads、gcc/ada/libgnarl/s-taprop\_\_dummy.adb、gcc/ada/libgnarl/s-taprop\_\_linux.adb、gcc/ada/libgnarl/s-taprop\_\_mingw.adb、gcc/ada/libgnarl/s-taprop\_\_posix.adb、gcc/ada/libgnarl/s-taprop\_\_qnx.adb、gcc/ada/libgnarl/s-taprop\_\_rtems.adb、gcc/ada/libgnarl/s-taprop\_\_solaris.adb、gcc/ada/libgnarl/s-taprop\_\_vxworks.adb、gcc/ada/libgnarl/s-tarest.adb、gcc/ada/libgnarl/s-tarest.ads、gcc/ada/libgnarl/s-tasdeb.adb、gcc/ada/libgnarl/s-tasdeb.ads、gcc/ada/libgnarl/s-tasinf.adb、gcc/ada/libgnarl/s-tasinf.ads、gcc/ada/libgnarl/s-tasinf\_\_solaris.adb、gcc/ada/libgnarl/s-tasinf\_\_solaris.ads、gcc/ada/libgnarl/s-tasinf\_\_vxworks.ads、gcc/ada/libgnarl/s-tasini.adb、gcc/ada/libgnarl/s-tasini.ads、gcc/ada/libgnarl/s-taskin.adb、gcc/ada/libgnarl/s-taskin.ads、gcc/ada/libgnarl/s-taspri\_\_dummy.ads、gcc/ada/libgnarl/s-taspri\_\_mingw.ads、gcc/ada/libgnarl/s-taspri\_\_solaris.ads、gcc/ada/libgnarl/s-taspri\_\_vxworks.ads、gcc/ada/libgnarl/s-tasque.adb、gcc/ada/libgnarl/s-tasque.ads、gcc/ada/libgnarl/s-tasren.ads、gcc/ada/libgnarl/s-tasres.ads、gcc/ada/libgnarl/s-tassta.adb、gcc/ada/libgnarl/s-tassta.ads、gcc/ada/libgnarl/s-tasuti.adb、gcc/ada/libgnarl/s-tasuti.ads、gcc/ada/libgnarl/s-tataat.adb、gcc/ada/libgnarl/s-tataat.ads、gcc/ada/libgnarl/s-tpinop.adb、gcc/ada/libgnarl/s-tpinop.ads、gcc/ada/libgnarl/s-tpoaal.adb、gcc/ada/libgnarl/s-tpoben.adb、gcc/ada/libgnarl/s-tpoben.ads、gcc/ada/libgnarl/s-tpobmu.adb、gcc/ada/libgnarl/s-tpobmu.ads、gcc/ada/libgnarl/s-tpobop.adb、gcc/ada/libgnarl/s-tpobop.ads、gcc/ada/libgnarl/s-tpopsp\_\_posix.adb、gcc/ada/libgnarl/s-tpopsp\_\_vxworks-rtp.adb、gcc/ada/libgnarl/s-tporft.adb、gcc/ada/libgnarl/s-tposen.ads、gcc/ada/libgnarl/s-tsgsba.adb、gcc/ada/libgnarl/s-tsgsba\_\_cheri.adb、gcc/ada/libgnarl/s-vxwext\_\_kernel-smp.adb、gcc/ada/libgnarl/s-vxwork\_\_aarch64.ads、gcc/ada/libgnarl/s-vxwork\_\_arm.ads、gcc/ada/libgnarl/s-vxwork\_\_ppc.ads、gcc/ada/libgnarl/s-vxwork\_\_x86.ads、gcc/ada/libgnarl/thread.c、gcc/ada/libgnat/a-btgbso.adb、gcc/ada/libgnat/a-btgbso.ads、gcc/ada/libgnat/a-calari.adb、gcc/ada/libgnat/a-calcon.adb、gcc/ada/libgnat/a-calcon.ads、gcc/ada/libgnat/a-caldel.adb、gcc/ada/libgnat/a-caldel.ads、gcc/ada/libgnat/a-calend.adb、gcc/ada/libgnat/a-calend.ads、gcc/ada/libgnat/a-calfor.adb、gcc/ada/libgnat/a-cbdlli.adb、gcc/ada/libgnat/a-cbdlli.ads、gcc/ada/libgnat/a-cbhama.adb、gcc/ada/libgnat/a-cbhama.ads、gcc/ada/libgnat/a-cbhase.adb、gcc/ada/libgnat/a-cbhase.ads、gcc/ada/libgnat/a-cbinho.adb、gcc/ada/libgnat/a-cbinho.ads、gcc/ada/libgnat/a-cbmutr.adb、gcc/ada/libgnat/a-cbmutr.ads、gcc/ada/libgnat/a-cborma.adb、gcc/ada/libgnat/a-cborma.ads、gcc/ada/libgnat/a-cborse.adb、gcc/ada/libgnat/a-cborse.ads、gcc/ada/libgnat/a-cbprqu.ads、gcc/ada/libgnat/a-cbsyqu.ads、gcc/ada/libgnat/a-cdlili.adb、gcc/ada/libgnat/a-cdlili.ads、gcc/ada/libgnat/a-cfdlli.ads、gcc/ada/libgnat/a-cfhama.ads、gcc/ada/libgnat/a-cfhase.ads、gcc/ada/libgnat/a-cfidll.ads、gcc/ada/libgnat/a-cfinse.ads、gcc/ada/libgnat/a-cfinve.ads、gcc/ada/libgnat/a-cforma.ads、gcc/ada/libgnat/a-cforse.ads、gcc/ada/libgnat/a-cgaaso.adb、gcc/ada/libgnat/a-cgaaso.ads、gcc/ada/libgnat/a-cgarso.adb、gcc/ada/libgnat/a-cgcaso.adb、gcc/ada/libgnat/a-chacon.adb、gcc/ada/libgnat/a-chacon.ads、gcc/ada/libgnat/a-chahan.adb、gcc/ada/libgnat/a-chahan.ads、gcc/ada/libgnat/a-chlat9.ads、gcc/ada/libgnat/a-chtgbk.adb、gcc/ada/libgnat/a-chtgbk.ads、gcc/ada/libgnat/a-chtgbo.adb、gcc/ada/libgnat/a-chtgbo.ads、gcc/ada/libgnat/a-chtgke.adb、gcc/ada/libgnat/a-chtgke.ads、gcc/ada/libgnat/a-chtgop.adb、gcc/ada/libgnat/a-chtgop.ads、gcc/ada/libgnat/a-chzla1.ads、gcc/ada/libgnat/a-chzla9.ads、gcc/ada/libgnat/a-cidlli.adb、gcc/ada/libgnat/a-cidlli.ads、gcc/ada/libgnat/a-cihama.adb、gcc/ada/libgnat/a-cihama.ads、gcc/ada/libgnat/a-cihase.adb、gcc/ada/libgnat/a-cihase.ads、gcc/ada/libgnat/a-cimutr.adb、gcc/ada/libgnat/a-cimutr.ads、gcc/ada/libgnat/a-ciorma.adb、gcc/ada/libgnat/a-ciorma.ads、gcc/ada/libgnat/a-ciormu.adb、gcc/ada/libgnat/a-ciormu.ads、gcc/ada/libgnat/a-ciorse.adb、gcc/ada/libgnat/a-ciorse.ads、gcc/ada/libgnat/a-clrefi.adb、gcc/ada/libgnat/a-clrefi.ads、gcc/ada/libgnat/a-cobove.adb、gcc/ada/libgnat/a-cobove.ads、gcc/ada/libgnat/a-cofove.ads、gcc/ada/libgnat/a-cofuma.ads、gcc/ada/libgnat/a-cofuse.ads、gcc/ada/libgnat/a-cofuve.ads、gcc/ada/libgnat/a-cohama.adb、gcc/ada/libgnat/a-cohama.ads、gcc/ada/libgnat/a-cohase.adb、gcc/ada/libgnat/a-cohase.ads、gcc/ada/libgnat/a-cohata.ads、gcc/ada/libgnat/a-coinho.adb、gcc/ada/libgnat/a-coinho.ads、gcc/ada/libgnat/a-coinho\_\_shared.adb、gcc/ada/libgnat/a-coinho\_\_shared.ads、gcc/ada/libgnat/a-coinve.adb、gcc/ada/libgnat/a-coinve.ads、gcc/ada/libgnat/a-colien.adb、gcc/ada/libgnat/a-colien.ads、gcc/ada/libgnat/a-colire.adb、gcc/ada/libgnat/a-colire.ads、gcc/ada/libgnat/a-comlin.adb、gcc/ada/libgnat/a-comlin.ads、gcc/ada/libgnat/a-comutr.adb、gcc/ada/libgnat/a-comutr.ads、gcc/ada/libgnat/a-convec.adb、gcc/ada/libgnat/a-convec.ads、gcc/ada/libgnat/a-coorma.adb、gcc/ada/libgnat/a-coorma.ads、gcc/ada/libgnat/a-coormu.adb、gcc/ada/libgnat/a-coormu.ads、gcc/ada/libgnat/a-coorse.adb、gcc/ada/libgnat/a-coorse.ads、gcc/ada/libgnat/a-coprnu.adb、gcc/ada/libgnat/a-coprnu.ads、gcc/ada/libgnat/a-costso.adb、gcc/ada/libgnat/a-costso.ads、gcc/ada/libgnat/a-coteio.ads、gcc/ada/libgnat/a-crbltr.ads、gcc/ada/libgnat/a-crbtgk.adb、gcc/ada/libgnat/a-crbtgk.ads、gcc/ada/libgnat/a-crbtgo.adb、gcc/ada/libgnat/a-crbtgo.ads、gcc/ada/libgnat/a-crdlli.adb、gcc/ada/libgnat/a-crdlli.ads、gcc/ada/libgnat/a-csquin.ads、gcc/ada/libgnat/a-cuprqu.ads、gcc/ada/libgnat/a-cusyqu.ads、gcc/ada/libgnat/a-cwila1.ads、gcc/ada/libgnat/a-cwila9.ads、gcc/ada/libgnat/a-decima.adb、gcc/ada/libgnat/a-decima.ads、gcc/ada/libgnat/a-dhfina.adb、gcc/ada/libgnat/a-dhfina.ads、gcc/ada/libgnat/a-diocst.adb、gcc/ada/libgnat/a-diocst.ads、gcc/ada/libgnat/a-direct.adb、gcc/ada/libgnat/a-direct.ads、gcc/ada/libgnat/a-direio.adb、gcc/ada/libgnat/a-direio.ads、gcc/ada/libgnat/a-dirval.adb、gcc/ada/libgnat/a-dirval.ads、gcc/ada/libgnat/a-dirval\_\_mingw.adb、gcc/ada/libgnat/a-einuoc.adb、gcc/ada/libgnat/a-einuoc.ads、gcc/ada/libgnat/a-elchha.adb、gcc/ada/libgnat/a-elchha.ads、gcc/ada/libgnat/a-excach.adb、gcc/ada/libgnat/a-except.adb、gcc/ada/libgnat/a-except.ads、gcc/ada/libgnat/a-exctra.adb、gcc/ada/libgnat/a-exctra.ads、gcc/ada/libgnat/a-exexda.adb、gcc/ada/libgnat/a-exexpr.adb、gcc/ada/libgnat/a-exextr.adb、gcc/ada/libgnat/a-exstat.adb、gcc/ada/libgnat/a-finali.adb、gcc/ada/libgnat/a-finali.ads、gcc/ada/libgnat/a-ioexce.ads、gcc/ada/libgnat/a-iteint.ads、gcc/ada/libgnat/a-lcteio.ads、gcc/ada/libgnat/a-llctio.ads、gcc/ada/libgnat/a-locale.adb、gcc/ada/libgnat/a-locale.ads、gcc/ada/libgnat/a-nagefl.ads、gcc/ada/libgnat/a-nallfl.ads、gcc/ada/libgnat/a-nallfl\_\_wraplf.ads、gcc/ada/libgnat/a-nalofl.ads、gcc/ada/libgnat/a-nalofl\_\_simd.ads、gcc/ada/libgnat/a-nashfl.ads、gcc/ada/libgnat/a-nashfl\_\_wraplf.ads、gcc/ada/libgnat/a-ncelfu.ads、gcc/ada/libgnat/a-ngcefu.adb、gcc/ada/libgnat/a-ngcoty.adb、gcc/ada/libgnat/a-ngcoty.ads、gcc/ada/libgnat/a-ngelfu.adb、gcc/ada/libgnat/a-ngelfu.ads、gcc/ada/libgnat/a-ngrear.adb、gcc/ada/libgnat/a-ngrear.ads、gcc/ada/libgnat/a-nlcoty.ads、gcc/ada/libgnat/a-nllcar.ads、gcc/ada/libgnat/a-nscefu.ads、gcc/ada/libgnat/a-nscoty.ads、gcc/ada/libgnat/a-nuaufl.ads、gcc/ada/libgnat/a-nuaufl\_\_simd.ads、gcc/ada/libgnat/a-nuaufl\_\_wraplf.ads、gcc/ada/libgnat/a-nucoty.ads、gcc/ada/libgnat/a-nudira.adb、gcc/ada/libgnat/a-nudira.ads、gcc/ada/libgnat/a-nuelfu.ads、gcc/ada/libgnat/a-nuflra.adb、gcc/ada/libgnat/a-nuflra.ads、gcc/ada/libgnat/a-numaux.ads、gcc/ada/libgnat/a-rbtgbk.adb、gcc/ada/libgnat/a-rbtgbk.ads、gcc/ada/libgnat/a-rbtgbo.adb、gcc/ada/libgnat/a-rbtgbo.ads、gcc/ada/libgnat/a-rbtgso.adb、gcc/ada/libgnat/a-rbtgso.ads、gcc/ada/libgnat/a-sbhcin.adb、gcc/ada/libgnat/a-sbhcin.ads、gcc/ada/libgnat/a-sblcin.adb、gcc/ada/libgnat/a-sblcin.ads、gcc/ada/libgnat/a-scteio.ads、gcc/ada/libgnat/a-secain.adb、gcc/ada/libgnat/a-secain.ads、gcc/ada/libgnat/a-sequio.adb、gcc/ada/libgnat/a-sequio.ads、gcc/ada/libgnat/a-sfhcin.ads、gcc/ada/libgnat/a-sflcin.ads、gcc/ada/libgnat/a-shcain.adb、gcc/ada/libgnat/a-shcain.ads、gcc/ada/libgnat/a-siocst.adb、gcc/ada/libgnat/a-siocst.ads、gcc/ada/libgnat/a-slcain.adb、gcc/ada/libgnat/a-slcain.ads、gcc/ada/libgnat/a-ssicst.adb、gcc/ada/libgnat/a-ssicst.ads、gcc/ada/libgnat/a-stboha.adb、gcc/ada/libgnat/a-stbufo.adb、gcc/ada/libgnat/a-stbufo.ads、gcc/ada/libgnat/a-stmaco.ads、gcc/ada/libgnat/a-storio.adb、gcc/ada/libgnat/a-strbou.adb、gcc/ada/libgnat/a-strbou.ads、gcc/ada/libgnat/a-stream.adb、gcc/ada/libgnat/a-stream.ads、gcc/ada/libgnat/a-strfix.adb、gcc/ada/libgnat/a-strhas.adb、gcc/ada/libgnat/a-strmap.adb、gcc/ada/libgnat/a-strmap.ads、gcc/ada/libgnat/a-strsea.adb、gcc/ada/libgnat/a-strsea.ads、gcc/ada/libgnat/a-strsto.ads、gcc/ada/libgnat/a-strsup.adb、gcc/ada/libgnat/a-strsup.ads、gcc/ada/libgnat/a-strunb.adb、gcc/ada/libgnat/a-strunb.ads、gcc/ada/libgnat/a-strunb\_\_shared.adb、gcc/ada/libgnat/a-strunb\_\_shared.ads、gcc/ada/libgnat/a-ststbo.adb、gcc/ada/libgnat/a-ststbo.ads、gcc/ada/libgnat/a-ststio.adb、gcc/ada/libgnat/a-ststio.ads、gcc/ada/libgnat/a-ststun.adb、gcc/ada/libgnat/a-ststun.ads、gcc/ada/libgnat/a-stunau.adb、gcc/ada/libgnat/a-stunau.ads、gcc/ada/libgnat/a-stunau\_\_shared.adb、gcc/ada/libgnat/a-stunha.adb、gcc/ada/libgnat/a-stuten.adb、gcc/ada/libgnat/a-stuten.ads、gcc/ada/libgnat/a-stwibo.adb、gcc/ada/libgnat/a-stwibo.ads、gcc/ada/libgnat/a-stwifi.adb、gcc/ada/libgnat/a-stwiha.adb、gcc/ada/libgnat/a-stwima.adb、gcc/ada/libgnat/a-stwima.ads、gcc/ada/libgnat/a-stwise.adb、gcc/ada/libgnat/a-stwise.ads、gcc/ada/libgnat/a-stwisu.adb、gcc/ada/libgnat/a-stwisu.ads、gcc/ada/libgnat/a-stwiun.adb、gcc/ada/libgnat/a-stwiun.ads、gcc/ada/libgnat/a-stwiun\_\_shared.adb、gcc/ada/libgnat/a-stwiun\_\_shared.ads、gcc/ada/libgnat/a-stzbou.adb、gcc/ada/libgnat/a-stzbou.ads、gcc/ada/libgnat/a-stzfix.adb、gcc/ada/libgnat/a-stzhas.adb、gcc/ada/libgnat/a-stzhas.ads、gcc/ada/libgnat/a-stzmap.adb、gcc/ada/libgnat/a-stzmap.ads、gcc/ada/libgnat/a-stzsea.adb、gcc/ada/libgnat/a-stzsea.ads、gcc/ada/libgnat/a-stzsup.adb、gcc/ada/libgnat/a-stzsup.ads、gcc/ada/libgnat/a-stzunb.adb、gcc/ada/libgnat/a-stzunb.ads、gcc/ada/libgnat/a-stzunb\_\_shared.adb、gcc/ada/libgnat/a-stzunb\_\_shared.ads、gcc/ada/libgnat/a-suenco.adb、gcc/ada/libgnat/a-suenst.adb、gcc/ada/libgnat/a-suewst.adb、gcc/ada/libgnat/a-suewst.ads、gcc/ada/libgnat/a-suezst.adb、gcc/ada/libgnat/a-suteio.adb、gcc/ada/libgnat/a-suteio.ads、gcc/ada/libgnat/a-suteio\_\_shared.adb、gcc/ada/libgnat/a-swbwha.adb、gcc/ada/libgnat/a-swmwco.ads、gcc/ada/libgnat/a-swunau.adb、gcc/ada/libgnat/a-swunau.ads、gcc/ada/libgnat/a-swunau\_\_shared.adb、gcc/ada/libgnat/a-swuwha.adb、gcc/ada/libgnat/a-swuwha.ads、gcc/ada/libgnat/a-swuwti.adb、gcc/ada/libgnat/a-swuwti.ads、gcc/ada/libgnat/a-swuwti\_\_shared.adb、gcc/ada/libgnat/a-szbzha.adb、gcc/ada/libgnat/a-szmzco.ads、gcc/ada/libgnat/a-szunau.adb、gcc/ada/libgnat/a-szunau.ads、gcc/ada/libgnat/a-szunau\_\_shared.adb、gcc/ada/libgnat/a-szuzha.adb、gcc/ada/libgnat/a-szuzha.ads、gcc/ada/libgnat/a-szuzti.adb、gcc/ada/libgnat/a-szuzti.ads、gcc/ada/libgnat/a-szuzti\_\_shared.adb、gcc/ada/libgnat/a-tags.adb、gcc/ada/libgnat/a-tags.ads、gcc/ada/libgnat/a-teioed.adb、gcc/ada/libgnat/a-teioed.ads、gcc/ada/libgnat/a-textio.adb、gcc/ada/libgnat/a-textio.ads、gcc/ada/libgnat/a-tiboio.adb、gcc/ada/libgnat/a-ticoau.adb、gcc/ada/libgnat/a-ticoau.ads、gcc/ada/libgnat/a-ticoio.adb、gcc/ada/libgnat/a-ticoio.ads、gcc/ada/libgnat/a-tideau.adb、gcc/ada/libgnat/a-tideau.ads、gcc/ada/libgnat/a-tideio.adb、gcc/ada/libgnat/a-tideio.ads、gcc/ada/libgnat/a-tienau.adb、gcc/ada/libgnat/a-tienau.ads、gcc/ada/libgnat/a-tienio.adb、gcc/ada/libgnat/a-tifiau.adb、gcc/ada/libgnat/a-tifiau.ads、gcc/ada/libgnat/a-tifiio.adb、gcc/ada/libgnat/a-tiflau.adb、gcc/ada/libgnat/a-tiflau.ads、gcc/ada/libgnat/a-tiflio.adb、gcc/ada/libgnat/a-tiflio.ads、gcc/ada/libgnat/a-tigeau.adb、gcc/ada/libgnat/a-tigeau.ads、gcc/ada/libgnat/a-tigeli.adb、gcc/ada/libgnat/a-tiinau.adb、gcc/ada/libgnat/a-tiinau.ads、gcc/ada/libgnat/a-tiinio.adb、gcc/ada/libgnat/a-tiinio.ads、gcc/ada/libgnat/a-tiinio\_\_128.adb、gcc/ada/libgnat/a-timoio.adb、gcc/ada/libgnat/a-timoio.ads、gcc/ada/libgnat/a-timoio\_\_128.adb、gcc/ada/libgnat/a-tiocst.adb、gcc/ada/libgnat/a-tiocst.ads、gcc/ada/libgnat/a-titest.adb、gcc/ada/libgnat/a-tiunio.ads、gcc/ada/libgnat/a-unccon.ads、gcc/ada/libgnat/a-wichha.adb、gcc/ada/libgnat/a-wichun.adb、gcc/ada/libgnat/a-wichun.ads、gcc/ada/libgnat/a-witeio.adb、gcc/ada/libgnat/a-witeio.ads、gcc/ada/libgnat/a-wtcoau.adb、gcc/ada/libgnat/a-wtcoau.ads、gcc/ada/libgnat/a-wtcoio.adb、gcc/ada/libgnat/a-wtcstr.adb、gcc/ada/libgnat/a-wtcstr.ads、gcc/ada/libgnat/a-wtdeau.adb、gcc/ada/libgnat/a-wtdeau.ads、gcc/ada/libgnat/a-wtdeio.adb、gcc/ada/libgnat/a-wtdeio.ads、gcc/ada/libgnat/a-wtdeio\_\_128.adb、gcc/ada/libgnat/a-wtedit.adb、gcc/ada/libgnat/a-wtedit.ads、gcc/ada/libgnat/a-wtenau.adb、gcc/ada/libgnat/a-wtenau.ads、gcc/ada/libgnat/a-wtenio.adb、gcc/ada/libgnat/a-wtenio.ads、gcc/ada/libgnat/a-wtfiau.adb、gcc/ada/libgnat/a-wtfiau.ads、gcc/ada/libgnat/a-wtfiio.adb、gcc/ada/libgnat/a-wtfiio.ads、gcc/ada/libgnat/a-wtfiio\_\_128.adb、gcc/ada/libgnat/a-wtflau.adb、gcc/ada/libgnat/a-wtflau.ads、gcc/ada/libgnat/a-wtflio.adb、gcc/ada/libgnat/a-wtflio.ads、gcc/ada/libgnat/a-wtgeau.adb、gcc/ada/libgnat/a-wtgeau.ads、gcc/ada/libgnat/a-wtinau.adb、gcc/ada/libgnat/a-wtinau.ads、gcc/ada/libgnat/a-wtinio.adb、gcc/ada/libgnat/a-wtinio.ads、gcc/ada/libgnat/a-wtinio\_\_128.adb、gcc/ada/libgnat/a-wtmoio.adb、gcc/ada/libgnat/a-wtmoio.ads、gcc/ada/libgnat/a-wtmoio\_\_128.adb、gcc/ada/libgnat/a-wttest.adb、gcc/ada/libgnat/a-wttest.ads、gcc/ada/libgnat/a-wwboio.adb、gcc/ada/libgnat/a-zchhan.adb、gcc/ada/libgnat/a-zchuni.adb、gcc/ada/libgnat/a-zchuni.ads、gcc/ada/libgnat/a-ztcoau.adb、gcc/ada/libgnat/a-ztcoio.adb、gcc/ada/libgnat/a-ztcstr.adb、gcc/ada/libgnat/a-ztcstr.ads、gcc/ada/libgnat/a-ztdeau.adb、gcc/ada/libgnat/a-ztdeau.ads、gcc/ada/libgnat/a-ztdeio.adb、gcc/ada/libgnat/a-ztdeio.ads、gcc/ada/libgnat/a-ztdeio\_\_128.adb、gcc/ada/libgnat/a-ztedit.adb、gcc/ada/libgnat/a-ztedit.ads、gcc/ada/libgnat/a-ztenau.adb、gcc/ada/libgnat/a-ztenau.ads、gcc/ada/libgnat/a-ztenio.adb、gcc/ada/libgnat/a-ztenio.ads、gcc/ada/libgnat/a-ztexio.adb、gcc/ada/libgnat/a-ztexio.ads、gcc/ada/libgnat/a-ztfiau.adb、gcc/ada/libgnat/a-ztfiau.ads、gcc/ada/libgnat/a-ztfiio.adb、gcc/ada/libgnat/a-ztfiio.ads、gcc/ada/libgnat/a-ztfiio\_\_128.adb、gcc/ada/libgnat/a-ztflau.adb、gcc/ada/libgnat/a-ztflau.ads、gcc/ada/libgnat/a-ztflio.adb、gcc/ada/libgnat/a-ztflio.ads、gcc/ada/libgnat/a-ztgeau.adb、gcc/ada/libgnat/a-ztgeau.ads、gcc/ada/libgnat/a-ztinau.adb、gcc/ada/libgnat/a-ztinau.ads、gcc/ada/libgnat/a-ztinio.adb、gcc/ada/libgnat/a-ztinio.ads、gcc/ada/libgnat/a-ztinio\_\_128.adb、gcc/ada/libgnat/a-ztmoio.adb、gcc/ada/libgnat/a-ztmoio.ads、gcc/ada/libgnat/a-ztmoio\_\_128.adb、gcc/ada/libgnat/a-zttest.adb、gcc/ada/libgnat/a-zttest.ads、gcc/ada/libgnat/a-zzboio.adb、gcc/ada/libgnat/g-allein.ads、gcc/ada/libgnat/g-alleve.adb、gcc/ada/libgnat/g-alleve.ads、gcc/ada/libgnat/g-alleve\_\_hard.adb、gcc/ada/libgnat/g-alleve\_\_hard.ads、gcc/ada/libgnat/g-altcon.adb、gcc/ada/libgnat/g-altive.ads、gcc/ada/libgnat/g-alveop.ads、gcc/ada/libgnat/g-alvety.ads、gcc/ada/libgnat/g-arrspl.adb、gcc/ada/libgnat/g-arrspl.ads、gcc/ada/libgnat/g-awk.adb、gcc/ada/libgnat/g-awk.ads、gcc/ada/libgnat/g-brapre.ads、gcc/ada/libgnat/g-bytswa.adb、gcc/ada/libgnat/g-bytswa.ads、gcc/ada/libgnat/g-c\_time.ads、gcc/ada/libgnat/g-calend.adb、gcc/ada/libgnat/g-calend.ads、gcc/ada/libgnat/g-cgicoo.adb、gcc/ada/libgnat/g-cgicoo.ads、gcc/ada/libgnat/g-cgideb.adb、gcc/ada/libgnat/g-cgideb.ads、gcc/ada/libgnat/g-comlin.adb、gcc/ada/libgnat/g-debpoo.adb、gcc/ada/libgnat/g-debpoo.ads、gcc/ada/libgnat/g-decstr.adb、gcc/ada/libgnat/g-decstr.ads、gcc/ada/libgnat/g-deutst.ads、gcc/ada/libgnat/g-dyntab.adb、gcc/ada/libgnat/g-dyntab.ads、gcc/ada/libgnat/g-eacodu.adb、gcc/ada/libgnat/g-encstr.adb、gcc/ada/libgnat/g-encstr.ads、gcc/ada/libgnat/g-enutst.ads、gcc/ada/libgnat/g-excact.adb、gcc/ada/libgnat/g-excact.ads、gcc/ada/libgnat/g-flocon.ads、gcc/ada/libgnat/g-forstr.adb、gcc/ada/libgnat/g-graphs.adb、gcc/ada/libgnat/g-graphs.ads、gcc/ada/libgnat/g-lists.adb、gcc/ada/libgnat/g-lists.ads、gcc/ada/libgnat/g-locfil.adb、gcc/ada/libgnat/g-mbdira.adb、gcc/ada/libgnat/g-mbdira.ads、gcc/ada/libgnat/g-mbflra.adb、gcc/ada/libgnat/g-mbflra.ads、gcc/ada/libgnat/g-moreex.adb、gcc/ada/libgnat/g-moreex.ads、gcc/ada/libgnat/g-os\_lib.ads、gcc/ada/libgnat/g-pehage.ads、gcc/ada/libgnat/g-rannum.adb、gcc/ada/libgnat/g-rannum.ads、gcc/ada/libgnat/g-regist.adb、gcc/ada/libgnat/g-regist.ads、gcc/ada/libgnat/g-rewdat.adb、gcc/ada/libgnat/g-rewdat.ads、gcc/ada/libgnat/g-sechas.adb、gcc/ada/libgnat/g-sechas.ads、gcc/ada/libgnat/g-soccon.ads、gcc/ada/libgnat/g-sopowa.adb、gcc/ada/libgnat/g-sopowa\_\_mingw.adb、gcc/ada/libgnat/g-sopowa\_\_posix.adb、gcc/ada/libgnat/g-sothco.adb、gcc/ada/libgnat/g-sothco.ads、gcc/ada/libgnat/g-sothco\_\_dummy.adb、gcc/ada/libgnat/g-sothco\_\_dummy.ads、gcc/ada/libgnat/g-souinf.ads、gcc/ada/libgnat/g-speche.adb、gcc/ada/libgnat/g-speche.ads、gcc/ada/libgnat/g-sse.ads、gcc/ada/libgnat/g-ssvety.ads、gcc/ada/libgnat/g-stheme.adb、gcc/ada/libgnat/g-strhas.ads、gcc/ada/libgnat/g-string.adb、gcc/ada/libgnat/g-string.ads、gcc/ada/libgnat/g-strspl.ads、gcc/ada/libgnat/g-table.adb、gcc/ada/libgnat/g-table.ads、gcc/ada/libgnat/g-timsta.adb、gcc/ada/libgnat/g-timsta.ads、gcc/ada/libgnat/g-u3spch.adb、gcc/ada/libgnat/g-u3spch.ads、gcc/ada/libgnat/g-utf\_32.adb、gcc/ada/libgnat/g-utf\_32.ads、gcc/ada/libgnat/g-wispch.adb、gcc/ada/libgnat/g-wispch.ads、gcc/ada/libgnat/g-wistsp.ads、gcc/ada/libgnat/g-zspche.ads、gcc/ada/libgnat/g-zstspl.ads、gcc/ada/libgnat/i-c.adb、gcc/ada/libgnat/i-cexten.ads、gcc/ada/libgnat/i-cexten\_\_128.ads、gcc/ada/libgnat/i-cheri-exceptions.ads、gcc/ada/libgnat/i-cheri.adb、gcc/ada/libgnat/i-cheri.ads、gcc/ada/libgnat/i-cobol.adb、gcc/ada/libgnat/i-cobol.ads、gcc/ada/libgnat/i-cpoint.adb、gcc/ada/libgnat/i-cpoint.ads、gcc/ada/libgnat/i-cstrea.adb、gcc/ada/libgnat/i-cstrea.ads、gcc/ada/libgnat/i-cstrin.adb、gcc/ada/libgnat/i-cstrin.ads、gcc/ada/libgnat/i-fortra.adb、gcc/ada/libgnat/i-pacdec.adb、gcc/ada/libgnat/i-pacdec.ads、gcc/ada/libgnat/i-vxwoio.adb、gcc/ada/libgnat/i-vxwoio.ads、gcc/ada/libgnat/interfac.ads、gcc/ada/libgnat/interfac\_\_2020.ads、gcc/ada/libgnat/machcode.ads、gcc/ada/libgnat/memtrack.adb、gcc/ada/libgnat/s-addima.adb、gcc/ada/libgnat/s-addima.ads、gcc/ada/libgnat/s-addope.adb、gcc/ada/libgnat/s-addope.ads、gcc/ada/libgnat/s-aridou.adb、gcc/ada/libgnat/s-aridou.ads、gcc/ada/libgnat/s-arit64.adb、gcc/ada/libgnat/s-arit64.ads、gcc/ada/libgnat/s-assert.adb、gcc/ada/libgnat/s-assert.ads、gcc/ada/libgnat/s-atacco.adb、gcc/ada/libgnat/s-atacco.ads、gcc/ada/libgnat/s-atocou.adb、gcc/ada/libgnat/s-atocou.ads、gcc/ada/libgnat/s-atocou\_\_builtin.adb、gcc/ada/libgnat/s-atoope.ads、gcc/ada/libgnat/s-auxdec.adb、gcc/ada/libgnat/s-auxdec.ads、gcc/ada/libgnat/s-bignum.adb、gcc/ada/libgnat/s-bitfie.ads、gcc/ada/libgnat/s-bitops.ads、gcc/ada/libgnat/s-bituti.adb、gcc/ada/libgnat/s-bituti.ads、gcc/ada/libgnat/s-boarop.ads、gcc/ada/libgnat/s-boustr.adb、gcc/ada/libgnat/s-boustr.ads、gcc/ada/libgnat/s-bytswa.ads、gcc/ada/libgnat/s-c\_time.adb、gcc/ada/libgnat/s-c\_time.ads、gcc/ada/libgnat/s-carsi8.adb、gcc/ada/libgnat/s-carsi8.ads、gcc/ada/libgnat/s-carun8.adb、gcc/ada/libgnat/s-carun8.ads、gcc/ada/libgnat/s-casi128.adb、gcc/ada/libgnat/s-casi128.ads、gcc/ada/libgnat/s-casi16.adb、gcc/ada/libgnat/s-casi16.ads、gcc/ada/libgnat/s-casi32.adb、gcc/ada/libgnat/s-casi32.ads、gcc/ada/libgnat/s-casi64.adb、gcc/ada/libgnat/s-casi64.ads、gcc/ada/libgnat/s-casuti.ads、gcc/ada/libgnat/s-caun128.adb、gcc/ada/libgnat/s-caun128.ads、gcc/ada/libgnat/s-caun16.adb、gcc/ada/libgnat/s-caun16.ads、gcc/ada/libgnat/s-caun32.adb、gcc/ada/libgnat/s-caun32.ads、gcc/ada/libgnat/s-caun64.adb、gcc/ada/libgnat/s-caun64.ads、gcc/ada/libgnat/s-cautns.ads、gcc/ada/libgnat/s-chepoo.ads、gcc/ada/libgnat/s-crc32.ads、gcc/ada/libgnat/s-crtl.adb、gcc/ada/libgnat/s-crtl.ads、gcc/ada/libgnat/s-crtl\_\_mingw.adb、gcc/ada/libgnat/s-dfmkio.ads、gcc/ada/libgnat/s-dfmopr.ads、gcc/ada/libgnat/s-dgmgop.ads、gcc/ada/libgnat/s-diflio.adb、gcc/ada/libgnat/s-diflio.ads、gcc/ada/libgnat/s-diflmk.ads、gcc/ada/libgnat/s-digemk.ads、gcc/ada/libgnat/s-diinio.adb、gcc/ada/libgnat/s-diinio.ads、gcc/ada/libgnat/s-dilomk.ads、gcc/ada/libgnat/s-dim.ads、gcc/ada/libgnat/s-dimkio.ads、gcc/ada/libgnat/s-dimmks.ads、gcc/ada/libgnat/s-direio.adb、gcc/ada/libgnat/s-direio.ads、gcc/ada/libgnat/s-dlmkio.ads、gcc/ada/libgnat/s-dlmopr.ads、gcc/ada/libgnat/s-dmotpr.ads、gcc/ada/libgnat/s-dorepr.adb、gcc/ada/libgnat/s-dorepr\_\_fma.adb、gcc/ada/libgnat/s-dorepr\_\_freebsd.adb、gcc/ada/libgnat/s-dourea.adb、gcc/ada/libgnat/s-dourea.ads、gcc/ada/libgnat/s-dsaser.ads、gcc/ada/libgnat/s-dwalin.adb、gcc/ada/libgnat/s-elaall.adb、gcc/ada/libgnat/s-elaall.ads、gcc/ada/libgnat/s-excdeb.adb、gcc/ada/libgnat/s-excdeb.ads、gcc/ada/libgnat/s-except.ads、gcc/ada/libgnat/s-excmac\_\_gcc.adb、gcc/ada/libgnat/s-excmac\_\_gcc.ads、gcc/ada/libgnat/s-exctab.adb、gcc/ada/libgnat/s-exctab.ads、gcc/ada/libgnat/s-exnint.adb、gcc/ada/libgnat/s-exnint.ads、gcc/ada/libgnat/s-exnllf.adb、gcc/ada/libgnat/s-exnllf.ads、gcc/ada/libgnat/s-exnlli.adb、gcc/ada/libgnat/s-exnlli.ads、gcc/ada/libgnat/s-exnllli.ads、gcc/ada/libgnat/s-expint.adb、gcc/ada/libgnat/s-expint.ads、gcc/ada/libgnat/s-explli.adb、gcc/ada/libgnat/s-explli.ads、gcc/ada/libgnat/s-expllli.ads、gcc/ada/libgnat/s-explllu.ads、gcc/ada/libgnat/s-expllu.adb、gcc/ada/libgnat/s-expllu.ads、gcc/ada/libgnat/s-expmod.adb、gcc/ada/libgnat/s-exponn.adb、gcc/ada/libgnat/s-exponn.ads、gcc/ada/libgnat/s-expont.adb、gcc/ada/libgnat/s-expont.ads、gcc/ada/libgnat/s-exponu.adb、gcc/ada/libgnat/s-exponu.ads、gcc/ada/libgnat/s-expuns.adb、gcc/ada/libgnat/s-expuns.ads、gcc/ada/libgnat/s-fatflt.ads、gcc/ada/libgnat/s-fatgen.adb、gcc/ada/libgnat/s-fatgen.ads、gcc/ada/libgnat/s-fatlfl.ads、gcc/ada/libgnat/s-fatllf.ads、gcc/ada/libgnat/s-filatt.ads、gcc/ada/libgnat/s-fileio.adb、gcc/ada/libgnat/s-fileio.ads、gcc/ada/libgnat/s-finpri.adb、gcc/ada/libgnat/s-finpri.ads、gcc/ada/libgnat/s-finroo.ads、gcc/ada/libgnat/s-forrea.adb、gcc/ada/libgnat/s-forrea.ads、gcc/ada/libgnat/s-gearop.adb、gcc/ada/libgnat/s-gearop.ads、gcc/ada/libgnat/s-genbig.adb、gcc/ada/libgnat/s-geveop.adb、gcc/ada/libgnat/s-geveop.ads、gcc/ada/libgnat/s-gloloc.adb、gcc/ada/libgnat/s-gloloc.ads、gcc/ada/libgnat/s-imagea.adb、gcc/ada/libgnat/s-imagea.ads、gcc/ada/libgnat/s-imageb.adb、gcc/ada/libgnat/s-imageb.ads、gcc/ada/libgnat/s-imaged.adb、gcc/ada/libgnat/s-imagei.adb、gcc/ada/libgnat/s-imagei.ads、gcc/ada/libgnat/s-imager.adb、gcc/ada/libgnat/s-imager.ads、gcc/ada/libgnat/s-imageu.adb、gcc/ada/libgnat/s-imageu.ads、gcc/ada/libgnat/s-imagew.adb、gcc/ada/libgnat/s-imagew.ads、gcc/ada/libgnat/s-imgbiu.adb、gcc/ada/libgnat/s-imgbiu.ads、gcc/ada/libgnat/s-imgboo.ads、gcc/ada/libgnat/s-imgcha.adb、gcc/ada/libgnat/s-imgcha.ads、gcc/ada/libgnat/s-imgint.adb、gcc/ada/libgnat/s-imgint.ads、gcc/ada/libgnat/s-imgllb.adb、gcc/ada/libgnat/s-imgllb.ads、gcc/ada/libgnat/s-imglli.adb、gcc/ada/libgnat/s-imglli.ads、gcc/ada/libgnat/s-imglllb.ads、gcc/ada/libgnat/s-imgllli.ads、gcc/ada/libgnat/s-imglllu.ads、gcc/ada/libgnat/s-imglllw.ads、gcc/ada/libgnat/s-imgllu.adb、gcc/ada/libgnat/s-imgllu.ads、gcc/ada/libgnat/s-imgllw.adb、gcc/ada/libgnat/s-imgllw.ads、gcc/ada/libgnat/s-imgrea.adb、gcc/ada/libgnat/s-imgrea.ads、gcc/ada/libgnat/s-imguns.adb、gcc/ada/libgnat/s-imguns.ads、gcc/ada/libgnat/s-imgwch.adb、gcc/ada/libgnat/s-imgwch.ads、gcc/ada/libgnat/s-imgwiu.adb、gcc/ada/libgnat/s-imgwiu.ads、gcc/ada/libgnat/s-io.adb、gcc/ada/libgnat/s-io.ads、gcc/ada/libgnat/s-llflex.ads、gcc/ada/libgnat/s-maccod.ads、gcc/ada/libgnat/s-mantis.adb、gcc/ada/libgnat/s-mantis.ads、gcc/ada/libgnat/s-mastop.adb、gcc/ada/libgnat/s-mastop.ads、gcc/ada/libgnat/s-memcop.ads、gcc/ada/libgnat/s-memory.adb、gcc/ada/libgnat/s-memory.ads、gcc/ada/libgnat/s-mmauni\_\_long.ads、gcc/ada/libgnat/s-mmosin\_\_mingw.adb、gcc/ada/libgnat/s-mmosin\_\_mingw.ads、gcc/ada/libgnat/s-mmosin\_\_unix.adb、gcc/ada/libgnat/s-mmosin\_\_unix.ads、gcc/ada/libgnat/s-multip.adb、gcc/ada/libgnat/s-multip.ads、gcc/ada/libgnat/s-objrea.ads、gcc/ada/libgnat/s-os\_lib.ads、gcc/ada/libgnat/s-oslock\_\_darwin.ads、gcc/ada/libgnat/s-oslock\_\_dummy.ads、gcc/ada/libgnat/s-oslock\_\_mingw.ads、gcc/ada/libgnat/s-oslock\_\_posix.ads、gcc/ada/libgnat/s-oslock\_\_solaris.ads、gcc/ada/libgnat/s-oslock\_\_vxworks.ads、gcc/ada/libgnat/s-osprim.ads、gcc/ada/libgnat/s-osprim\_\_darwin.adb、gcc/ada/libgnat/s-osprim\_\_lynxos.ads、gcc/ada/libgnat/s-osprim\_\_mingw.adb、gcc/ada/libgnat/s-osprim\_\_posix.adb、gcc/ada/libgnat/s-osprim\_\_posix2008.adb、gcc/ada/libgnat/s-osprim\_\_rtems.adb、gcc/ada/libgnat/s-osprim\_\_unix.adb、gcc/ada/libgnat/s-pack03.adb、gcc/ada/libgnat/s-pack03.ads、gcc/ada/libgnat/s-pack05.adb、gcc/ada/libgnat/s-pack05.ads、gcc/ada/libgnat/s-pack06.adb、gcc/ada/libgnat/s-pack06.ads、gcc/ada/libgnat/s-pack07.adb、gcc/ada/libgnat/s-pack07.ads、gcc/ada/libgnat/s-pack09.adb、gcc/ada/libgnat/s-pack09.ads、gcc/ada/libgnat/s-pack10.adb、gcc/ada/libgnat/s-pack10.ads、gcc/ada/libgnat/s-pack100.adb、gcc/ada/libgnat/s-pack100.ads、gcc/ada/libgnat/s-pack101.adb、gcc/ada/libgnat/s-pack101.ads、gcc/ada/libgnat/s-pack102.adb、gcc/ada/libgnat/s-pack102.ads、gcc/ada/libgnat/s-pack103.adb、gcc/ada/libgnat/s-pack103.ads、gcc/ada/libgnat/s-pack104.adb、gcc/ada/libgnat/s-pack104.ads、gcc/ada/libgnat/s-pack105.adb、gcc/ada/libgnat/s-pack105.ads、gcc/ada/libgnat/s-pack106.adb、gcc/ada/libgnat/s-pack106.ads、gcc/ada/libgnat/s-pack107.adb、gcc/ada/libgnat/s-pack107.ads、gcc/ada/libgnat/s-pack108.adb、gcc/ada/libgnat/s-pack108.ads、gcc/ada/libgnat/s-pack109.adb、gcc/ada/libgnat/s-pack109.ads、gcc/ada/libgnat/s-pack11.adb、gcc/ada/libgnat/s-pack11.ads、gcc/ada/libgnat/s-pack110.adb、gcc/ada/libgnat/s-pack110.ads、gcc/ada/libgnat/s-pack111.adb、gcc/ada/libgnat/s-pack111.ads、gcc/ada/libgnat/s-pack112.adb、gcc/ada/libgnat/s-pack112.ads、gcc/ada/libgnat/s-pack113.adb、gcc/ada/libgnat/s-pack113.ads、gcc/ada/libgnat/s-pack114.adb、gcc/ada/libgnat/s-pack114.ads、gcc/ada/libgnat/s-pack115.adb、gcc/ada/libgnat/s-pack115.ads、gcc/ada/libgnat/s-pack116.adb、gcc/ada/libgnat/s-pack116.ads、gcc/ada/libgnat/s-pack117.adb、gcc/ada/libgnat/s-pack117.ads、gcc/ada/libgnat/s-pack118.adb、gcc/ada/libgnat/s-pack118.ads、gcc/ada/libgnat/s-pack119.adb、gcc/ada/libgnat/s-pack119.ads、gcc/ada/libgnat/s-pack12.adb、gcc/ada/libgnat/s-pack12.ads、gcc/ada/libgnat/s-pack120.adb、gcc/ada/libgnat/s-pack120.ads、gcc/ada/libgnat/s-pack121.adb、gcc/ada/libgnat/s-pack121.ads、gcc/ada/libgnat/s-pack122.adb、gcc/ada/libgnat/s-pack122.ads、gcc/ada/libgnat/s-pack123.adb、gcc/ada/libgnat/s-pack123.ads、gcc/ada/libgnat/s-pack124.adb、gcc/ada/libgnat/s-pack124.ads、gcc/ada/libgnat/s-pack125.adb、gcc/ada/libgnat/s-pack125.ads、gcc/ada/libgnat/s-pack126.adb、gcc/ada/libgnat/s-pack126.ads、gcc/ada/libgnat/s-pack127.adb、gcc/ada/libgnat/s-pack127.ads、gcc/ada/libgnat/s-pack13.adb、gcc/ada/libgnat/s-pack13.ads、gcc/ada/libgnat/s-pack14.adb、gcc/ada/libgnat/s-pack14.ads、gcc/ada/libgnat/s-pack15.adb、gcc/ada/libgnat/s-pack15.ads、gcc/ada/libgnat/s-pack17.adb、gcc/ada/libgnat/s-pack17.ads、gcc/ada/libgnat/s-pack18.adb、gcc/ada/libgnat/s-pack18.ads、gcc/ada/libgnat/s-pack19.adb、gcc/ada/libgnat/s-pack19.ads、gcc/ada/libgnat/s-pack20.adb、gcc/ada/libgnat/s-pack20.ads、gcc/ada/libgnat/s-pack21.adb、gcc/ada/libgnat/s-pack21.ads、gcc/ada/libgnat/s-pack22.adb、gcc/ada/libgnat/s-pack22.ads、gcc/ada/libgnat/s-pack23.adb、gcc/ada/libgnat/s-pack23.ads、gcc/ada/libgnat/s-pack24.adb、gcc/ada/libgnat/s-pack24.ads、gcc/ada/libgnat/s-pack25.adb、gcc/ada/libgnat/s-pack25.ads、gcc/ada/libgnat/s-pack26.adb、gcc/ada/libgnat/s-pack26.ads、gcc/ada/libgnat/s-pack27.adb、gcc/ada/libgnat/s-pack27.ads、gcc/ada/libgnat/s-pack28.adb、gcc/ada/libgnat/s-pack28.ads、gcc/ada/libgnat/s-pack29.adb、gcc/ada/libgnat/s-pack29.ads、gcc/ada/libgnat/s-pack30.adb、gcc/ada/libgnat/s-pack30.ads、gcc/ada/libgnat/s-pack31.adb、gcc/ada/libgnat/s-pack31.ads、gcc/ada/libgnat/s-pack33.adb、gcc/ada/libgnat/s-pack33.ads、gcc/ada/libgnat/s-pack34.adb、gcc/ada/libgnat/s-pack34.ads、gcc/ada/libgnat/s-pack35.adb、gcc/ada/libgnat/s-pack35.ads、gcc/ada/libgnat/s-pack36.adb、gcc/ada/libgnat/s-pack36.ads、gcc/ada/libgnat/s-pack37.adb、gcc/ada/libgnat/s-pack37.ads、gcc/ada/libgnat/s-pack38.adb、gcc/ada/libgnat/s-pack38.ads、gcc/ada/libgnat/s-pack39.adb、gcc/ada/libgnat/s-pack39.ads、gcc/ada/libgnat/s-pack40.adb、gcc/ada/libgnat/s-pack40.ads、gcc/ada/libgnat/s-pack41.adb、gcc/ada/libgnat/s-pack41.ads、gcc/ada/libgnat/s-pack42.adb、gcc/ada/libgnat/s-pack42.ads、gcc/ada/libgnat/s-pack43.adb、gcc/ada/libgnat/s-pack43.ads、gcc/ada/libgnat/s-pack44.adb、gcc/ada/libgnat/s-pack44.ads、gcc/ada/libgnat/s-pack45.adb、gcc/ada/libgnat/s-pack45.ads、gcc/ada/libgnat/s-pack46.adb、gcc/ada/libgnat/s-pack46.ads、gcc/ada/libgnat/s-pack47.adb、gcc/ada/libgnat/s-pack47.ads、gcc/ada/libgnat/s-pack48.adb、gcc/ada/libgnat/s-pack48.ads、gcc/ada/libgnat/s-pack49.adb、gcc/ada/libgnat/s-pack49.ads、gcc/ada/libgnat/s-pack50.adb、gcc/ada/libgnat/s-pack50.ads、gcc/ada/libgnat/s-pack51.adb、gcc/ada/libgnat/s-pack51.ads、gcc/ada/libgnat/s-pack52.adb、gcc/ada/libgnat/s-pack52.ads、gcc/ada/libgnat/s-pack53.adb、gcc/ada/libgnat/s-pack53.ads、gcc/ada/libgnat/s-pack54.adb、gcc/ada/libgnat/s-pack54.ads、gcc/ada/libgnat/s-pack55.adb、gcc/ada/libgnat/s-pack55.ads、gcc/ada/libgnat/s-pack56.adb、gcc/ada/libgnat/s-pack56.ads、gcc/ada/libgnat/s-pack57.adb、gcc/ada/libgnat/s-pack57.ads、gcc/ada/libgnat/s-pack58.adb、gcc/ada/libgnat/s-pack58.ads、gcc/ada/libgnat/s-pack59.adb、gcc/ada/libgnat/s-pack59.ads、gcc/ada/libgnat/s-pack60.adb、gcc/ada/libgnat/s-pack60.ads、gcc/ada/libgnat/s-pack61.adb、gcc/ada/libgnat/s-pack61.ads、gcc/ada/libgnat/s-pack62.adb、gcc/ada/libgnat/s-pack62.ads、gcc/ada/libgnat/s-pack63.adb、gcc/ada/libgnat/s-pack63.ads、gcc/ada/libgnat/s-pack65.adb、gcc/ada/libgnat/s-pack65.ads、gcc/ada/libgnat/s-pack66.adb、gcc/ada/libgnat/s-pack66.ads、gcc/ada/libgnat/s-pack67.adb、gcc/ada/libgnat/s-pack67.ads、gcc/ada/libgnat/s-pack68.adb、gcc/ada/libgnat/s-pack68.ads、gcc/ada/libgnat/s-pack69.adb、gcc/ada/libgnat/s-pack69.ads、gcc/ada/libgnat/s-pack70.adb、gcc/ada/libgnat/s-pack70.ads、gcc/ada/libgnat/s-pack71.adb、gcc/ada/libgnat/s-pack71.ads、gcc/ada/libgnat/s-pack72.adb、gcc/ada/libgnat/s-pack72.ads、gcc/ada/libgnat/s-pack73.adb、gcc/ada/libgnat/s-pack73.ads、gcc/ada/libgnat/s-pack74.adb、gcc/ada/libgnat/s-pack74.ads、gcc/ada/libgnat/s-pack75.adb、gcc/ada/libgnat/s-pack75.ads、gcc/ada/libgnat/s-pack76.adb、gcc/ada/libgnat/s-pack76.ads、gcc/ada/libgnat/s-pack77.adb、gcc/ada/libgnat/s-pack77.ads、gcc/ada/libgnat/s-pack78.adb、gcc/ada/libgnat/s-pack78.ads、gcc/ada/libgnat/s-pack79.adb、gcc/ada/libgnat/s-pack79.ads、gcc/ada/libgnat/s-pack80.adb、gcc/ada/libgnat/s-pack80.ads、gcc/ada/libgnat/s-pack81.adb、gcc/ada/libgnat/s-pack81.ads、gcc/ada/libgnat/s-pack82.adb、gcc/ada/libgnat/s-pack82.ads、gcc/ada/libgnat/s-pack83.adb、gcc/ada/libgnat/s-pack83.ads、gcc/ada/libgnat/s-pack84.adb、gcc/ada/libgnat/s-pack84.ads、gcc/ada/libgnat/s-pack85.adb、gcc/ada/libgnat/s-pack85.ads、gcc/ada/libgnat/s-pack86.adb、gcc/ada/libgnat/s-pack86.ads、gcc/ada/libgnat/s-pack87.adb、gcc/ada/libgnat/s-pack87.ads、gcc/ada/libgnat/s-pack88.adb、gcc/ada/libgnat/s-pack88.ads、gcc/ada/libgnat/s-pack89.adb、gcc/ada/libgnat/s-pack89.ads、gcc/ada/libgnat/s-pack90.adb、gcc/ada/libgnat/s-pack90.ads、gcc/ada/libgnat/s-pack91.adb、gcc/ada/libgnat/s-pack91.ads、gcc/ada/libgnat/s-pack92.adb、gcc/ada/libgnat/s-pack92.ads、gcc/ada/libgnat/s-pack93.adb、gcc/ada/libgnat/s-pack93.ads、gcc/ada/libgnat/s-pack94.adb、gcc/ada/libgnat/s-pack94.ads、gcc/ada/libgnat/s-pack95.adb、gcc/ada/libgnat/s-pack95.ads、gcc/ada/libgnat/s-pack96.adb、gcc/ada/libgnat/s-pack96.ads、gcc/ada/libgnat/s-pack97.adb、gcc/ada/libgnat/s-pack97.ads、gcc/ada/libgnat/s-pack98.adb、gcc/ada/libgnat/s-pack98.ads、gcc/ada/libgnat/s-pack99.adb、gcc/ada/libgnat/s-pack99.ads、gcc/ada/libgnat/s-parame.adb、gcc/ada/libgnat/s-parame.ads、gcc/ada/libgnat/s-parame\_\_aarch64-linux.adb、gcc/ada/libgnat/s-parame\_\_hpux.ads、gcc/ada/libgnat/s-parame\_\_qnx.adb、gcc/ada/libgnat/s-parame\_\_rtems.adb、gcc/ada/libgnat/s-parame\_\_vxworks.adb、gcc/ada/libgnat/s-parame\_\_vxworks.ads、gcc/ada/libgnat/s-parint.adb、gcc/ada/libgnat/s-parint.ads、gcc/ada/libgnat/s-pehage.adb、gcc/ada/libgnat/s-pehage.ads、gcc/ada/libgnat/s-pooglo.adb、gcc/ada/libgnat/s-pooglo.ads、gcc/ada/libgnat/s-pooloc.adb、gcc/ada/libgnat/s-pooloc.ads、gcc/ada/libgnat/s-poosiz.adb、gcc/ada/libgnat/s-powllf.ads、gcc/ada/libgnat/s-purexc.ads、gcc/ada/libgnat/s-putima.adb、gcc/ada/libgnat/s-putima.ads、gcc/ada/libgnat/s-rannum.adb、gcc/ada/libgnat/s-rannum.ads、gcc/ada/libgnat/s-ransee.adb、gcc/ada/libgnat/s-ransee.ads、gcc/ada/libgnat/s-resfil.adb、gcc/ada/libgnat/s-resfil.ads、gcc/ada/libgnat/s-restri.adb、gcc/ada/libgnat/s-restri.ads、gcc/ada/libgnat/s-rident.ads、gcc/ada/libgnat/s-rpc.adb、gcc/ada/libgnat/s-rpc.ads、gcc/ada/libgnat/s-scaval.adb、gcc/ada/libgnat/s-scaval.ads、gcc/ada/libgnat/s-scaval\_\_128.adb、gcc/ada/libgnat/s-scaval\_\_128.ads、gcc/ada/libgnat/s-secsta.adb、gcc/ada/libgnat/s-secsta.ads、gcc/ada/libgnat/s-secsta\_\_cheri.adb、gcc/ada/libgnat/s-sequio.adb、gcc/ada/libgnat/s-shasto.adb、gcc/ada/libgnat/s-shasto.ads、gcc/ada/libgnat/s-soflin.adb、gcc/ada/libgnat/s-soflin.ads、gcc/ada/libgnat/s-soliin.adb、gcc/ada/libgnat/s-soliin.ads、gcc/ada/libgnat/s-spsufi.adb、gcc/ada/libgnat/s-spsufi.ads、gcc/ada/libgnat/s-stache.adb、gcc/ada/libgnat/s-stache.ads、gcc/ada/libgnat/s-stalib.adb、gcc/ada/libgnat/s-stalib.ads、gcc/ada/libgnat/s-statxd.adb、gcc/ada/libgnat/s-statxd.ads、gcc/ada/libgnat/s-stchop.adb、gcc/ada/libgnat/s-stchop.ads、gcc/ada/libgnat/s-stchop\_\_limit.ads、gcc/ada/libgnat/s-stchop\_\_vxworks.adb、gcc/ada/libgnat/s-stoele.adb、gcc/ada/libgnat/s-stoele.ads、gcc/ada/libgnat/s-stopoo.adb、gcc/ada/libgnat/s-stopoo.ads、gcc/ada/libgnat/s-stposu.adb、gcc/ada/libgnat/s-stposu.ads、gcc/ada/libgnat/s-stratt.adb、gcc/ada/libgnat/s-stratt.ads、gcc/ada/libgnat/s-stratt\_\_cheri.adb、gcc/ada/libgnat/s-strcom.adb、gcc/ada/libgnat/s-strcom.ads、gcc/ada/libgnat/s-strhas.adb、gcc/ada/libgnat/s-strhas.ads、gcc/ada/libgnat/s-string.adb、gcc/ada/libgnat/s-string.ads、gcc/ada/libgnat/s-ststop.adb、gcc/ada/libgnat/s-ststop.ads、gcc/ada/libgnat/s-traceb.adb、gcc/ada/libgnat/s-traceb.ads、gcc/ada/libgnat/s-traent.adb、gcc/ada/libgnat/s-traent.ads、gcc/ada/libgnat/s-unstyp.ads、gcc/ada/libgnat/s-utf\_32.adb、gcc/ada/libgnat/s-utf\_32.ads、gcc/ada/libgnat/s-valboo.adb、gcc/ada/libgnat/s-valboo.ads、gcc/ada/libgnat/s-valcha.adb、gcc/ada/libgnat/s-valcha.ads、gcc/ada/libgnat/s-valint.adb、gcc/ada/libgnat/s-valint.ads、gcc/ada/libgnat/s-vallli.adb、gcc/ada/libgnat/s-vallli.ads、gcc/ada/libgnat/s-valllli.ads、gcc/ada/libgnat/s-vallllu.ads、gcc/ada/libgnat/s-valllu.adb、gcc/ada/libgnat/s-valllu.ads、gcc/ada/libgnat/s-valrea.adb、gcc/ada/libgnat/s-valrea.ads、gcc/ada/libgnat/s-valuei.adb、gcc/ada/libgnat/s-valuei.ads、gcc/ada/libgnat/s-valueu.adb、gcc/ada/libgnat/s-valueu.ads、gcc/ada/libgnat/s-valuns.adb、gcc/ada/libgnat/s-valuns.ads、gcc/ada/libgnat/s-valuti.adb、gcc/ada/libgnat/s-valuti.ads、gcc/ada/libgnat/s-valwch.adb、gcc/ada/libgnat/s-valwch.ads、gcc/ada/libgnat/s-veboop.adb、gcc/ada/libgnat/s-veboop.ads、gcc/ada/libgnat/s-vector.ads、gcc/ada/libgnat/s-vercon.adb、gcc/ada/libgnat/s-vercon.ads、gcc/ada/libgnat/s-wchcnv.adb、gcc/ada/libgnat/s-wchcnv.ads、gcc/ada/libgnat/s-wchcon.adb、gcc/ada/libgnat/s-wchcon.ads、gcc/ada/libgnat/s-wchjis.adb、gcc/ada/libgnat/s-wchjis.ads、gcc/ada/libgnat/s-wchstw.adb、gcc/ada/libgnat/s-wchstw.ads、gcc/ada/libgnat/s-wchwts.adb、gcc/ada/libgnat/s-wchwts.ads、gcc/ada/libgnat/s-widboo.adb、gcc/ada/libgnat/s-widboo.ads、gcc/ada/libgnat/s-widcha.adb、gcc/ada/libgnat/s-widcha.ads、gcc/ada/libgnat/s-widenu.adb、gcc/ada/libgnat/s-widenu.ads、gcc/ada/libgnat/s-widint.ads、gcc/ada/libgnat/s-widlli.adb、gcc/ada/libgnat/s-widlli.ads、gcc/ada/libgnat/s-widllli.ads、gcc/ada/libgnat/s-widlllu.ads、gcc/ada/libgnat/s-widllu.adb、gcc/ada/libgnat/s-widllu.ads、gcc/ada/libgnat/s-widthi.adb、gcc/ada/libgnat/s-widthi.ads、gcc/ada/libgnat/s-widthu.adb、gcc/ada/libgnat/s-widthu.ads、gcc/ada/libgnat/s-widuns.ads、gcc/ada/libgnat/s-widwch.adb、gcc/ada/libgnat/s-widwch.ads、gcc/ada/libgnat/s-win32.ads、gcc/ada/libgnat/s-wwdcha.adb、gcc/ada/libgnat/s-wwdcha.ads、gcc/ada/libgnat/s-wwdenu.adb、gcc/ada/libgnat/s-wwdenu.ads、gcc/ada/libgnat/s-wwdwch.adb、gcc/ada/libgnat/s-wwdwch.ads、gcc/ada/libgnat/system-aix.ads、gcc/ada/libgnat/system-darwin-arm.ads、gcc/ada/libgnat/system-darwin-ppc.ads、gcc/ada/libgnat/system-darwin-x86.ads、gcc/ada/libgnat/system-djgpp.ads、gcc/ada/libgnat/system-dragonfly-x86\_64.ads、gcc/ada/libgnat/system-freebsd.ads、gcc/ada/libgnat/system-gnu.ads、gcc/ada/libgnat/system-hpux-ia64.ads、gcc/ada/libgnat/system-hpux.ads、gcc/ada/libgnat/system-linux-alpha.ads、gcc/ada/libgnat/system-linux-arm.ads、gcc/ada/libgnat/system-linux-hppa.ads、gcc/ada/libgnat/system-linux-ia64.ads、gcc/ada/libgnat/system-linux-loongarch.ads、gcc/ada/libgnat/system-linux-m68k.ads、gcc/ada/libgnat/system-linux-mips.ads、gcc/ada/libgnat/system-linux-ppc.ads、gcc/ada/libgnat/system-linux-riscv.ads、gcc/ada/libgnat/system-linux-s390.ads、gcc/ada/libgnat/system-linux-sh4.ads、gcc/ada/libgnat/system-linux-sparc.ads、gcc/ada/libgnat/system-linux-x86.ads、gcc/ada/libgnat/system-lynxos178-ppc.ads、gcc/ada/libgnat/system-lynxos178-x86.ads、gcc/ada/libgnat/system-mingw.ads、gcc/ada/libgnat/system-qnx-arm.ads、gcc/ada/libgnat/system-rtems.ads、gcc/ada/libgnat/system-solaris-sparc.ads、gcc/ada/libgnat/system-solaris-x86.ads、gcc/ada/libgnat/system-vxworks-ppc-kernel.ads、gcc/ada/libgnat/system-vxworks-ppc-rtp-smp.ads、gcc/ada/libgnat/system-vxworks-ppc-rtp.ads、gcc/ada/libgnat/system-vxworks7-aarch64-rtp-smp.ads、gcc/ada/libgnat/system-vxworks7-aarch64.ads、gcc/ada/libgnat/system-vxworks7-arm-rtp-smp.ads、gcc/ada/libgnat/system-vxworks7-arm.ads、gcc/ada/libgnat/system-vxworks7-ppc-kernel.ads、gcc/ada/libgnat/system-vxworks7-ppc-rtp-smp.ads、gcc/ada/libgnat/system-vxworks7-ppc64-kernel.ads、gcc/ada/libgnat/system-vxworks7-ppc64-rtp-smp.ads、gcc/ada/libgnat/system-vxworks7-x86-kernel.ads、gcc/ada/libgnat/system-vxworks7-x86-rtp-smp.ads、gcc/ada/libgnat/system-vxworks7-x86\_64-kernel.ads、gcc/ada/libgnat/system-vxworks7-x86\_64-rtp-smp.ads、gcc/ada/libgnat/unchconv.ads、gcc/ada/link.c、gcc/ada/live.adb、gcc/ada/live.ads、gcc/ada/local\_restrict.adb、gcc/ada/local\_restrict.ads、gcc/ada/make.adb、gcc/ada/make.ads、gcc/ada/make\_util.adb、gcc/ada/make\_util.ads、gcc/ada/makeusg.adb、gcc/ada/makeusg.ads、gcc/ada/mdll-fil.adb、gcc/ada/mdll-fil.ads、gcc/ada/mdll-utl.adb、gcc/ada/mdll-utl.ads、gcc/ada/mdll.adb、gcc/ada/mdll.ads、gcc/ada/mingw32.h、gcc/ada/mkdir.c、gcc/ada/mutably\_tagged.adb、gcc/ada/mutably\_tagged.ads、gcc/ada/namet-sp.ads、gcc/ada/namet.adb、gcc/ada/namet.ads、gcc/ada/nlists.adb、gcc/ada/nlists.ads、gcc/ada/opt.adb、gcc/ada/opt.ads、gcc/ada/osint-b.adb、gcc/ada/osint-b.ads、gcc/ada/osint-c.adb、gcc/ada/osint-c.ads、gcc/ada/osint-l.adb、gcc/ada/osint-l.ads、gcc/ada/osint-m.adb、gcc/ada/osint-m.ads、gcc/ada/osint.adb、gcc/ada/osint.ads、gcc/ada/output.adb、gcc/ada/output.ads、gcc/ada/par-ch10.adb、gcc/ada/par-ch11.adb、gcc/ada/par-ch12.adb、gcc/ada/par-ch13.adb、gcc/ada/par-ch2.adb、gcc/ada/par-ch3.adb、gcc/ada/par-ch4.adb、gcc/ada/par-ch5.adb、gcc/ada/par-ch6.adb、gcc/ada/par-ch7.adb、gcc/ada/par-ch8.adb、gcc/ada/par-ch9.adb、gcc/ada/par-endh.adb、gcc/ada/par-labl.adb、gcc/ada/par-load.adb、gcc/ada/par-prag.adb、gcc/ada/par-sync.adb、gcc/ada/par-tchk.adb、gcc/ada/par-util.adb、gcc/ada/par.adb、gcc/ada/par.ads、gcc/ada/par\_sco.adb、gcc/ada/par\_sco.ads、gcc/ada/pprint.adb、gcc/ada/pprint.ads、gcc/ada/prep.adb、gcc/ada/prep.ads、gcc/ada/prepcomp.adb、gcc/ada/prepcomp.ads、gcc/ada/put\_scos.adb、gcc/ada/put\_scos.ads、gcc/ada/raise.h、gcc/ada/repinfo-input.adb、gcc/ada/repinfo-input.ads、gcc/ada/repinfo.adb、gcc/ada/repinfo.ads、gcc/ada/repinfo.h、gcc/ada/restrict.adb、gcc/ada/restrict.ads、gcc/ada/rident.ads、gcc/ada/rtsfind.adb、gcc/ada/rtsfind.ads、gcc/ada/runtime.h、gcc/ada/s-oscons-tmplt.c、gcc/ada/s-pack.adb.tmpl、gcc/ada/s-pack.ads.tmpl、gcc/ada/scans.adb、gcc/ada/scans.ads、gcc/ada/scil\_ll.adb、gcc/ada/scil\_ll.ads、gcc/ada/scn.adb、gcc/ada/scn.ads、gcc/ada/scng.adb、gcc/ada/scng.ads、gcc/ada/scos.adb、gcc/ada/scos.ads、gcc/ada/sdefault.ads、gcc/ada/seh\_init.c、gcc/ada/sem.adb、gcc/ada/sem.ads、gcc/ada/sem\_aggr.adb、gcc/ada/sem\_aggr.ads、gcc/ada/sem\_attr.adb、gcc/ada/sem\_attr.ads、gcc/ada/sem\_aux.adb、gcc/ada/sem\_aux.ads、gcc/ada/sem\_case.adb、gcc/ada/sem\_case.ads、gcc/ada/sem\_cat.adb、gcc/ada/sem\_cat.ads、gcc/ada/sem\_ch10.adb、gcc/ada/sem\_ch10.ads、gcc/ada/sem\_ch11.adb、gcc/ada/sem\_ch11.ads、gcc/ada/sem\_ch12.adb、gcc/ada/sem\_ch12.ads、gcc/ada/sem\_ch13.adb、gcc/ada/sem\_ch13.ads、gcc/ada/sem\_ch2.adb、gcc/ada/sem\_ch2.ads、gcc/ada/sem\_ch3.adb、gcc/ada/sem\_ch3.ads、gcc/ada/sem\_ch4.adb、gcc/ada/sem\_ch4.ads、gcc/ada/sem\_ch5.adb、gcc/ada/sem\_ch5.ads、gcc/ada/sem\_ch6.adb、gcc/ada/sem\_ch6.ads、gcc/ada/sem\_ch7.adb、gcc/ada/sem\_ch7.ads、gcc/ada/sem\_ch8.adb、gcc/ada/sem\_ch8.ads、gcc/ada/sem\_ch9.adb、gcc/ada/sem\_ch9.ads、gcc/ada/sem\_dim.adb、gcc/ada/sem\_dim.ads、gcc/ada/sem\_disp.adb、gcc/ada/sem\_disp.ads、gcc/ada/sem\_dist.adb、gcc/ada/sem\_dist.ads、gcc/ada/sem\_elab.adb、gcc/ada/sem\_elab.ads、gcc/ada/sem\_elim.adb、gcc/ada/sem\_elim.ads、gcc/ada/sem\_eval.adb、gcc/ada/sem\_eval.ads、gcc/ada/sem\_intr.adb、gcc/ada/sem\_intr.ads、gcc/ada/sem\_mech.adb、gcc/ada/sem\_mech.ads、gcc/ada/sem\_prag.adb、gcc/ada/sem\_prag.ads、gcc/ada/sem\_res.adb、gcc/ada/sem\_res.ads、gcc/ada/sem\_scil.adb、gcc/ada/sem\_scil.ads、gcc/ada/sem\_smem.adb、gcc/ada/sem\_smem.ads、gcc/ada/sem\_type.adb、gcc/ada/sem\_type.ads、gcc/ada/sem\_util.adb、gcc/ada/sem\_util.ads、gcc/ada/sem\_warn.adb、gcc/ada/sem\_warn.ads、gcc/ada/set\_targ.adb、gcc/ada/set\_targ.ads、gcc/ada/sfn\_scan.adb、gcc/ada/sfn\_scan.ads、gcc/ada/sigtramp.h、gcc/ada/sinfo-cn.adb、gcc/ada/sinfo-cn.ads、gcc/ada/sinfo-utils.adb、gcc/ada/sinfo-utils.ads、gcc/ada/sinfo.adb、gcc/ada/sinfo.ads、gcc/ada/sinput-c.adb、gcc/ada/sinput-c.ads、gcc/ada/sinput-d.adb、gcc/ada/sinput-d.ads、gcc/ada/sinput-l.adb、gcc/ada/sinput-l.ads、gcc/ada/sinput.adb、gcc/ada/sinput.ads、gcc/ada/snames.adb-tmpl、gcc/ada/snames.ads-tmpl、gcc/ada/snames.h-tmpl、gcc/ada/socket.c、gcc/ada/spark\_xrefs.adb、gcc/ada/spark\_xrefs.ads、gcc/ada/sprint.adb、gcc/ada/sprint.ads、gcc/ada/stand.ads、gcc/ada/stringt.adb、gcc/ada/stringt.ads、gcc/ada/style.adb、gcc/ada/style.ads、gcc/ada/styleg.adb、gcc/ada/styleg.ads、gcc/ada/stylesw.adb、gcc/ada/stylesw.ads、gcc/ada/switch-b.adb、gcc/ada/switch-b.ads、gcc/ada/switch-c.adb、gcc/ada/switch-c.ads、gcc/ada/switch-m.adb、gcc/ada/switch-m.ads、gcc/ada/switch.adb、gcc/ada/switch.ads、gcc/ada/sysdep.c、gcc/ada/table.adb、gcc/ada/table.ads、gcc/ada/targparm.adb、gcc/ada/targparm.ads、gcc/ada/tbuild.adb、gcc/ada/tbuild.ads、gcc/ada/treepr.adb、gcc/ada/treepr.ads、gcc/ada/ttypes.ads、gcc/ada/types.adb、gcc/ada/types.ads、gcc/ada/types.h、gcc/ada/uintp.adb、gcc/ada/uintp.ads、gcc/ada/uname.adb、gcc/ada/uname.ads、gcc/ada/urealp.adb、gcc/ada/urealp.ads、gcc/ada/usage.adb、gcc/ada/usage.ads、gcc/ada/validsw.adb、gcc/ada/validsw.ads、gcc/ada/vx\_stack\_info.c、gcc/ada/warnsw.adb、gcc/ada/warnsw.ads、gcc/ada/widechar.adb、gcc/ada/widechar.ads、gcc/ada/xoscons.adb、gcc/ada/xsnamest.adb、gcc/ada/xutil.adb、gcc/ada/xutil.ads
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### recenter gnat comments

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-05T05:00:08Z
- 作者：Alexandre Oliva；SHA：9c15a3570adba38fad193b0814ed0ef150e5e504
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/9c15a3570adba38fad193b0814ed0ef150e5e504)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:comments、path:gcc/ada/libgnarl/s-linux\_\_riscv.ads、token:riscv
- 涉及文件：contrib/gnat-recenter-boilerplate、gcc/ada/adadecode.c、gcc/ada/adadecode.h、gcc/ada/affinity.c、gcc/ada/argv-lynxos178-raven-cert.c、gcc/ada/argv.c、gcc/ada/aux-io.c、gcc/ada/back\_end.adb、gcc/ada/bindo-augmentors.adb、gcc/ada/bindo-augmentors.ads、gcc/ada/bindo-builders.adb、gcc/ada/bindo-builders.ads、gcc/ada/bindo-diagnostics.adb、gcc/ada/bindo-diagnostics.ads、gcc/ada/bindo-elaborators.adb、gcc/ada/bindo-elaborators.ads、gcc/ada/bindo-graphs.adb、gcc/ada/bindo-graphs.ads、gcc/ada/bindo-units.adb、gcc/ada/bindo-units.ads、gcc/ada/bindo-validators.adb、gcc/ada/bindo-validators.ads、gcc/ada/bindo-writers.adb、gcc/ada/bindo-writers.ads、gcc/ada/bindo.adb、gcc/ada/bindo.ads、gcc/ada/bindusg.adb、gcc/ada/ctrl\_c.c、gcc/ada/einfo-utils.adb、gcc/ada/einfo-utils.ads、gcc/ada/elists.h、gcc/ada/env.c、gcc/ada/errno.c、gcc/ada/erroutc-pretty\_emitter.adb、gcc/ada/erroutc-pretty\_emitter.ads、gcc/ada/exit.c、gcc/ada/exp\_cg.ads、gcc/ada/exp\_put\_image.adb、gcc/ada/exp\_put\_image.ads、gcc/ada/final.c、gcc/ada/gcc-interface/ada-tree.def、gcc/ada/gcc-interface/gadaint.h、gcc/ada/gcc-interface/lang-specs.h、gcc/ada/gcc-interface/targtyps.cc、gcc/ada/gen\_il-gen-gen\_nodes.adb、gcc/ada/gen\_il-main.adb、gcc/ada/gen\_il.adb、gcc/ada/gnatls.ads、gcc/ada/impunit.adb、gcc/ada/indepsw-darwin.adb、gcc/ada/itypes.adb、gcc/ada/libgnarl/a-dispat.adb、gcc/ada/libgnarl/a-dynpri.adb、gcc/ada/libgnarl/a-etgrbu.ads、gcc/ada/libgnarl/a-interr.adb、gcc/ada/libgnarl/a-intnam\_\_aix.ads、gcc/ada/libgnarl/a-intnam\_\_bsd.ads、gcc/ada/libgnarl/a-intnam\_\_darwin.ads、gcc/ada/libgnarl/a-intnam\_\_dummy.ads、gcc/ada/libgnarl/a-intnam\_\_hpux.ads、gcc/ada/libgnarl/a-intnam\_\_linux.ads、gcc/ada/libgnarl/a-intnam\_\_lynxos.ads、gcc/ada/libgnarl/a-intnam\_\_mingw.ads、gcc/ada/libgnarl/a-intnam\_\_qnx.ads、gcc/ada/libgnarl/a-intnam\_\_rtems.ads、gcc/ada/libgnarl/a-intnam\_\_solaris.ads、gcc/ada/libgnarl/a-intnam\_\_vxworks.ads、gcc/ada/libgnarl/a-retide.adb、gcc/ada/libgnarl/a-retide.ads、gcc/ada/libgnarl/a-rttiev.adb、gcc/ada/libgnarl/a-rttiev.ads、gcc/ada/libgnarl/a-tasatt.adb、gcc/ada/libgnarl/a-tasatt.ads、gcc/ada/libgnarl/a-tasini.adb、gcc/ada/libgnarl/a-tasini.ads、gcc/ada/libgnarl/g-boumai.ads、gcc/ada/libgnarl/g-tastus.ads、gcc/ada/libgnarl/g-thread.adb、gcc/ada/libgnarl/s-inmaop\_\_hwint.adb、gcc/ada/libgnarl/s-intman.ads、gcc/ada/libgnarl/s-intman\_\_rtems.ads、gcc/ada/libgnarl/s-intman\_\_vxworks.ads、gcc/ada/libgnarl/s-linux\_\_android-aarch64.ads、gcc/ada/libgnarl/s-linux\_\_android-arm.ads、gcc/ada/libgnarl/s-linux\_\_loongarch.ads、gcc/ada/libgnarl/s-linux\_\_mips.ads、gcc/ada/libgnarl/s-linux\_\_riscv.ads、gcc/ada/libgnarl/s-linux\_\_sparc.ads、gcc/ada/libgnarl/s-osinte\_\_cheribsd.ads、gcc/ada/libgnarl/s-osinte\_\_dragonfly.adb、gcc/ada/libgnarl/s-osinte\_\_dragonfly.ads、gcc/ada/libgnarl/s-osinte\_\_freebsd.adb、gcc/ada/libgnarl/s-osinte\_\_freebsd.ads、gcc/ada/libgnarl/s-osinte\_\_gnu.adb、gcc/ada/libgnarl/s-osinte\_\_hpux.ads、gcc/ada/libgnarl/s-osinte\_\_kfreebsd-gnu.ads、gcc/ada/libgnarl/s-osinte\_\_posix.adb、gcc/ada/libgnarl/s-osinte\_\_qnx.adb、gcc/ada/libgnarl/s-osinte\_\_rtems.ads、gcc/ada/libgnarl/s-osinte\_\_vxworks.adb、gcc/ada/libgnarl/s-osinte\_\_vxworks.ads、gcc/ada/libgnarl/s-proinf.ads、gcc/ada/libgnarl/s-putaim.adb、gcc/ada/libgnarl/s-putaim.ads、gcc/ada/libgnarl/s-qnx.ads、gcc/ada/libgnarl/s-stusta.adb、gcc/ada/libgnarl/s-stusta.ads、gcc/ada/libgnarl/s-tadert.adb、gcc/ada/libgnarl/s-tadert.ads、gcc/ada/libgnarl/s-taenca.adb、gcc/ada/libgnarl/s-taenca.ads、gcc/ada/libgnarl/s-tasinf\_\_linux.adb、gcc/ada/libgnarl/s-tasinf\_\_linux.ads、gcc/ada/libgnarl/s-taspri\_\_dummy.ads、gcc/ada/libgnarl/s-taspri\_\_mingw.ads、gcc/ada/libgnarl/s-taspri\_\_solaris.ads、gcc/ada/libgnarl/s-taspri\_\_vxworks.ads、gcc/ada/libgnarl/s-tasque.adb、gcc/ada/libgnarl/s-tasque.ads、gcc/ada/libgnarl/s-tasres.ads、gcc/ada/libgnarl/s-tataat.adb、gcc/ada/libgnarl/s-tataat.ads、gcc/ada/libgnarl/s-tpoaal.adb、gcc/ada/libgnarl/s-tpoben.adb、gcc/ada/libgnarl/s-tpoben.ads、gcc/ada/libgnarl/s-tpobmu.adb、gcc/ada/libgnarl/s-tpobmu.ads、gcc/ada/libgnarl/s-tpopsp\_\_posix-foreign.adb、gcc/ada/libgnarl/s-tpopsp\_\_solaris.adb、gcc/ada/libgnarl/s-tpopsp\_\_tls.adb、gcc/ada/libgnarl/s-tporft.adb、gcc/ada/libgnarl/s-tposen.adb、gcc/ada/libgnarl/s-vxwext.adb、gcc/ada/libgnarl/s-vxwext.ads、gcc/ada/libgnarl/s-vxwext\_\_kernel-smp.adb、gcc/ada/libgnarl/s-vxwext\_\_kernel.adb、gcc/ada/libgnarl/s-vxwext\_\_kernel.ads、gcc/ada/libgnarl/s-vxwext\_\_rtp-smp.adb、gcc/ada/libgnarl/s-vxwext\_\_rtp.adb、gcc/ada/libgnarl/s-vxwext\_\_rtp.ads、gcc/ada/libgnarl/s-vxwork\_\_aarch64.ads、gcc/ada/libgnarl/s-vxwork\_\_arm.ads、gcc/ada/libgnarl/s-vxwork\_\_ppc.ads、gcc/ada/libgnarl/s-vxwork\_\_x86.ads、gcc/ada/libgnat/a-assert.ads、gcc/ada/libgnat/a-calcon.adb、gcc/ada/libgnat/a-cbdlli.adb、gcc/ada/libgnat/a-cbdlli.ads、gcc/ada/libgnat/a-cbmutr.adb、gcc/ada/libgnat/a-cbmutr.ads、gcc/ada/libgnat/a-cbprqu.adb、gcc/ada/libgnat/a-cbsyqu.adb、gcc/ada/libgnat/a-cgaaso.adb、gcc/ada/libgnat/a-cgaaso.ads、gcc/ada/libgnat/a-cimutr.adb、gcc/ada/libgnat/a-cimutr.ads、gcc/ada/libgnat/a-ciorma.adb、gcc/ada/libgnat/a-ciorma.ads、gcc/ada/libgnat/a-ciorse.adb、gcc/ada/libgnat/a-ciorse.ads、gcc/ada/libgnat/a-coboho.adb、gcc/ada/libgnat/a-coboho.ads、gcc/ada/libgnat/a-cogeso.adb、gcc/ada/libgnat/a-cogeso.ads、gcc/ada/libgnat/a-colire.adb、gcc/ada/libgnat/a-colire.ads、gcc/ada/libgnat/a-conhel.adb、gcc/ada/libgnat/a-conhel.ads、gcc/ada/libgnat/a-cuprqu.adb、gcc/ada/libgnat/a-cusyqu.adb、gcc/ada/libgnat/a-decima\_\_128.ads、gcc/ada/libgnat/a-envvar.adb、gcc/ada/libgnat/a-envvar.ads、gcc/ada/libgnat/a-nbnbin.adb、gcc/ada/libgnat/a-nbnbin\_\_gmp.adb、gcc/ada/libgnat/a-nbnbre.adb、gcc/ada/libgnat/a-nbnbre.ads、gcc/ada/libgnat/a-ngcoar.adb、gcc/ada/libgnat/a-sbecin.adb、gcc/ada/libgnat/a-sbecin.ads、gcc/ada/libgnat/a-sbhcin.adb、gcc/ada/libgnat/a-sbhcin.ads、gcc/ada/libgnat/a-sblcin.adb、gcc/ada/libgnat/a-sblcin.ads、gcc/ada/libgnat/a-sfecin.ads、gcc/ada/libgnat/a-sfhcin.ads、gcc/ada/libgnat/a-sflcin.ads、gcc/ada/libgnat/a-stboha.adb、gcc/ada/libgnat/a-stboha.ads、gcc/ada/libgnat/a-stbubo.adb、gcc/ada/libgnat/a-stbubo.ads、gcc/ada/libgnat/a-stbufi.adb、gcc/ada/libgnat/a-stbufi.ads、gcc/ada/libgnat/a-stbufo.adb、gcc/ada/libgnat/a-stbufo.ads、gcc/ada/libgnat/a-stbuun.adb、gcc/ada/libgnat/a-stbuut.adb、gcc/ada/libgnat/a-stbuut.ads、gcc/ada/libgnat/a-stfiha.ads、gcc/ada/libgnat/a-stream.adb、gcc/ada/libgnat/a-strhas.adb、gcc/ada/libgnat/a-strhas.ads、gcc/ada/libgnat/a-strsto.ads、gcc/ada/libgnat/a-ststbo.adb、gcc/ada/libgnat/a-ststbo.ads、gcc/ada/libgnat/a-ststun.adb、gcc/ada/libgnat/a-ststun.ads、gcc/ada/libgnat/a-sttebu.adb、gcc/ada/libgnat/a-stuten.adb、gcc/ada/libgnat/a-stzhas.adb、gcc/ada/libgnat/a-suecin.adb、gcc/ada/libgnat/a-suecin.ads、gcc/ada/libgnat/a-suenst.ads、gcc/ada/libgnat/a-suhcin.adb、gcc/ada/libgnat/a-suhcin.ads、gcc/ada/libgnat/a-sulcin.adb、gcc/ada/libgnat/a-sulcin.ads、gcc/ada/libgnat/a-swbwha.adb、gcc/ada/libgnat/a-swbwha.ads、gcc/ada/libgnat/a-swfwha.ads、gcc/ada/libgnat/a-szbzha.adb、gcc/ada/libgnat/a-szbzha.ads、gcc/ada/libgnat/a-szfzha.ads、gcc/ada/libgnat/a-tideio\_\_128.adb、gcc/ada/libgnat/a-tifiau.adb、gcc/ada/libgnat/a-tifiau.ads、gcc/ada/libgnat/a-tifiio\_\_128.adb、gcc/ada/libgnat/a-tirsfi.adb、gcc/ada/libgnat/a-tirsfi.ads、gcc/ada/libgnat/a-undesu.adb、gcc/ada/libgnat/a-wrstfi.adb、gcc/ada/libgnat/a-wrstfi.ads、gcc/ada/libgnat/a-wtdeio\_\_128.adb、gcc/ada/libgnat/a-wtfiau.adb、gcc/ada/libgnat/a-wtfiau.ads、gcc/ada/libgnat/a-wtfiio\_\_128.adb、gcc/ada/libgnat/a-wtmoio.adb、gcc/ada/libgnat/a-wtmoio\_\_128.adb、gcc/ada/libgnat/a-zrstfi.adb、gcc/ada/libgnat/a-zrstfi.ads、gcc/ada/libgnat/a-ztdeio\_\_128.adb、gcc/ada/libgnat/a-ztfiau.adb、gcc/ada/libgnat/a-ztfiau.ads、gcc/ada/libgnat/a-ztfiio\_\_128.adb、gcc/ada/libgnat/a-zzboio.adb、gcc/ada/libgnat/a-zzboio.ads、gcc/ada/libgnat/g-altcon.ads、gcc/ada/libgnat/g-alveop.adb、gcc/ada/libgnat/g-binenv.adb、gcc/ada/libgnat/g-binenv.ads、gcc/ada/libgnat/g-binsea.adb、gcc/ada/libgnat/g-binsea.ads、gcc/ada/libgnat/g-brapre.ads、gcc/ada/libgnat/g-c\_time.ads、gcc/ada/libgnat/g-cgi.adb、gcc/ada/libgnat/g-cppexc.adb、gcc/ada/libgnat/g-cppexc.ads、gcc/ada/libgnat/g-ctrl\_c.adb、gcc/ada/libgnat/g-ctrl\_c.ads、gcc/ada/libgnat/g-curexc.ads、gcc/ada/libgnat/g-debpoo.adb、gcc/ada/libgnat/g-debpoo.ads、gcc/ada/libgnat/g-deutst.ads、gcc/ada/libgnat/g-encstr.adb、gcc/ada/libgnat/g-enutst.ads、gcc/ada/libgnat/g-excact.adb、gcc/ada/libgnat/g-excact.ads、gcc/ada/libgnat/g-exctra.adb、gcc/ada/libgnat/g-exctra.ads、gcc/ada/libgnat/g-exptty.adb、gcc/ada/libgnat/g-exptty.ads、gcc/ada/libgnat/g-forstr.ads、gcc/ada/libgnat/g-gfmafu.ads、gcc/ada/libgnat/g-graphs.adb、gcc/ada/libgnat/g-graphs.ads、gcc/ada/libgnat/g-lists.adb、gcc/ada/libgnat/g-lists.ads、gcc/ada/libgnat/g-md5.adb、gcc/ada/libgnat/g-md5.ads、gcc/ada/libgnat/g-pehage.adb、gcc/ada/libgnat/g-regist.adb、gcc/ada/libgnat/g-regpat.adb、gcc/ada/libgnat/g-rewdat.adb、gcc/ada/libgnat/g-rewdat.ads、gcc/ada/libgnat/g-sercom.ads、gcc/ada/libgnat/g-sercom\_\_linux.adb、gcc/ada/libgnat/g-sercom\_\_mingw.adb、gcc/ada/libgnat/g-sestin.ads、gcc/ada/libgnat/g-sets.adb、gcc/ada/libgnat/g-sets.ads、gcc/ada/libgnat/g-sha1.adb、gcc/ada/libgnat/g-sha1.ads、gcc/ada/libgnat/g-sha256.ads、gcc/ada/libgnat/g-sha384.ads、gcc/ada/libgnat/g-sha512.ads、gcc/ada/libgnat/g-shsh32.adb、gcc/ada/libgnat/g-shsh32.ads、gcc/ada/libgnat/g-shsh64.adb、gcc/ada/libgnat/g-shsh64.ads、gcc/ada/libgnat/g-shshco.adb、gcc/ada/libgnat/g-shshco.ads、gcc/ada/libgnat/g-socpol.adb、gcc/ada/libgnat/g-socpol.ads、gcc/ada/libgnat/g-socpol\_\_dummy.adb、gcc/ada/libgnat/g-socpol\_\_dummy.ads、gcc/ada/libgnat/g-sopowa.adb、gcc/ada/libgnat/g-sopowa\_\_mingw.adb、gcc/ada/libgnat/g-sopowa\_\_posix.adb、gcc/ada/libgnat/g-sothco.adb、gcc/ada/libgnat/g-sothco\_\_dummy.adb、gcc/ada/libgnat/g-sothco\_\_dummy.ads、gcc/ada/libgnat/g-spchge.adb、gcc/ada/libgnat/g-spchge.ads、gcc/ada/libgnat/g-spogwa.adb、gcc/ada/libgnat/g-spogwa.ads、gcc/ada/libgnat/g-ssvety.ads、gcc/ada/libgnat/g-sthcso.adb、gcc/ada/libgnat/g-strhas.ads、gcc/ada/libgnat/g-timsta.adb、gcc/ada/libgnat/g-traceb.adb、gcc/ada/libgnat/g-trasym.adb、gcc/ada/libgnat/g-trasym.ads、gcc/ada/libgnat/i-cheri-exceptions.ads、gcc/ada/libgnat/i-cheri.adb、gcc/ada/libgnat/i-cheri.ads、gcc/ada/libgnat/i-vxwoio.adb、gcc/ada/libgnat/i-vxwoio.ads、gcc/ada/libgnat/i-vxwork.ads、gcc/ada/libgnat/i-vxwork\_\_x86.ads、gcc/ada/libgnat/s-addima.ads、gcc/ada/libgnat/s-aoinar.adb、gcc/ada/libgnat/s-aoinar.ads、gcc/ada/libgnat/s-aomoar.adb、gcc/ada/libgnat/s-aomoar.ads、gcc/ada/libgnat/s-aotase.adb、gcc/ada/libgnat/s-aotase.ads、gcc/ada/libgnat/s-arit128.adb、gcc/ada/libgnat/s-arit128.ads、gcc/ada/libgnat/s-arit32.adb、gcc/ada/libgnat/s-arit32.ads、gcc/ada/libgnat/s-atoope.ads、gcc/ada/libgnat/s-atopex.adb、gcc/ada/libgnat/s-atopex.ads、gcc/ada/libgnat/s-atopri.adb、gcc/ada/libgnat/s-atopri.ads、gcc/ada/libgnat/s-atopri\_\_32.ads、gcc/ada/libgnat/s-bignum.ads、gcc/ada/libgnat/s-bitfie.ads、gcc/ada/libgnat/s-bituti.adb、gcc/ada/libgnat/s-bituti.ads、gcc/ada/libgnat/s-boustr.adb、gcc/ada/libgnat/s-boustr.ads、gcc/ada/libgnat/s-conca2.adb、gcc/ada/libgnat/s-conca2.ads、gcc/ada/libgnat/s-conca3.adb、gcc/ada/libgnat/s-conca3.ads、gcc/ada/libgnat/s-conca4.adb、gcc/ada/libgnat/s-conca4.ads、gcc/ada/libgnat/s-conca5.adb、gcc/ada/libgnat/s-conca5.ads、gcc/ada/libgnat/s-conca6.adb、gcc/ada/libgnat/s-conca6.ads、gcc/ada/libgnat/s-conca7.adb、gcc/ada/libgnat/s-conca7.ads、gcc/ada/libgnat/s-conca8.adb、gcc/ada/libgnat/s-conca8.ads、gcc/ada/libgnat/s-conca9.adb、gcc/ada/libgnat/s-conca9.ads、gcc/ada/libgnat/s-dfmkio.ads、gcc/ada/libgnat/s-dfmopr.ads、gcc/ada/libgnat/s-dgmgop.ads、gcc/ada/libgnat/s-diflio.adb、gcc/ada/libgnat/s-diflio.ads、gcc/ada/libgnat/s-diflmk.ads、gcc/ada/libgnat/s-diinio.adb、gcc/ada/libgnat/s-diinio.ads、gcc/ada/libgnat/s-dilomk.ads、gcc/ada/libgnat/s-dimkio.ads、gcc/ada/libgnat/s-dlmkio.ads、gcc/ada/libgnat/s-dlmopr.ads、gcc/ada/libgnat/s-dmotpr.ads、gcc/ada/libgnat/s-dorepr.adb、gcc/ada/libgnat/s-dorepr\_\_fma.adb、gcc/ada/libgnat/s-dorepr\_\_freebsd.adb、gcc/ada/libgnat/s-dourea.adb、gcc/ada/libgnat/s-dourea.ads、gcc/ada/libgnat/s-dwalin.ads、gcc/ada/libgnat/s-elaall.adb、gcc/ada/libgnat/s-elaall.ads、gcc/ada/libgnat/s-excdeb.ads、gcc/ada/libgnat/s-excmac\_\_arm.adb、gcc/ada/libgnat/s-excmac\_\_arm.ads、gcc/ada/libgnat/s-excmac\_\_gcc.adb、gcc/ada/libgnat/s-excmac\_\_gcc.ads、gcc/ada/libgnat/s-exctab.ads、gcc/ada/libgnat/s-exctra.adb、gcc/ada/libgnat/s-exctra.ads、gcc/ada/libgnat/s-exnflt.ads、gcc/ada/libgnat/s-exnlfl.ads、gcc/ada/libgnat/s-expmod.ads、gcc/ada/libgnat/s-exponr.adb、gcc/ada/libgnat/s-exponr.ads、gcc/ada/libgnat/s-ficobl.ads、gcc/ada/libgnat/s-filatt.ads、gcc/ada/libgnat/s-finroo.adb、gcc/ada/libgnat/s-finroo.ads、gcc/ada/libgnat/s-flocon.adb、gcc/ada/libgnat/s-flocon\_\_none.adb、gcc/ada/libgnat/s-fode128.ads、gcc/ada/libgnat/s-fode32.ads、gcc/ada/libgnat/s-fode64.ads、gcc/ada/libgnat/s-fofi128.ads、gcc/ada/libgnat/s-fofi32.ads、gcc/ada/libgnat/s-fofi64.ads、gcc/ada/libgnat/s-fore\_d.adb、gcc/ada/libgnat/s-fore\_d.ads、gcc/ada/libgnat/s-fore\_f.adb、gcc/ada/libgnat/s-fore\_f.ads、gcc/ada/libgnat/s-genbig.ads、gcc/ada/libgnat/s-htable.adb、gcc/ada/libgnat/s-imad32.ads、gcc/ada/libgnat/s-imad64.ads、gcc/ada/libgnat/s-imaged.adb、gcc/ada/libgnat/s-imaged.ads、gcc/ada/libgnat/s-imagef.adb、gcc/ada/libgnat/s-imagef.ads、gcc/ada/libgnat/s-imagen.adb、gcc/ada/libgnat/s-imagen.ads、gcc/ada/libgnat/s-imde128.ads、gcc/ada/libgnat/s-imde32.ads、gcc/ada/libgnat/s-imde64.ads、gcc/ada/libgnat/s-imen16.ads、gcc/ada/libgnat/s-imen32.ads、gcc/ada/libgnat/s-imenu8.ads、gcc/ada/libgnat/s-imfi128.ads、gcc/ada/libgnat/s-imfi32.ads、gcc/ada/libgnat/s-imfi64.ads、gcc/ada/libgnat/s-imgboo.adb、gcc/ada/libgnat/s-imgflt.ads、gcc/ada/libgnat/s-imglfl.ads、gcc/ada/libgnat/s-imgllf.ads、gcc/ada/libgnat/s-imguti.adb、gcc/ada/libgnat/s-imguti.ads、gcc/ada/libgnat/s-oslock\_\_darwin.ads、gcc/ada/libgnat/s-powflt.ads、gcc/ada/libgnat/s-powlfl.ads、gcc/ada/libgnat/s-putima.adb、gcc/ada/libgnat/s-putima.ads、gcc/ada/libgnat/s-rannum.adb、gcc/ada/libgnat/s-regpat.adb、gcc/ada/libgnat/s-retsta.ads、gcc/ada/libgnat/s-sequio.ads、gcc/ada/libgnat/s-shabig.ads、gcc/ada/libgnat/s-soliin.adb、gcc/ada/libgnat/s-soliin.ads、gcc/ada/libgnat/s-stache.adb、gcc/ada/libgnat/s-stache.ads、gcc/ada/libgnat/s-ststop.adb、gcc/ada/libgnat/s-ststop.ads、gcc/ada/libgnat/s-traceb\_\_hpux.adb、gcc/ada/libgnat/s-trasym.adb、gcc/ada/libgnat/s-trasym.ads、gcc/ada/libgnat/s-trasym\_\_dwarf.adb、gcc/ada/libgnat/s-vade128.ads、gcc/ada/libgnat/s-vade32.ads、gcc/ada/libgnat/s-vade64.ads、gcc/ada/libgnat/s-vaen16.ads、gcc/ada/libgnat/s-vaen32.ads、gcc/ada/libgnat/s-vaenu8.ads、gcc/ada/libgnat/s-vafi128.ads、gcc/ada/libgnat/s-vafi32.ads、gcc/ada/libgnat/s-vafi64.ads、gcc/ada/libgnat/s-valflt.ads、gcc/ada/libgnat/s-vallfl.ads、gcc/ada/libgnat/s-valllf.ads、gcc/ada/libgnat/s-valued.adb、gcc/ada/libgnat/s-valued.ads、gcc/ada/libgnat/s-valuef.adb、gcc/ada/libgnat/s-valuef.ads、gcc/ada/libgnat/s-valuen.adb、gcc/ada/libgnat/s-valuen.ads、gcc/ada/libgnat/s-valuer.adb、gcc/ada/libgnat/s-valuer.ads、gcc/ada/locales.c、gcc/ada/mkdir.c、gcc/ada/namet-sp.adb、gcc/ada/namet.h、gcc/ada/nlists.h、gcc/ada/raise-gcc.c、gcc/ada/raise.c、gcc/ada/rtfinal.c、gcc/ada/rtinit.c、gcc/ada/seh\_init.c、gcc/ada/sigtramp-android-asm.h、gcc/ada/sigtramp-android.c、gcc/ada/sigtramp-ios.c、gcc/ada/sigtramp-qnx.c、gcc/ada/sinfo-utils.adb、gcc/ada/sinfo-utils.ads、gcc/ada/standard.ads.h、gcc/ada/stringt.h、gcc/ada/strub.adb、gcc/ada/strub.ads、gcc/ada/targext.c、gcc/ada/tracebak.c、gcc/ada/uintp.h、gcc/ada/urealp.h、gcc/ada/usage.adb、gcc/ada/vast.adb、gcc/ada/vast.ads、gcc/ada/vx\_stack\_info.c、gcc/ada/xsintnam.sed
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Document the Zalasr testsuite directives

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T14:32:50Z
- 作者：majin2020；SHA：d9c086475c66f2f6b663875da6d579380d5dbc0d
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/d9c086475c66f2f6b663875da6d579380d5dbc0d)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:testsuite、token:risc-v、token:riscv
- 涉及文件：gcc/doc/sourcebuild.texi
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Require rv64 in pr122448 run test

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-04T04:43:10Z
- 作者：garthlei；SHA：d3765fc518c54681be98ceacf88e42e9236e0852
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/d3765fc518c54681be98ceacf88e42e9236e0852)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:test、path:gcc/testsuite/g++.target/riscv/rvv/base/pr122448.C、test-only、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：gcc/testsuite/g++.target/riscv/rvv/base/pr122448.C
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add test for vwsll.vi register overlap

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-03T00:37:01Z
- 作者：Incarnation-p-lee；SHA：3b31a8d3c3b4de5e7de64f960b37427e71f6ca27
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/3b31a8d3c3b4de5e7de64f960b37427e71f6ca27)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:test、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u16-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u16-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u16-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u16-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u16-mf4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u32-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u32-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u32-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u32-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-mf4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-mf8.c、test-only、token:risc-v、token:riscv
- 涉及文件：gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u16-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u16-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u16-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u16-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u16-mf4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u32-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u32-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u32-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u32-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-mf4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vi-u8-mf8.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Test vwsll.vv and vwsll.vi register overlap under pressure

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-03T00:37:01Z
- 作者：Incarnation-p-lee；SHA：aa5397d302eb1ea949a8b46c9a18ba8e7e8c74d5
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/aa5397d302eb1ea949a8b46c9a18ba8e7e8c74d5)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:test、path:gcc/testsuite/gcc.target/riscv/rvv/base/pr112431-69.c、test-only、token:risc-v、token:riscv
- 涉及文件：gcc/testsuite/gcc.target/riscv/rvv/base/pr112431-69.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add test for vwsll.vv register overlap

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-03T00:37:00Z
- 作者：Incarnation-p-lee；SHA：0acfcf465ffa9cacc6fd725204c89c8907ab2976
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/0acfcf465ffa9cacc6fd725204c89c8907ab2976)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:test、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u16-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u16-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u16-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u16-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u16-mf4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u32-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u32-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u32-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u32-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-m1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-m2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-m4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-mf2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-mf4.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-mf8.c、test-only、token:risc-v、token:riscv
- 涉及文件：gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u16-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u16-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u16-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u16-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u16-mf4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u32-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u32-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u32-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u32-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-m1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-m2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-m4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-mf2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-mf4.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/group\_overlap/vwsll\_vv-u8-mf8.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### riscv: use .s/.d tests for the relax delete-range check

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-12-01T07:10:21Z
- 作者：Vedsaga；SHA：52ee155b0160a106104b2254fbba2b34d01d392b
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/52ee155b0160a106104b2254fbba2b34d01d392b)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:tests、path:ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、path:ld/testsuite/ld-riscv-elf/relax-delete-range-bad.d、path:ld/testsuite/ld-riscv-elf/relax-delete-range-ok.d、path:ld/testsuite/ld-riscv-elf/relax-delete-range.s、path:ld/testsuite/ld-riscv-elf/riscv-relax-underflow.exp、test-only、token:riscv
- 涉及文件：ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、ld/testsuite/ld-riscv-elf/relax-delete-range-bad.d、ld/testsuite/ld-riscv-elf/relax-delete-range-ok.d、ld/testsuite/ld-riscv-elf/relax-delete-range.s、ld/testsuite/ld-riscv-elf/riscv-relax-underflow.exp
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。
