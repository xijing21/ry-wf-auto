# GNU RISC-V 上游更新报告

统计窗口（UTC）：2026-11-22T08:47:25Z 至 2026-11-30T09:38:57Z
生成时间（UTC）：2026-11-30T09:38:57Z

共 52 条相关更新：高 17、中 31、低 4。

优先级和打包候选由规则决定；LLM 辅助分析仅供参考，最终打包需人工评估和构建测试。
提交已合入不代表已经发布；关联 PR 的状态单独列出。

## 仓库采集状态

- RTEMS/sourceware-mirror-binutils-gdb：ok；分支 master
  采集窗口（UTC）：2026-11-22T08:47:25Z 至 2026-11-30T09:38:57Z
- gcc-mirror/gcc：ok；分支 master
  采集窗口（UTC）：2026-11-22T08:47:25Z 至 2026-11-30T09:38:57Z
- sailfishos-mirror/glibc：ok；分支 master
  采集窗口（UTC）：2026-11-22T08:47:25Z 至 2026-11-30T09:38:57Z

## 采集警告

- LLM 请求失败或响应无效，使用规则结果。
- RTEMS/sourceware-mirror-binutils-gdb：轻量标签没有独立时间，只能用所指提交的时间代替。
- gcc-mirror/gcc：轻量标签没有独立时间，只能用所指提交的时间代替。
- 分页在第 1 页停止，元数据覆盖不完整。

## 高优先级

### RISC-V: Enable Zfa and Zawrs in RVB23U64 \[PR129061\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-30T02:32:21Z
- 作者：majin2020；SHA：61e9ef56bf1b72532b574eb6f38736ca19432a47
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/61e9ef56bf1b72532b574eb6f38736ca19432a47)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、functional:enable、keyword:isa-extension:extension、keyword:isa-extension:zfa、path:gcc/config/riscv/riscv-profiles.def、path:gcc/testsuite/gcc.target/riscv/arch-54.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-profiles.def、gcc/testsuite/gcc.target/riscv/arch-54.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PR target/125167\]\[RISC-V\] Improve selects between 0/3, 0/5 and 0/9 for RISC-V

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-30T00:28:51Z
- 作者：JeffreyALaw；SHA：d2ad1dba8cb9d4f2a6a585bf3abca6502300c393
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/d2ad1dba8cb9d4f2a6a585bf3abca6502300c393)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、functional:implement、functional:improve、functional:optimize、keyword:isa-extension:zicond、path:gcc/config/riscv/predicates.md、path:gcc/config/riscv/riscv-protos.h、path:gcc/config/riscv/riscv.cc、path:gcc/config/riscv/zicond.md、path:gcc/testsuite/gcc.target/riscv/pr125167-1.c、path:gcc/testsuite/gcc.target/riscv/pr125167-2.c、path:gcc/testsuite/gcc.target/riscv/pr125167-3.c、path:gcc/testsuite/gcc.target/riscv/pr125167-4.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/predicates.md、gcc/config/riscv/riscv-protos.h、gcc/config/riscv/riscv.cc、gcc/config/riscv/zicond.md、gcc/testsuite/gcc.target/riscv/pr125167-1.c、gcc/testsuite/gcc.target/riscv/pr125167-2.c、gcc/testsuite/gcc.target/riscv/pr125167-3.c、gcc/testsuite/gcc.target/riscv/pr125167-4.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[RISC-V\]\[PR rtl-optimization/128448\] Improve select between -1 and C for RISC-V

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-29T17:12:01Z
- 作者：JeffreyALaw；SHA：3db44cde59ea85c5f9bb9fb3ad7f775dc75ff578
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/3db44cde59ea85c5f9bb9fb3ad7f775dc75ff578)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、functional:improve、keyword:isa-extension:zicond、path:gcc/config/riscv/zicond.md、path:gcc/testsuite/gcc.target/riscv/pr128448.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/zicond.md、gcc/testsuite/gcc.target/riscv/pr128448.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PATCH v2\] middle-end: Do not sink a scalar-result operation into VEC\_COND\_EXPR arms \[PR129083\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-28T02:09:24Z
- 作者：frederic-mahe；SHA：75433a625dcc714e11c84e6ec023b4959433ea10
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/75433a625dcc714e11c84e6ec023b4959433ea10)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、functional:added、keyword:hardware:spacemit、keyword:isa-extension:zba、keyword:isa-extension:zbb、keyword:isa-extension:zfh、keyword:isa-extension:zicond、keyword:vector-crypto-hypervisor:vector、keyword:vector-crypto-hypervisor:vlen、token:rv64
- 涉及文件：gcc/fold-const.cc、gcc/testsuite/gcc.dg/vect/vect-pr129083.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Use gather\_load\_cost and scatter\_store\_cost

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-26T10:43:38Z
- 作者：ZhongyaoChen；SHA：19d5f1f6e4a7303e215fa34ce3e7d1b43f908593
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/19d5f1f6e4a7303e215fa34ce3e7d1b43f908593)
- 规则判断：high / vector-crypto-hypervisor；打包候选：是，待人工评估
- 命中规则：functional:add、functional:added、keyword:vector-crypto-hypervisor:vector、keyword:vector-crypto-hypervisor:vectorization、path:gcc/config/riscv/riscv-protos.h、path:gcc/config/riscv/riscv-vector-costs.cc、path:gcc/config/riscv/riscv-vector-costs.h、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vcompress-avlprop-1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/scatter\_store\_64-1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/scatter\_store\_64-10.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/scatter\_store\_64-2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/scatter\_store\_64-9.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/pr112599-2.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/pr118945-2.c、token:risc-v、token:riscv、token:rv64
- 涉及文件：gcc/config/riscv/riscv-protos.h、gcc/config/riscv/riscv-vector-costs.cc、gcc/config/riscv/riscv-vector-costs.h、gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vcompress-avlprop-1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/scatter\_store\_64-1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/scatter\_store\_64-10.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/scatter\_store\_64-2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/scatter\_store\_64-9.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/pr112599-2.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/pr118945-2.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 向量、密码学或虚拟化相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Use Zvbb in bswap.

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-26T10:12:26Z
- 作者：Robin Dapp；SHA：2f9f885a589e3e0ebc8c81444e98d41ac76bb16f
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/2f9f885a589e3e0ebc8c81444e98d41ac76bb16f)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:isa-extension:zvbb、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-v.cc、path:gcc/config/riscv/vector.md、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-perm-1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-perm-run.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-perm-template.h、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-run.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-template.h、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-v.cc、gcc/config/riscv/vector.md、gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-perm-1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-perm-run.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-perm-template.h、gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-run.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap-zvbb-template.h
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PR rtl-optimization/128767\] Improve RTL sequences for various boolean logicals

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-26T04:33:00Z
- 作者：JeffreyALaw；SHA：50cd76914e6e87d22c3b4d97a7b94c4300b7fa4c
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/50cd76914e6e87d22c3b4d97a7b94c4300b7fa4c)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:improve、keyword:hardware:k3、path:gcc/testsuite/gcc.target/riscv/xor1-demorgan-1.c、path:gcc/testsuite/gcc.target/riscv/xor1-demorgan-2.c、token:risc-v、token:riscv
- 涉及文件：gcc/simplify-rtx.cc、gcc/testsuite/gcc.target/riscv/xor1-demorgan-1.c、gcc/testsuite/gcc.target/riscv/xor1-demorgan-2.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PATCH v3\] ifcvt: Look through extraneous copy in noce\_try\_cond\_arith \[PR122335\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T23:33:43Z
- 作者：Enthusiastic-coder999；SHA：459271227c094af5cc47ab429ed879bc5e9bc119
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/459271227c094af5cc47ab429ed879bc5e9bc119)
- 规则判断：high / compiler-option；打包候选：是，待人工评估
- 命中规则：functional:added、keyword:compiler-option:-mabi、keyword:compiler-option:-march、keyword:isa-extension:zicond、path:gcc/testsuite/gcc.target/riscv/pr122335-1.c、path:gcc/testsuite/gcc.target/riscv/pr122335-2.c、token:riscv、token:rv64
- 涉及文件：gcc/ifcvt.cc、gcc/testsuite/gcc.target/riscv/pr122335-1.c、gcc/testsuite/gcc.target/riscv/pr122335-2.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 编译选项相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PR rtl-optimization/128767\] Simplify AND/OR special case down to umax/umin

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-24T20:20:14Z
- 作者：JeffreyALaw；SHA：dbb0de198bbd3c9b194218ae56292b7095201124
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/dbb0de198bbd3c9b194218ae56292b7095201124)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:improve、keyword:hardware:k3、keyword:isa-extension:zbb、keyword:vector-crypto-hypervisor:vector、path:gcc/testsuite/gcc.target/riscv/zbb-minmax-cmp-uns-1.c、path:gcc/testsuite/gcc.target/riscv/zbb-minmax-cmp-uns-2.c、path:gcc/testsuite/gcc.target/riscv/zbb-minu-leu-1.c、path:gcc/testsuite/gcc.target/riscv/zbb-minu-leu-2.c、path:gcc/testsuite/gcc.target/riscv/zbb-minu-leu-3.c、path:gcc/testsuite/gcc.target/riscv/zbb-minu-leu-4.c、token:risc-v、token:riscv
- 涉及文件：gcc/simplify-rtx.cc、gcc/testsuite/gcc.target/riscv/zbb-minmax-cmp-uns-1.c、gcc/testsuite/gcc.target/riscv/zbb-minmax-cmp-uns-2.c、gcc/testsuite/gcc.target/riscv/zbb-minu-leu-1.c、gcc/testsuite/gcc.target/riscv/zbb-minu-leu-2.c、gcc/testsuite/gcc.target/riscv/zbb-minu-leu-3.c、gcc/testsuite/gcc.target/riscv/zbb-minu-leu-4.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add per-CPU errata framework

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-24T09:52:09Z
- 作者：kito-cheng；SHA：2ce8902057a9a0ee863c5d5e17e35fddf5aaf198
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/2ce8902057a9a0ee863c5d5e17e35fddf5aaf198)
- 规则判断：high / hardware；打包候选：是，待人工评估
- 命中规则：functional:add、functional:adds、keyword:compiler-option:-mcpu、keyword:compiler-option:option、keyword:compiler-option:options、keyword:hardware:cpu、path:gcc/config/riscv/riscv-cores.def、path:gcc/config/riscv/riscv-errata.def、path:gcc/config/riscv/riscv-opts.h、path:gcc/config/riscv/riscv.cc、path:gcc/config/riscv/riscv.h、token:risc-v、token:riscv
- 涉及文件：gcc/config.gcc、gcc/config/riscv/riscv-cores.def、gcc/config/riscv/riscv-errata.def、gcc/config/riscv/riscv-opts.h、gcc/config/riscv/riscv.cc、gcc/config/riscv/riscv.h、gcc/doc/install.texi
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Work around SiFive erratum MAL-9174/MAL-9191

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-24T09:52:09Z
- 作者：kito-cheng；SHA：fb412af72edf69c8437bce09685d0d636db9d31e
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/fb412af72edf69c8437bce09685d0d636db9d31e)
- 规则判断：high / compiler-option；打包候选：是，待人工评估
- 命中规则：functional:add、functional:enabled、keyword:compiler-option:option、keyword:compiler-option:options、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-cores.def、path:gcc/config/riscv/riscv-errata.def、path:gcc/config/riscv/riscv.md、path:gcc/config/riscv/riscv.opt、path:gcc/config/riscv/vector.md、path:gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-1.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-2.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-3.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-4.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-5.c、path:gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-6.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-cores.def、gcc/config/riscv/riscv-errata.def、gcc/config/riscv/riscv.md、gcc/config/riscv/riscv.opt、gcc/config/riscv/vector.md、gcc/doc/install.texi、gcc/doc/invoke.texi、gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-1.c、gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-2.c、gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-3.c、gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-4.c、gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-5.c、gcc/testsuite/gcc.target/riscv/rvv/base/sifive-mal-9174-6.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 编译选项相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### ld: Add RISC-V --relax-tbljal options

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-23T09:25:24Z
- 作者：pz9115；SHA：69d95345a08c11cf43091177c3f4e1c8740f893c
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/69d95345a08c11cf43091177c3f4e1c8740f893c)
- 规则判断：high / compiler-option；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:compiler-option:option、keyword:compiler-option:options、path:bfd/elfxx-riscv.h、path:ld/emultempl/riscvelf.em、token:risc-v、token:riscv
- 涉及文件：bfd/elfxx-riscv.h、ld/NEWS、ld/emultempl/riscvelf.em、ld/gen-doc.texi、ld/ld.texi、ld/ldlex.h
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 编译选项相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Relax eligible jumps and calls through a Zcmt table

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-23T09:25:24Z
- 作者：pz9115；SHA：99c18f8bb1daec80197d31288b0898d1faf890a9
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/99c18f8bb1daec80197d31288b0898d1faf890a9)
- 规则判断：high / compiler-option；打包候选：是，待人工评估
- 命中规则：functional:add、functional:enable、keyword:compiler-option:option、path:bfd/elfnn-riscv.c、path:ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、path:ld/testsuite/ld-riscv-elf/table-jump-address-edge-default.d、path:ld/testsuite/ld-riscv-elf/table-jump-address-edge.d、path:ld/testsuite/ld-riscv-elf/table-jump-address-edge.ld、path:ld/testsuite/ld-riscv-elf/table-jump-address-edge.s、path:ld/testsuite/ld-riscv-elf/table-jump-cross-backward.d、path:ld/testsuite/ld-riscv-elf/table-jump-cross-cjal.d、path:ld/testsuite/ld-riscv-elf/table-jump-cross-default.d、path:ld/testsuite/ld-riscv-elf/table-jump-cross-jal.d、path:ld/testsuite/ld-riscv-elf/table-jump-cross.d、path:ld/testsuite/ld-riscv-elf/table-jump-cross.s、path:ld/testsuite/ld-riscv-elf/table-jump-deferred-shrink.d、path:ld/testsuite/ld-riscv-elf/table-jump-deferred-shrink.s、path:ld/testsuite/ld-riscv-elf/table-jump-empty-flags.d、path:ld/testsuite/ld-riscv-elf/table-jump-empty-flags.ld、path:ld/testsuite/ld-riscv-elf/table-jump-empty-merge-mixed.d、path:ld/testsuite/ld-riscv-elf/table-jump-empty-merge.d、path:ld/testsuite/ld-riscv-elf/table-jump-empty-merge.ld、path:ld/testsuite/ld-riscv-elf/table-jump-empty-merge.s、path:ld/testsuite/ld-riscv-elf/table-jump-empty-mixed.d、path:ld/testsuite/ld-riscv-elf/table-jump-empty-mixed.ld、path:ld/testsuite/ld-riscv-elf/table-jump-empty-mixed.s、path:ld/testsuite/ld-riscv-elf/table-jump-empty-retain.d、path:ld/testsuite/ld-riscv-elf/table-jump-empty-retain.s、path:ld/testsuite/ld-riscv-elf/table-jump-empty-script.d、path:ld/testsuite/ld-riscv-elf/table-jump-empty-script.ld、path:ld/testsuite/ld-riscv-elf/table-jump-fixed-slot.d、path:ld/testsuite/ld-riscv-elf/table-jump-fixed-slot.ld、path:ld/testsuite/ld-riscv-elf/table-jump-fixed-slot.s、path:ld/testsuite/ld-riscv-elf/table-jump-misaligned.d、path:ld/testsuite/ld-riscv-elf/table-jump-misaligned.ld、path:ld/testsuite/ld-riscv-elf/table-jump-ordinary-cost.d、path:ld/testsuite/ld-riscv-elf/table-jump-ordinary-cost.s、path:ld/testsuite/ld-riscv-elf/table-jump-page-jal.d、path:ld/testsuite/ld-riscv-elf/table-jump-page.d、path:ld/testsuite/ld-riscv-elf/table-jump-page.ld、path:ld/testsuite/ld-riscv-elf/table-jump-page.s、token:risc-v、token:riscv、token:rv32
- 涉及文件：bfd/elfnn-riscv.c、ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、ld/testsuite/ld-riscv-elf/table-jump-address-edge-default.d、ld/testsuite/ld-riscv-elf/table-jump-address-edge.d、ld/testsuite/ld-riscv-elf/table-jump-address-edge.ld、ld/testsuite/ld-riscv-elf/table-jump-address-edge.s、ld/testsuite/ld-riscv-elf/table-jump-cross-backward.d、ld/testsuite/ld-riscv-elf/table-jump-cross-cjal.d、ld/testsuite/ld-riscv-elf/table-jump-cross-default.d、ld/testsuite/ld-riscv-elf/table-jump-cross-jal.d、ld/testsuite/ld-riscv-elf/table-jump-cross.d、ld/testsuite/ld-riscv-elf/table-jump-cross.s、ld/testsuite/ld-riscv-elf/table-jump-deferred-shrink.d、ld/testsuite/ld-riscv-elf/table-jump-deferred-shrink.s、ld/testsuite/ld-riscv-elf/table-jump-empty-flags.d、ld/testsuite/ld-riscv-elf/table-jump-empty-flags.ld、ld/testsuite/ld-riscv-elf/table-jump-empty-merge-mixed.d、ld/testsuite/ld-riscv-elf/table-jump-empty-merge.d、ld/testsuite/ld-riscv-elf/table-jump-empty-merge.ld、ld/testsuite/ld-riscv-elf/table-jump-empty-merge.s、ld/testsuite/ld-riscv-elf/table-jump-empty-mixed.d、ld/testsuite/ld-riscv-elf/table-jump-empty-mixed.ld、ld/testsuite/ld-riscv-elf/table-jump-empty-mixed.s、ld/testsuite/ld-riscv-elf/table-jump-empty-retain.d、ld/testsuite/ld-riscv-elf/table-jump-empty-retain.s、ld/testsuite/ld-riscv-elf/table-jump-empty-script.d、ld/testsuite/ld-riscv-elf/table-jump-empty-script.ld、ld/testsuite/ld-riscv-elf/table-jump-fixed-slot.d、ld/testsuite/ld-riscv-elf/table-jump-fixed-slot.ld、ld/testsuite/ld-riscv-elf/table-jump-fixed-slot.s、ld/testsuite/ld-riscv-elf/table-jump-misaligned.d、ld/testsuite/ld-riscv-elf/table-jump-misaligned.ld、ld/testsuite/ld-riscv-elf/table-jump-ordinary-cost.d、ld/testsuite/ld-riscv-elf/table-jump-ordinary-cost.s、ld/testsuite/ld-riscv-elf/table-jump-page-jal.d、ld/testsuite/ld-riscv-elf/table-jump-page.d、ld/testsuite/ld-riscv-elf/table-jump-page.ld、ld/testsuite/ld-riscv-elf/table-jump-page.s
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 编译选项相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Support Zibi extension

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-23T06:52:58Z
- 作者：kito-cheng；SHA：660cfbbbb4c36a866b4a17544579bab757de78c8
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/660cfbbbb4c36a866b4a17544579bab757de78c8)
- 规则判断：high / isa-extension；打包候选：是，待人工评估
- 命中规则：functional:adds、functional:support、keyword:isa-extension:extension、path:bfd/elfxx-riscv.c、path:gas/config/tc-riscv.c、path:gas/testsuite/gas/riscv/march-help.l、path:gas/testsuite/gas/riscv/zibi-fail.d、path:gas/testsuite/gas/riscv/zibi-fail.l、path:gas/testsuite/gas/riscv/zibi-fail.s、path:gas/testsuite/gas/riscv/zibi.d、path:gas/testsuite/gas/riscv/zibi.s、path:include/opcode/riscv-opc.h、path:include/opcode/riscv.h、path:opcodes/riscv-dis.c、path:opcodes/riscv-opc.c、token:risc-v、token:riscv
- 涉及文件：bfd/elfxx-riscv.c、gas/config/tc-riscv.c、gas/testsuite/gas/riscv/march-help.l、gas/testsuite/gas/riscv/zibi-fail.d、gas/testsuite/gas/riscv/zibi-fail.l、gas/testsuite/gas/riscv/zibi-fail.s、gas/testsuite/gas/riscv/zibi.d、gas/testsuite/gas/riscv/zibi.s、include/opcode/riscv-opc.h、include/opcode/riscv.h、opcodes/riscv-dis.c、opcodes/riscv-opc.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add Ss1p13 and Zifencei to RVA23S64 and RVB23S64

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-23T06:38:59Z
- 作者：pz9115；SHA：3bcc359a28e67919b5ee598ce44a6a0d5cfce7ca
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/3bcc359a28e67919b5ee598ce44a6a0d5cfce7ca)
- 规则判断：high / profile-abi；打包候选：是，待人工评估
- 命中规则：functional:add、keyword:isa-extension:extension、keyword:profile-abi:rva23、keyword:profile-abi:rva23s、keyword:profile-abi:rva23s64、path:bfd/elfxx-riscv.c、path:gas/testsuite/gas/riscv/attribute-rva23s.d、path:gas/testsuite/gas/riscv/attribute-rvb23s.d、token:risc-v、token:riscv
- 涉及文件：bfd/elfxx-riscv.c、gas/testsuite/gas/riscv/attribute-rva23s.d、gas/testsuite/gas/riscv/attribute-rvb23s.d
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V Profile 或 ABI相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Support the RVA20S64 and RVA22S64 profiles

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-23T06:38:59Z
- 作者：pz9115；SHA：c876d9f45414d5ba01a615e306c41abdbb64b483
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/c876d9f45414d5ba01a615e306c41abdbb64b483)
- 规则判断：high / profile-abi；打包候选：是，待人工评估
- 命中规则：functional:add、functional:support、keyword:compiler-option:-march、keyword:profile-abi:rva20、keyword:profile-abi:rva20s、keyword:profile-abi:rva20s64、keyword:profile-abi:rva22、keyword:profile-abi:rva22s、keyword:profile-abi:rva22s64、keyword:profile-abi:rvi20、path:bfd/elfxx-riscv.c、path:gas/testsuite/gas/riscv/attribute-rva20s.d、path:gas/testsuite/gas/riscv/attribute-rva22s.d、token:risc-v、token:riscv
- 涉及文件：bfd/elfxx-riscv.c、gas/NEWS、gas/testsuite/gas/riscv/attribute-rva20s.d、gas/testsuite/gas/riscv/attribute-rva22s.d
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V Profile 或 ABI相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add Svukte 1.0 extension support

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-23T06:38:57Z
- 作者：pz9115；SHA：1b4acca9ab1bd00f73e81252510cab503fae0cac
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/1b4acca9ab1bd00f73e81252510cab503fae0cac)
- 规则判断：high / compiler-option；打包候选：是，待人工评估
- 命中规则：functional:add、functional:support、keyword:compiler-option:-march、keyword:isa-extension:extension、path:bfd/elfxx-riscv.c、path:gas/testsuite/gas/riscv/attribute-svukte-rv64.d、path:gas/testsuite/gas/riscv/march-fail-rv32-svukte.d、path:gas/testsuite/gas/riscv/march-fail-rv32-svukte.l、path:gas/testsuite/gas/riscv/march-help.l、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：bfd/elfxx-riscv.c、gas/NEWS、gas/testsuite/gas/riscv/attribute-svukte-rv64.d、gas/testsuite/gas/riscv/march-fail-rv32-svukte.d、gas/testsuite/gas/riscv/march-fail-rv32-svukte.l、gas/testsuite/gas/riscv/march-help.l
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 编译选项相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为高；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。


## 中优先级

### RISC-V: Model the memory written by cbo.zero \[PR129060\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-30T08:28:09Z
- 作者：majin2020；SHA：c399c57d4552ba5d93d344a945e750974240db31
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/c399c57d4552ba5d93d344a945e750974240db31)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv.md、path:gcc/testsuite/gcc.target/riscv/cmo-zicboz-alias-run.c、path:gcc/testsuite/gcc.target/riscv/cmo-zicboz-alias.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv.md、gcc/doc/sourcebuild.texi、gcc/testsuite/gcc.target/riscv/cmo-zicboz-alias-run.c、gcc/testsuite/gcc.target/riscv/cmo-zicboz-alias.c、gcc/testsuite/lib/target-supports.exp
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Remove optional extensions from the RVB23 profiles \[PR129061\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-30T02:32:21Z
- 作者：majin2020；SHA：c5d570fbe8a174713b9757e4d567e0293e1e54eb
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/c5d570fbe8a174713b9757e4d567e0293e1e54eb)
- 规则判断：medium / hardware；打包候选：是，待人工评估
- 命中规则：keyword:compiler-option:options、keyword:hardware:hart、keyword:isa-extension:zvbb、keyword:isa-extension:zvfhmin、keyword:isa-extension:zvkt、keyword:profile-abi:profile、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-profiles.def、path:gcc/testsuite/gcc.target/riscv/arch-54.c、path:gcc/testsuite/gcc.target/riscv/arch-rvb23s.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-profiles.def、gcc/testsuite/gcc.target/riscv/arch-54.c、gcc/testsuite/gcc.target/riscv/arch-rvb23s.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 硬件支持相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PATCH\] match-sat-alu.pd: Match folded signed SAT\_ADD immediates \[PR128948\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-29T19:22:01Z
- 作者：daniel-petrovic；SHA：1161d83ea43cce9607c1b2f8b1d94868411d5ace
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/1161d83ea43cce9607c1b2f8b1d94868411d5ace)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/testsuite/gcc.target/riscv/zicond-flag-mask-1.c
- 涉及文件：gcc/match-sat-alu.pd、gcc/testsuite/gcc.dg/vect/pr128948-sat-add-imm.c、gcc/testsuite/gcc.target/riscv/zicond-flag-mask-1.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### auto-inc-dec: Recompute the decision table for every function

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-29T19:16:55Z
- 作者：Dominic P；SHA：2db2eca7de881f176ec944339bf2c552600c3170
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/2db2eca7de881f176ec944339bf2c552600c3170)
- 规则判断：medium / compiler-option；打包候选：是，待人工评估
- 命中规则：keyword:compiler-option:options、token:riscv
- 涉及文件：gcc/auto-inc-dec.cc、gcc/testsuite/gcc.target/arm/auto-inc-dec-target-switch.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 编译选项相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### Fix bootstrap on i686 platforms

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-28T21:48:18Z
- 作者：Jeff Law；SHA：2ece2517343c197043f838e0f2a616473512d194
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/2ece2517343c197043f838e0f2a616473512d194)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、token:risc-v
- 涉及文件：gcc/simplify-rtx.cc
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Reject conflicting Zclsd and Zcf extensions

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-28T04:54:48Z
- 作者：pz9115；SHA：f448da768744c423118fd46a5fbcd580d362139c
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/f448da768744c423118fd46a5fbcd580d362139c)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/common/config/riscv/riscv-common.cc、path:gcc/testsuite/gcc.target/riscv/arch-zilsd-1.c、path:gcc/testsuite/gcc.target/riscv/arch-zilsd-4.c、path:gcc/testsuite/gcc.target/riscv/arch-zilsd-5.c、token:risc-v、token:riscv、token:rv32
- 涉及文件：gcc/common/config/riscv/riscv-common.cc、gcc/testsuite/gcc.target/riscv/arch-zilsd-1.c、gcc/testsuite/gcc.target/riscv/arch-zilsd-4.c、gcc/testsuite/gcc.target/riscv/arch-zilsd-5.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### regcprop: Guard subreg\_lowpart\_offset with ordered\_p.

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-27T09:53:24Z
- 作者：Robin Dapp；SHA：1bf7dd19e9680f67b09f39cb10c72319f5604627
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/1bf7dd19e9680f67b09f39cb10c72319f5604627)
- 规则判断：medium / other；打包候选：否
- 命中规则：token:riscv
- 涉及文件：gcc/regcprop.cc
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix bootstrap failure in shuffle\_bswap\_pattern

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-27T09:53:24Z
- 作者：wangzicong；SHA：36229846457de153a9f6230132bc65ef55686270
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/36229846457de153a9f6230132bc65ef55686270)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、keyword:isa-extension:zvbb、path:gcc/config/riscv/riscv-v.cc、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-v.cc
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### riscv: check relaxation delete range, propagate failures

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-27T09:45:16Z
- 作者：Vedsaga；SHA：a113774764f69be076eff25884d161f35eb729fd
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/a113774764f69be076eff25884d161f35eb729fd)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:regression、path:bfd/elfnn-riscv.c、path:ld/testsuite/ld-riscv-elf/riscv-relax-underflow.exp、token:riscv
- 涉及文件：bfd/elfnn-riscv.c、ld/testsuite/ld-riscv-elf/riscv-relax-underflow.exp
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fixup even-odd patterns \[PR124996\].

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-26T10:12:26Z
- 作者：Robin Dapp；SHA：e1f58f09244fee2b8eee6ecdd8ebb2d3db7e8f12
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/e1f58f09244fee2b8eee6ecdd8ebb2d3db7e8f12)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fixes、path:gcc/config/riscv/riscv-v.cc、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-evenodd.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-evenodd\_run-1.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-v.cc、gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-evenodd.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-evenodd\_run-1.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### c, c++, middle-end, i386, libstdc++: Introduce \_\_builtin\_bit{compress,expand}g builtins \[PR128459\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-26T08:38:28Z
- 作者：jakubjelinek；SHA：9e45414bb92937ce7b9495ecbf437de3b9ba5abf
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/9e45414bb92937ce7b9495ecbf437de3b9ba5abf)
- 规则判断：medium / other；打包候选：否
- 命中规则：token:risc-v
- 涉及文件：gcc/builtins.cc、gcc/builtins.h、gcc/c-family/c-common.cc、gcc/c-family/c-common.h、gcc/c/c-decl.cc、gcc/c/c-parser.cc、gcc/config/i386/i386.md、gcc/cp/constexpr.cc、gcc/cp/cp-gimplify.cc、gcc/cp/cp-objcp-common.cc、gcc/cp/cp-tree.h、gcc/cp/mangle.cc、gcc/cp/parser.cc、gcc/cp/pt.cc、gcc/cp/typeck.cc、gcc/doc/extend.texi、gcc/doc/ifn.texi、gcc/doc/md.texi、gcc/fold-const-call.cc、gcc/fold-const.cc、gcc/gimple-lower-bitint.cc、gcc/internal-fn.cc、gcc/internal-fn.def、gcc/internal-fn.h、gcc/match.pd、gcc/optabs.def、gcc/testsuite/c-c++-common/builtin-bitcompressg-1.c、gcc/testsuite/c-c++-common/builtin-bitcompressg-2.c、gcc/testsuite/c-c++-common/builtin-bitexpandg-1.c、gcc/testsuite/c-c++-common/builtin-bitexpandg-2.c、gcc/testsuite/gcc.target/i386/bmi2-builtin-bitcompressg-1.c、gcc/testsuite/gcc.target/i386/bmi2-builtin-bitcompressg-2.c、gcc/testsuite/gcc.target/i386/bmi2-builtin-bitexpandg-1.c、gcc/testsuite/gcc.target/i386/bmi2-builtin-bitexpandg-2.c、gcc/testsuite/gcc.target/i386/pclmul-builtin-bitcompressg-1.c、gcc/testsuite/gcc.target/i386/pclmul-builtin-bitexpandg-1.c、gcc/wide-int.cc、gcc/wide-int.h、libstdc++-v3/include/std/bit
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### riscv: Skip vector code for zero length in RVV mem/str routines

- 仓库：sailfishos-mirror/glibc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T23:57:46Z
- 作者：antonblanchard；SHA：f8fd21a0938f9bcda392ef3a19ac77d82f0b4a09
- 来源：[原始记录](https://github.com/sailfishos-mirror/glibc/commit/f8fd21a0938f9bcda392ef3a19ac77d82f0b4a09)
- 规则判断：medium / vector-crypto-hypervisor；打包候选：是，待人工评估
- 命中规则：keyword:vector-crypto-hypervisor:vector、path:sysdeps/riscv/rvv/memccpy.S、path:sysdeps/riscv/rvv/memchr.S、path:sysdeps/riscv/rvv/memcmp.S、path:sysdeps/riscv/rvv/memcpy.S、path:sysdeps/riscv/rvv/memset.S、path:sysdeps/riscv/rvv/stpncpy.S、token:riscv
- 涉及文件：sysdeps/riscv/rvv/memccpy.S、sysdeps/riscv/rvv/memchr.S、sysdeps/riscv/rvv/memcmp.S、sysdeps/riscv/rvv/memcpy.S、sysdeps/riscv/rvv/memset.S、sysdeps/riscv/rvv/stpncpy.S
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 向量、密码学或虚拟化相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PR rtl-optimization/pr128997\] Clear SUBREG\_PROMOTED after copy propagation into a SUBREG

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T20:41:45Z
- 作者：JeffreyALaw；SHA：5ea58c9d725146c20854720dba46175add86bac6
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/5ea58c9d725146c20854720dba46175add86bac6)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:bug、keyword:bugfix:regression、token:risc-v、token:rv64
- 涉及文件：gcc/cse.cc、gcc/testsuite/gcc.dg/torture/pr128997.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### include: Use mulhu for the RISC-V umul\_ppmm in longlong.h

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T19:53:10Z
- 作者：mattst88；SHA：d1046d7fbb2df1a20af49d44086e2c1fcede0534
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/d1046d7fbb2df1a20af49d44086e2c1fcede0534)
- 规则判断：medium / isa-extension；打包候选：是，待人工评估
- 命中规则：keyword:isa-extension:extension、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：include/longlong.h
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V ISA 扩展相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Compress jr and jalr with a zero offset

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T09:59:56Z
- 作者：kito-cheng；SHA：7ca3c9e43a3437835f1f181b007658264258e938
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/7ca3c9e43a3437835f1f181b007658264258e938)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gas/config/tc-riscv.c、path:gas/testsuite/gas/riscv/jalr-zero-offset.d、path:gas/testsuite/gas/riscv/jalr-zero-offset.s、path:opcodes/riscv-opc.c、token:risc-v
- 涉及文件：gas/config/tc-riscv.c、gas/testsuite/gas/riscv/jalr-zero-offset.d、gas/testsuite/gas/riscv/jalr-zero-offset.s、opcodes/riscv-opc.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Deprecate -misa-spec and drop the ISA spec classes

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T09:59:56Z
- 作者：kito-cheng；SHA：9e9d08ed5bc2237478299335351954dc50be5ffa
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/9e9d08ed5bc2237478299335351954dc50be5ffa)
- 规则判断：medium / compiler-option；打包候选：是，待人工评估
- 命中规则：keyword:compiler-option:-march、keyword:isa-extension:extension、path:bfd/cpu-riscv.c、path:bfd/cpu-riscv.h、path:bfd/elfxx-riscv.c、path:bfd/elfxx-riscv.h、path:gas/config/tc-riscv.c、path:gas/doc/c-riscv.texi、path:gas/testsuite/gas/riscv/attribute-01.d、path:gas/testsuite/gas/riscv/attribute-02.d、path:gas/testsuite/gas/riscv/attribute-03.d、path:gas/testsuite/gas/riscv/attribute-04.d、path:gas/testsuite/gas/riscv/attribute-05.d、path:gas/testsuite/gas/riscv/attribute-06.d、path:gas/testsuite/gas/riscv/attribute-07.d、path:gas/testsuite/gas/riscv/imply-zicsr-zifencei-i2p0-misa-spec-2p2.d、path:gas/testsuite/gas/riscv/imply-zicsr-zifencei-i2p0.d、path:gas/testsuite/gas/riscv/march-fail-rv32iq-isa-2p2.d、path:gas/testsuite/gas/riscv/march-help.l、path:gas/testsuite/gas/riscv/march-ok-rv32iq-isa-20190608.d、path:gas/testsuite/gas/riscv/misa-spec-deprecated.d、path:gas/testsuite/gas/riscv/misa-spec-deprecated.l、path:gas/testsuite/gas/riscv/option-arch-attr.d、path:gas/testsuite/gas/riscv/option-arch-dis.d、path:gas/testsuite/gas/riscv/option-norvc.d、path:opcodes/riscv-dis.c、token:risc-v、token:rv32
- 涉及文件：bfd/cpu-riscv.c、bfd/cpu-riscv.h、bfd/elfxx-riscv.c、bfd/elfxx-riscv.h、gas/NEWS、gas/config.in、gas/config/tc-riscv.c、gas/configure、gas/configure.ac、gas/doc/c-riscv.texi、gas/testsuite/gas/riscv/attribute-01.d、gas/testsuite/gas/riscv/attribute-02.d、gas/testsuite/gas/riscv/attribute-03.d、gas/testsuite/gas/riscv/attribute-04.d、gas/testsuite/gas/riscv/attribute-05.d、gas/testsuite/gas/riscv/attribute-06.d、gas/testsuite/gas/riscv/attribute-07.d、gas/testsuite/gas/riscv/imply-zicsr-zifencei-i2p0-misa-spec-2p2.d、gas/testsuite/gas/riscv/imply-zicsr-zifencei-i2p0.d、gas/testsuite/gas/riscv/march-fail-rv32iq-isa-2p2.d、gas/testsuite/gas/riscv/march-help.l、gas/testsuite/gas/riscv/march-ok-rv32iq-isa-20190608.d、gas/testsuite/gas/riscv/misa-spec-deprecated.d、gas/testsuite/gas/riscv/misa-spec-deprecated.l、gas/testsuite/gas/riscv/option-arch-attr.d、gas/testsuite/gas/riscv/option-arch-dis.d、gas/testsuite/gas/riscv/option-norvc.d、opcodes/riscv-dis.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 编译选项相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Keep -mno-relax branch relocations to labels in other sections

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T09:59:55Z
- 作者：kito-cheng；SHA：1d063f2605a3b331aedf55be1ed503e481d940ef
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/1d063f2605a3b331aedf55be1ed503e481d940ef)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gas/config/tc-riscv.c、path:gas/testsuite/gas/riscv/no-relax-branch-section.d、path:gas/testsuite/gas/riscv/no-relax-branch-section.s、token:risc-v
- 涉及文件：gas/config/tc-riscv.c、gas/testsuite/gas/riscv/no-relax-branch-section.d、gas/testsuite/gas/riscv/no-relax-branch-section.s
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Emit R\_RISCV\_ALIGN in norelax code after relaxable code

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T09:59:55Z
- 作者：kito-cheng；SHA：490f64fb1e168002cc5557e9840081792bd1938b
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/490f64fb1e168002cc5557e9840081792bd1938b)
- 规则判断：medium / compiler-option；打包候选：是，待人工评估
- 命中规则：keyword:compiler-option:option、path:gas/config/tc-riscv.c、path:gas/config/tc-riscv.h、path:gas/testsuite/gas/riscv/relax-align-3.s、path:gas/testsuite/gas/riscv/relax-align-3a.d、path:gas/testsuite/gas/riscv/relax-align-3b.d、path:gas/testsuite/gas/riscv/relax-align-3c.d、path:gas/testsuite/gas/riscv/relax-align-3d.d、token:risc-v、token:riscv
- 涉及文件：gas/config/tc-riscv.c、gas/config/tc-riscv.h、gas/testsuite/gas/riscv/relax-align-3.s、gas/testsuite/gas/riscv/relax-align-3a.d、gas/testsuite/gas/riscv/relax-align-3b.d、gas/testsuite/gas/riscv/relax-align-3c.d、gas/testsuite/gas/riscv/relax-align-3d.d
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 编译选项相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Treat R\_RISCV\_ALIGN as relaxable code for later alignment

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T09:59:55Z
- 作者：kito-cheng；SHA：7b17b2c03057d5c5eb425fecc890e3f88cc3a64b
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/7b17b2c03057d5c5eb425fecc890e3f88cc3a64b)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gas/config/tc-riscv.c、path:gas/testsuite/gas/riscv/relax-align-4.d、path:gas/testsuite/gas/riscv/relax-align-4.s、token:risc-v、token:riscv
- 涉及文件：gas/config/tc-riscv.c、gas/testsuite/gas/riscv/relax-align-4.d、gas/testsuite/gas/riscv/relax-align-4.s
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Recognize $x.&lt;any&gt; and $d.&lt;any&gt; mapping symbols

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T09:59:55Z
- 作者：jerryzj；SHA：8ef06497f39c013d98cf3cb08965a589189b240e
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/8ef06497f39c013d98cf3cb08965a589189b240e)
- 规则判断：medium / profile-abi；打包候选：是，待人工评估
- 命中规则：keyword:profile-abi:psabi、path:bfd/cpu-riscv.c、path:gas/testsuite/gas/riscv/mapping-suffix.d、path:gas/testsuite/gas/riscv/mapping-suffix.s、path:opcodes/riscv-dis.c、token:risc-v
- 涉及文件：bfd/cpu-riscv.c、gas/testsuite/gas/riscv/mapping-suffix.d、gas/testsuite/gas/riscv/mapping-suffix.s、opcodes/riscv-dis.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V Profile 或 ABI相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Use the 2-byte worst case for alignment in norvc code

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T09:59:55Z
- 作者：kito-cheng；SHA：eab691416cdba0d8a4e26d0301cf1e2b9ae910de
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/eab691416cdba0d8a4e26d0301cf1e2b9ae910de)
- 规则判断：medium / compiler-option；打包候选：是，待人工评估
- 命中规则：keyword:compiler-option:option、path:gas/config/tc-riscv.c、path:gas/testsuite/gas/riscv/mapping-dis.d、path:gas/testsuite/gas/riscv/mapping-symbols.d、path:gas/testsuite/gas/riscv/relax-align-2.d、path:gas/testsuite/gas/riscv/relax-align-3a.d、path:gas/testsuite/gas/riscv/relax-align-3b.d、path:gas/testsuite/gas/riscv/relax-align.d、path:ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、path:ld/testsuite/ld-riscv-elf/relax-align-1-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-1-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-1-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-1-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-1.s、path:ld/testsuite/ld-riscv-elf/relax-align-10-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-10-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-10-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-10-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-10.s、path:ld/testsuite/ld-riscv-elf/relax-align-11-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-11-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-11-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-11-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-11.s、path:ld/testsuite/ld-riscv-elf/relax-align-12-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-12-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-12-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-12-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-12.s、path:ld/testsuite/ld-riscv-elf/relax-align-2-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-2-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-2-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-2-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-2.s、path:ld/testsuite/ld-riscv-elf/relax-align-3-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-3-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-3-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-3-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-3.s、path:ld/testsuite/ld-riscv-elf/relax-align-4-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-4-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-4-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-4-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-4.s、path:ld/testsuite/ld-riscv-elf/relax-align-5-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-5-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-5-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-5-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-5.s、path:ld/testsuite/ld-riscv-elf/relax-align-6-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-6-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-6-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-6-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-6.s、path:ld/testsuite/ld-riscv-elf/relax-align-7-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-7-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-7-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-7-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-7.s、path:ld/testsuite/ld-riscv-elf/relax-align-8-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-8-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-8-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-8-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-8.s、path:ld/testsuite/ld-riscv-elf/relax-align-9-norelax.d、path:ld/testsuite/ld-riscv-elf/relax-align-9-norelax.norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-9-norvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-9-relax.rvc.d、path:ld/testsuite/ld-riscv-elf/relax-align-9.s、path:ld/testsuite/ld-riscv-elf/relax-align.ld、token:risc-v、token:riscv
- 涉及文件：gas/config/tc-riscv.c、gas/testsuite/gas/riscv/mapping-dis.d、gas/testsuite/gas/riscv/mapping-symbols.d、gas/testsuite/gas/riscv/relax-align-2.d、gas/testsuite/gas/riscv/relax-align-3a.d、gas/testsuite/gas/riscv/relax-align-3b.d、gas/testsuite/gas/riscv/relax-align.d、ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、ld/testsuite/ld-riscv-elf/relax-align-1-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-1-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-1-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-1-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-1.s、ld/testsuite/ld-riscv-elf/relax-align-10-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-10-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-10-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-10-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-10.s、ld/testsuite/ld-riscv-elf/relax-align-11-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-11-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-11-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-11-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-11.s、ld/testsuite/ld-riscv-elf/relax-align-12-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-12-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-12-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-12-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-12.s、ld/testsuite/ld-riscv-elf/relax-align-2-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-2-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-2-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-2-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-2.s、ld/testsuite/ld-riscv-elf/relax-align-3-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-3-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-3-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-3-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-3.s、ld/testsuite/ld-riscv-elf/relax-align-4-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-4-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-4-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-4-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-4.s、ld/testsuite/ld-riscv-elf/relax-align-5-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-5-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-5-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-5-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-5.s、ld/testsuite/ld-riscv-elf/relax-align-6-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-6-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-6-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-6-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-6.s、ld/testsuite/ld-riscv-elf/relax-align-7-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-7-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-7-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-7-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-7.s、ld/testsuite/ld-riscv-elf/relax-align-8-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-8-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-8-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-8-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-8.s、ld/testsuite/ld-riscv-elf/relax-align-9-norelax.d、ld/testsuite/ld-riscv-elf/relax-align-9-norelax.norvc.d、ld/testsuite/ld-riscv-elf/relax-align-9-norvc.d、ld/testsuite/ld-riscv-elf/relax-align-9-relax.rvc.d、ld/testsuite/ld-riscv-elf/relax-align-9.s、ld/testsuite/ld-riscv-elf/relax-align.ld
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 编译选项相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### match.pd: Fold sign-bit operations on reinterpreted floats \[PR64897\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T08:38:45Z
- 作者：ishevlyakov；SHA：4ecca2eba5a6932251248195cb4b2c348b240a01
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/4ecca2eba5a6932251248195cb4b2c348b240a01)
- 规则判断：medium / other；打包候选：否
- 命中规则：token:risc-v
- 涉及文件：gcc/match.pd、gcc/testsuite/gcc.dg/torture/pr64897.c、gcc/testsuite/gcc.dg/tree-ssa/pr64897-2.c、gcc/testsuite/gcc.dg/tree-ssa/pr64897-3.c、gcc/testsuite/gcc.dg/tree-ssa/pr64897-4.c、gcc/testsuite/gcc.dg/tree-ssa/pr64897-5.c、gcc/testsuite/gcc.dg/tree-ssa/pr64897-6.c、gcc/testsuite/gcc.dg/tree-ssa/pr64897-7.c、gcc/testsuite/gcc.dg/tree-ssa/pr64897.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### gdbserver: reject malformed agent expressions in gdb\_parse\_agent\_expr

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-24T18:01:27Z
- 作者：KevinBuettner；SHA：83330e3e9f113a240afb0b970aaa7402ecc50e63
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/83330e3e9f113a240afb0b970aaa7402ecc50e63)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:bug、keyword:bugfix:fix、keyword:bugfix:fixes、keyword:bugfix:regression、token:risc-v
- 涉及文件：gdb/testsuite/gdb.server/agent-expr-length.exp、gdbserver/ax.cc、gdbserver/ax.h、gdbserver/mem-break.cc、gdbserver/server.cc、gdbserver/tracepoint.cc
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[PR rtl/optimization/128767\] Simplify \(and \(xor ...\)\) sequence to \(and \(not ...\)\) form when possible

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-24T14:03:39Z
- 作者：JeffreyALaw；SHA：aae842ede5d7b575bbdc86ac309b1adcb28fca0e
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/aae842ede5d7b575bbdc86ac309b1adcb28fca0e)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:regression、keyword:hardware:k3、keyword:isa-extension:zbb、path:gcc/testsuite/gcc.target/riscv/zbb-andn-xor1-1.c、path:gcc/testsuite/gcc.target/riscv/zbb-andn-xor1-2.c、path:gcc/testsuite/gcc.target/riscv/zbb-andn-xor1-3.c、path:gcc/testsuite/gcc.target/riscv/zbb-andn-xor1-4.c、token:risc-v、token:riscv
- 涉及文件：gcc/simplify-rtx.cc、gcc/testsuite/gcc.target/aarch64/bic-1.c、gcc/testsuite/gcc.target/riscv/zbb-andn-xor1-1.c、gcc/testsuite/gcc.target/riscv/zbb-andn-xor1-2.c、gcc/testsuite/gcc.target/riscv/zbb-andn-xor1-3.c、gcc/testsuite/gcc.target/riscv/zbb-andn-xor1-4.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Regenerate opt urls

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-24T13:33:40Z
- 作者：kito-cheng；SHA：4eb9ae73c1befb94606ef3ada181c7ff18748d77
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/4eb9ae73c1befb94606ef3ada181c7ff18748d77)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv.opt.urls、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv.opt.urls
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Free temporary AVL reaching-definition bitmaps

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-24T05:24:04Z
- 作者：majin2020；SHA：537d251e84e6b9624d80dc434dfdb1698909c129
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/537d251e84e6b9624d80dc434dfdb1698909c129)
- 规则判断：medium / vector-crypto-hypervisor；打包候选：是，待人工评估
- 命中规则：keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-vsetvl.cc、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-vsetvl.cc
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 向量、密码学或虚拟化相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Remove unused target attribute parser member

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-24T05:22:32Z
- 作者：majin2020；SHA：6c9d2dd61fe12bd117d502b3b9970827bf372ef7
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/6c9d2dd61fe12bd117d502b3b9970827bf372ef7)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:gcc/config/riscv/riscv-target-attr.cc、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-target-attr.cc
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix target attribute subset list ownership \[PR128959\]

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-24T05:22:19Z
- 作者：majin2020；SHA：8cbb02a093f8adc13943405f8a4556c76432de93
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/8cbb02a093f8adc13943405f8a4556c76432de93)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、path:gcc/config/riscv/riscv-target-attr.cc、path:gcc/testsuite/gcc.target/riscv/target-attr-invalid-xlen-32.c、path:gcc/testsuite/gcc.target/riscv/target-attr-invalid-xlen-64.c、token:risc-v、token:riscv
- 涉及文件：gcc/config/riscv/riscv-target-attr.cc、gcc/testsuite/gcc.target/riscv/target-attr-invalid-xlen-32.c、gcc/testsuite/gcc.target/riscv/target-attr-invalid-xlen-64.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Fix segment store costing and update segment permute costs

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-24T01:11:16Z
- 作者：ZhongyaoChen；SHA：8a4b35aca20f1fe76049db2b40803b223a1e4bc6
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/8a4b35aca20f1fe76049db2b40803b223a1e4bc6)
- 规则判断：medium / bugfix；打包候选：是，待人工评估
- 命中规则：keyword:bugfix:fix、keyword:isa-extension:zve64d、keyword:isa-extension:zve64f、keyword:vector-crypto-hypervisor:vector、path:gcc/config/riscv/riscv-vector-costs.cc、path:gcc/config/riscv/riscv.cc、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp-1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp-3.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp-5.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/zve64d-1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/zve64f-1.c、token:risc-v、token:riscv、token:rv64
- 涉及文件：gcc/config/riscv/riscv-vector-costs.cc、gcc/config/riscv/riscv.cc、gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp-1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp-3.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp-5.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/zve64d-1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/zve64f-1.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 问题修复相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：建议人工核对上游状态和适用版本，并完成构建及回归测试后再决定打包。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### riscv: relocate IFUNC references from non-alloc sections as STT\_FUNC

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-23T12:46:03Z
- 作者：Vedsaga；SHA：cda5e335fee83c5bdfc9023f6c429e1bd8140b2e
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/cda5e335fee83c5bdfc9023f6c429e1bd8140b2e)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:bfd/elfnn-riscv.c、path:ld/testsuite/ld-riscv-elf/ifunc-debug-nonalloc.d、path:ld/testsuite/ld-riscv-elf/ifunc-debug-nonalloc.s、path:ld/testsuite/ld-riscv-elf/ifunc-global-debug-nonalloc.d、path:ld/testsuite/ld-riscv-elf/ifunc-global-debug-nonalloc.s、path:ld/testsuite/ld-riscv-elf/ifunc-global-plain-nonalloc.d、path:ld/testsuite/ld-riscv-elf/ifunc-global-plain-nonalloc.s、path:ld/testsuite/ld-riscv-elf/ifunc-note-nonalloc.d、path:ld/testsuite/ld-riscv-elf/ifunc-note-nonalloc.s、path:ld/testsuite/ld-riscv-elf/ifunc-plain-nonalloc.d、path:ld/testsuite/ld-riscv-elf/ifunc-plain-nonalloc.s、path:ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、token:riscv
- 涉及文件：bfd/elfnn-riscv.c、ld/testsuite/ld-riscv-elf/ifunc-debug-nonalloc.d、ld/testsuite/ld-riscv-elf/ifunc-debug-nonalloc.s、ld/testsuite/ld-riscv-elf/ifunc-global-debug-nonalloc.d、ld/testsuite/ld-riscv-elf/ifunc-global-debug-nonalloc.s、ld/testsuite/ld-riscv-elf/ifunc-global-plain-nonalloc.d、ld/testsuite/ld-riscv-elf/ifunc-global-plain-nonalloc.s、ld/testsuite/ld-riscv-elf/ifunc-note-nonalloc.d、ld/testsuite/ld-riscv-elf/ifunc-note-nonalloc.s、ld/testsuite/ld-riscv-elf/ifunc-plain-nonalloc.d、ld/testsuite/ld-riscv-elf/ifunc-plain-nonalloc.s、ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Make Ss imply Zicsr

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-23T06:38:59Z
- 作者：pz9115；SHA：edf055957924fe69920126c2c1b18fddfce31c45
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/edf055957924fe69920126c2c1b18fddfce31c45)
- 规则判断：medium / other；打包候选：否
- 命中规则：path:bfd/elfxx-riscv.c、path:gas/testsuite/gas/riscv/imply-ss-zicsr.s、path:gas/testsuite/gas/riscv/imply-ss1p11-zicsr.d、path:gas/testsuite/gas/riscv/imply-ss1p13-zicsr.d、token:risc-v、token:riscv、token:rv64
- 涉及文件：bfd/elfxx-riscv.c、gas/testsuite/gas/riscv/imply-ss-zicsr.s、gas/testsuite/gas/riscv/imply-ss1p11-zicsr.d、gas/testsuite/gas/riscv/imply-ss1p13-zicsr.d
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为中；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。


## 低优先级

### \[RISC-V\] Minor testsuite adjustments after recent cost model changes

- 仓库：gcc-mirror/gcc；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-29T03:39:16Z
- 作者：Jeff Law；SHA：d3a7f2b23da69b2876bfbfc4e0a5f4b8b3ee9898
- 来源：[原始记录](https://github.com/gcc-mirror/gcc/commit/d3a7f2b23da69b2876bfbfc4e0a5f4b8b3ee9898)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:testsuite、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/max-vect-1.c、path:gcc/testsuite/gcc.target/riscv/rvv/autovec/max-vect-2.c、test-only、token:risc-v、token:riscv、token:rv64
- 涉及文件：gcc/testsuite/gcc.target/riscv/rvv/autovec/max-vect-1.c、gcc/testsuite/gcc.target/riscv/rvv/autovec/max-vect-2.c
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### ld: RISC-V: Select the matching emulation for Zcmt tests

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-26T10:34:51Z
- 作者：pz9115；SHA：1b92b50d1ca485b090c841b8bc755a6ba6f159ee
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/1b92b50d1ca485b090c841b8bc755a6ba6f159ee)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:tests、path:ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、path:ld/testsuite/ld-riscv-elf/table-jump-address-edge-default.d、path:ld/testsuite/ld-riscv-elf/table-jump-address-edge.d、path:ld/testsuite/ld-riscv-elf/table-jump-page-jal.d、path:ld/testsuite/ld-riscv-elf/table-jump-page.d、path:ld/testsuite/ld-riscv-elf/table-jump-relax-tbljal.d、path:ld/testsuite/ld-riscv-elf/table-jump-rv32.d、path:ld/testsuite/ld-riscv-elf/table-jump-tbljal-options.d、path:ld/testsuite/ld-riscv-elf/table-jump-tbljal-zcmt-rv32.d、path:ld/testsuite/ld-riscv-elf/table-jump-vma-lma.d、path:ld/testsuite/ld-riscv-elf/table-jump-weak-base-rv32-no-table.d、path:ld/testsuite/ld-riscv-elf/table-jump-weak-base-rv32.d、test-only、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、ld/testsuite/ld-riscv-elf/table-jump-address-edge-default.d、ld/testsuite/ld-riscv-elf/table-jump-address-edge.d、ld/testsuite/ld-riscv-elf/table-jump-page-jal.d、ld/testsuite/ld-riscv-elf/table-jump-page.d、ld/testsuite/ld-riscv-elf/table-jump-relax-tbljal.d、ld/testsuite/ld-riscv-elf/table-jump-rv32.d、ld/testsuite/ld-riscv-elf/table-jump-tbljal-options.d、ld/testsuite/ld-riscv-elf/table-jump-tbljal-zcmt-rv32.d、ld/testsuite/ld-riscv-elf/table-jump-vma-lma.d、ld/testsuite/ld-riscv-elf/table-jump-weak-base-rv32-no-table.d、ld/testsuite/ld-riscv-elf/table-jump-weak-base-rv32.d
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### \[gdb\] Fix typo setup -&gt; set up

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-25T20:03:06Z
- 作者：vries；SHA：9ad03c9308e2dc3b12f0fbdd5900fb5d9c2ec87d
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/9ad03c9308e2dc3b12f0fbdd5900fb5d9c2ec87d)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:typo、path:gdb/riscv-tdep.c
- 涉及文件：gdb/aarch64-linux-tdep.c、gdb/amd64-tdep.c、gdb/avr-tdep.c、gdb/bfin-tdep.c、gdb/coffread.c、gdb/completer.c、gdb/corelow.c、gdb/disasm.c、gdb/disasm.h、gdb/doc/gdb.texinfo、gdb/elfread.c、gdb/f-exp-parser.h、gdb/h8300-tdep.c、gdb/i386-tdep.c、gdb/ia64-tdep.h、gdb/infcall.c、gdb/infcmd.c、gdb/inferior.c、gdb/infrun.c、gdb/linespec.c、gdb/linux-nat.c、gdb/lm32-tdep.c、gdb/m68hc11-tdep.c、gdb/m68k-tdep.c、gdb/machoread.c、gdb/mips-netbsd-tdep.c、gdb/nat/aarch64-linux-hw-point.c、gdb/ppc-linux-tdep.c、gdb/python/py-connection.c、gdb/python/python-internal.h、gdb/remote.c、gdb/riscv-tdep.c、gdb/rs6000-tdep.c、gdb/sh-tdep.c、gdb/symtab.c、gdb/testsuite/README、gdb/testsuite/gdb.ada/scoped\_watch.exp、gdb/testsuite/gdb.ada/watch\_arg.exp、gdb/testsuite/gdb.ada/watch\_minus\_l.exp、gdb/testsuite/gdb.base/infcall-failure.exp、gdb/testsuite/gdb.debuginfod/crc\_mismatch.exp、gdb/testsuite/gdb.debuginfod/fetch\_src\_and\_symbols.exp、gdb/testsuite/gdb.dwarf2/dw2-symtab-includes-lookup.exp、gdb/testsuite/gdb.multi/multi-remote-target.exp、gdb/testsuite/gdb.reverse/finish-reverse-next.c、gdb/testsuite/lib/gdb.exp、gdb/tid-parse.c、gdb/tui/tui-io.c、gdb/tui/tui-io.h、gdb/tui/tui-winsource.c、gdb/tui/tui.c、gdb/v850-tdep.c、gdb/value.h、gdb/xcoffread.c、gdb/xstormy16-tdep.c、gdbserver/linux-aarch64-low.cc、gdbserver/linux-ppc-low.cc、gdbserver/mem-break.cc、gdbserver/server.cc
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。

### RISC-V: Add Zcmt table-jump linker tests

- 仓库：RTEMS/sourceware-mirror-binutils-gdb；类型：commit；状态：已合入
- 提交时间（committer date）（UTC）：2026-11-23T09:25:24Z
- 作者：pz9115；SHA：a34d63024ac0248814335758c85203554b1d8cfa
- 来源：[原始记录](https://github.com/RTEMS/sourceware-mirror-binutils-gdb/commit/a34d63024ac0248814335758c85203554b1d8cfa)
- 规则判断：low / other；打包候选：否
- 命中规则：low-value:tests、path:ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、path:ld/testsuite/ld-riscv-elf/table-jump-addend.d、path:ld/testsuite/ld-riscv-elf/table-jump-addend.s、path:ld/testsuite/ld-riscv-elf/table-jump-base-collision.d、path:ld/testsuite/ld-riscv-elf/table-jump-base-collision.s、path:ld/testsuite/ld-riscv-elf/table-jump-base-local-collision.d、path:ld/testsuite/ld-riscv-elf/table-jump-base-local-collision.s、path:ld/testsuite/ld-riscv-elf/table-jump-be32-bytes.d、path:ld/testsuite/ld-riscv-elf/table-jump-be32-text.d、path:ld/testsuite/ld-riscv-elf/table-jump-be64-bytes.d、path:ld/testsuite/ld-riscv-elf/table-jump-be64-text.d、path:ld/testsuite/ld-riscv-elf/table-jump-benefit.d、path:ld/testsuite/ld-riscv-elf/table-jump-benefit.s、path:ld/testsuite/ld-riscv-elf/table-jump-default-jvt-relocs.d、path:ld/testsuite/ld-riscv-elf/table-jump-default-jvt-symbol.d、path:ld/testsuite/ld-riscv-elf/table-jump-default-jvt.d、path:ld/testsuite/ld-riscv-elf/table-jump-default-no-jvt.d、path:ld/testsuite/ld-riscv-elf/table-jump-disable-relax-reverse.d、path:ld/testsuite/ld-riscv-elf/table-jump-disable-relax.d、path:ld/testsuite/ld-riscv-elf/table-jump-dump-unknown.d、path:ld/testsuite/ld-riscv-elf/table-jump-emit-relocs.d、path:ld/testsuite/ld-riscv-elf/table-jump-equal-benefit.d、path:ld/testsuite/ld-riscv-elf/table-jump-equal-benefit.s、path:ld/testsuite/ld-riscv-elf/table-jump-gc-comdat-symbol.d、path:ld/testsuite/ld-riscv-elf/table-jump-gc-comdat.d、path:ld/testsuite/ld-riscv-elf/table-jump-gc-comdat.s、path:ld/testsuite/ld-riscv-elf/table-jump-gc-dead-symbol.d、path:ld/testsuite/ld-riscv-elf/table-jump-gc-dead.d、path:ld/testsuite/ld-riscv-elf/table-jump-gc-dead.s、path:ld/testsuite/ld-riscv-elf/table-jump-jalt.d、path:ld/testsuite/ld-riscv-elf/table-jump-jt.d、path:ld/testsuite/ld-riscv-elf/table-jump-multiple-local-sym-2.s、path:ld/testsuite/ld-riscv-elf/table-jump-multiple-local-sym.d、path:ld/testsuite/ld-riscv-elf/table-jump-multiple-local-sym.s、path:ld/testsuite/ld-riscv-elf/table-jump-no-benefit-jvt-ref.d、path:ld/testsuite/ld-riscv-elf/table-jump-no-benefit-jvt-ref.s、path:ld/testsuite/ld-riscv-elf/table-jump-no-benefit-section.d、path:ld/testsuite/ld-riscv-elf/table-jump-no-benefit-symbol.d、path:ld/testsuite/ld-riscv-elf/table-jump-no-benefit.s、path:ld/testsuite/ld-riscv-elf/table-jump-no-relax-tbljal.d、path:ld/testsuite/ld-riscv-elf/table-jump-no-relo-1.s、path:ld/testsuite/ld-riscv-elf/table-jump-no-relo-2.s、path:ld/testsuite/ld-riscv-elf/table-jump-no-relo.d、path:ld/testsuite/ld-riscv-elf/table-jump-no-zcmt.d、path:ld/testsuite/ld-riscv-elf/table-jump-no-zcmt.s、path:ld/testsuite/ld-riscv-elf/table-jump-norelax.d、path:ld/testsuite/ld-riscv-elf/table-jump-norelax.s、path:ld/testsuite/ld-riscv-elf/table-jump-overflow.d、path:ld/testsuite/ld-riscv-elf/table-jump-overflow.s、path:ld/testsuite/ld-riscv-elf/table-jump-pie-relocs.d、path:ld/testsuite/ld-riscv-elf/table-jump-pie-text.d、path:ld/testsuite/ld-riscv-elf/table-jump-pie.d、path:ld/testsuite/ld-riscv-elf/table-jump-pie.s、path:ld/testsuite/ld-riscv-elf/table-jump-relax-tbljal.d、path:ld/testsuite/ld-riscv-elf/table-jump-rv32.d、path:ld/testsuite/ld-riscv-elf/table-jump-rv32.s、path:ld/testsuite/ld-riscv-elf/table-jump-shared-relocs.d、path:ld/testsuite/ld-riscv-elf/table-jump-shared-symbol.d、path:ld/testsuite/ld-riscv-elf/table-jump-shared-text.d、path:ld/testsuite/ld-riscv-elf/table-jump-shared.d、path:ld/testsuite/ld-riscv-elf/table-jump-shared.s、path:ld/testsuite/ld-riscv-elf/table-jump-shorten-first.d、path:ld/testsuite/ld-riscv-elf/table-jump-shorten-first.s、path:ld/testsuite/ld-riscv-elf/table-jump-strip-symbol.d、path:ld/testsuite/ld-riscv-elf/table-jump-symbol-policy.d、path:ld/testsuite/ld-riscv-elf/table-jump-tbljal-options.d、path:ld/testsuite/ld-riscv-elf/table-jump-tbljal-zcmt-rv32.d、path:ld/testsuite/ld-riscv-elf/table-jump-vma-lma.d、path:ld/testsuite/ld-riscv-elf/table-jump-vma-lma.ld、path:ld/testsuite/ld-riscv-elf/table-jump-vma-zero.d、path:ld/testsuite/ld-riscv-elf/table-jump-vma-zero.ld、path:ld/testsuite/ld-riscv-elf/table-jump-vma-zero.s、path:ld/testsuite/ld-riscv-elf/table-jump-weak-base-disabled.d、path:ld/testsuite/ld-riscv-elf/table-jump-weak-base-no-table-section.d、path:ld/testsuite/ld-riscv-elf/table-jump-weak-base-no-table.d、path:ld/testsuite/ld-riscv-elf/table-jump-weak-base-rv32-no-table.d、path:ld/testsuite/ld-riscv-elf/table-jump-weak-base-rv32.d、path:ld/testsuite/ld-riscv-elf/table-jump-weak-base.d、path:ld/testsuite/ld-riscv-elf/table-jump-weak-base.ld、path:ld/testsuite/ld-riscv-elf/table-jump-weak-base.s、path:ld/testsuite/ld-riscv-elf/table-jump-zcd-conflict.d、path:ld/testsuite/ld-riscv-elf/table-jump-zcmt-no-zca.d、path:ld/testsuite/ld-riscv-elf/table-jump-zcmt-no-zca.s、path:ld/testsuite/ld-riscv-elf/table-jump-zcmt-no-zicsr.d、path:ld/testsuite/ld-riscv-elf/table-jump-zcmt-no-zicsr.s、path:ld/testsuite/ld-riscv-elf/table-jump.ld、path:ld/testsuite/ld-riscv-elf/table-jump.s、test-only、token:risc-v、token:riscv、token:rv32、token:rv64
- 涉及文件：ld/testsuite/ld-riscv-elf/ld-riscv-elf.exp、ld/testsuite/ld-riscv-elf/table-jump-addend.d、ld/testsuite/ld-riscv-elf/table-jump-addend.s、ld/testsuite/ld-riscv-elf/table-jump-base-collision.d、ld/testsuite/ld-riscv-elf/table-jump-base-collision.s、ld/testsuite/ld-riscv-elf/table-jump-base-local-collision.d、ld/testsuite/ld-riscv-elf/table-jump-base-local-collision.s、ld/testsuite/ld-riscv-elf/table-jump-be32-bytes.d、ld/testsuite/ld-riscv-elf/table-jump-be32-text.d、ld/testsuite/ld-riscv-elf/table-jump-be64-bytes.d、ld/testsuite/ld-riscv-elf/table-jump-be64-text.d、ld/testsuite/ld-riscv-elf/table-jump-benefit.d、ld/testsuite/ld-riscv-elf/table-jump-benefit.s、ld/testsuite/ld-riscv-elf/table-jump-default-jvt-relocs.d、ld/testsuite/ld-riscv-elf/table-jump-default-jvt-symbol.d、ld/testsuite/ld-riscv-elf/table-jump-default-jvt.d、ld/testsuite/ld-riscv-elf/table-jump-default-no-jvt.d、ld/testsuite/ld-riscv-elf/table-jump-disable-relax-reverse.d、ld/testsuite/ld-riscv-elf/table-jump-disable-relax.d、ld/testsuite/ld-riscv-elf/table-jump-dump-unknown.d、ld/testsuite/ld-riscv-elf/table-jump-emit-relocs.d、ld/testsuite/ld-riscv-elf/table-jump-equal-benefit.d、ld/testsuite/ld-riscv-elf/table-jump-equal-benefit.s、ld/testsuite/ld-riscv-elf/table-jump-gc-comdat-symbol.d、ld/testsuite/ld-riscv-elf/table-jump-gc-comdat.d、ld/testsuite/ld-riscv-elf/table-jump-gc-comdat.s、ld/testsuite/ld-riscv-elf/table-jump-gc-dead-symbol.d、ld/testsuite/ld-riscv-elf/table-jump-gc-dead.d、ld/testsuite/ld-riscv-elf/table-jump-gc-dead.s、ld/testsuite/ld-riscv-elf/table-jump-jalt.d、ld/testsuite/ld-riscv-elf/table-jump-jt.d、ld/testsuite/ld-riscv-elf/table-jump-multiple-local-sym-2.s、ld/testsuite/ld-riscv-elf/table-jump-multiple-local-sym.d、ld/testsuite/ld-riscv-elf/table-jump-multiple-local-sym.s、ld/testsuite/ld-riscv-elf/table-jump-no-benefit-jvt-ref.d、ld/testsuite/ld-riscv-elf/table-jump-no-benefit-jvt-ref.s、ld/testsuite/ld-riscv-elf/table-jump-no-benefit-section.d、ld/testsuite/ld-riscv-elf/table-jump-no-benefit-symbol.d、ld/testsuite/ld-riscv-elf/table-jump-no-benefit.s、ld/testsuite/ld-riscv-elf/table-jump-no-relax-tbljal.d、ld/testsuite/ld-riscv-elf/table-jump-no-relo-1.s、ld/testsuite/ld-riscv-elf/table-jump-no-relo-2.s、ld/testsuite/ld-riscv-elf/table-jump-no-relo.d、ld/testsuite/ld-riscv-elf/table-jump-no-zcmt.d、ld/testsuite/ld-riscv-elf/table-jump-no-zcmt.s、ld/testsuite/ld-riscv-elf/table-jump-norelax.d、ld/testsuite/ld-riscv-elf/table-jump-norelax.s、ld/testsuite/ld-riscv-elf/table-jump-overflow.d、ld/testsuite/ld-riscv-elf/table-jump-overflow.s、ld/testsuite/ld-riscv-elf/table-jump-pie-relocs.d、ld/testsuite/ld-riscv-elf/table-jump-pie-text.d、ld/testsuite/ld-riscv-elf/table-jump-pie.d、ld/testsuite/ld-riscv-elf/table-jump-pie.s、ld/testsuite/ld-riscv-elf/table-jump-relax-tbljal.d、ld/testsuite/ld-riscv-elf/table-jump-rv32.d、ld/testsuite/ld-riscv-elf/table-jump-rv32.s、ld/testsuite/ld-riscv-elf/table-jump-shared-relocs.d、ld/testsuite/ld-riscv-elf/table-jump-shared-symbol.d、ld/testsuite/ld-riscv-elf/table-jump-shared-text.d、ld/testsuite/ld-riscv-elf/table-jump-shared.d、ld/testsuite/ld-riscv-elf/table-jump-shared.s、ld/testsuite/ld-riscv-elf/table-jump-shorten-first.d、ld/testsuite/ld-riscv-elf/table-jump-shorten-first.s、ld/testsuite/ld-riscv-elf/table-jump-strip-symbol.d、ld/testsuite/ld-riscv-elf/table-jump-symbol-policy.d、ld/testsuite/ld-riscv-elf/table-jump-tbljal-options.d、ld/testsuite/ld-riscv-elf/table-jump-tbljal-zcmt-rv32.d、ld/testsuite/ld-riscv-elf/table-jump-vma-lma.d、ld/testsuite/ld-riscv-elf/table-jump-vma-lma.ld、ld/testsuite/ld-riscv-elf/table-jump-vma-zero.d、ld/testsuite/ld-riscv-elf/table-jump-vma-zero.ld、ld/testsuite/ld-riscv-elf/table-jump-vma-zero.s、ld/testsuite/ld-riscv-elf/table-jump-weak-base-disabled.d、ld/testsuite/ld-riscv-elf/table-jump-weak-base-no-table-section.d、ld/testsuite/ld-riscv-elf/table-jump-weak-base-no-table.d、ld/testsuite/ld-riscv-elf/table-jump-weak-base-rv32-no-table.d、ld/testsuite/ld-riscv-elf/table-jump-weak-base-rv32.d、ld/testsuite/ld-riscv-elf/table-jump-weak-base.d、ld/testsuite/ld-riscv-elf/table-jump-weak-base.ld、ld/testsuite/ld-riscv-elf/table-jump-weak-base.s、ld/testsuite/ld-riscv-elf/table-jump-zcd-conflict.d、ld/testsuite/ld-riscv-elf/table-jump-zcmt-no-zca.d、ld/testsuite/ld-riscv-elf/table-jump-zcmt-no-zca.s、ld/testsuite/ld-riscv-elf/table-jump-zcmt-no-zicsr.d、ld/testsuite/ld-riscv-elf/table-jump-zcmt-no-zicsr.s、ld/testsuite/ld-riscv-elf/table-jump.ld、ld/testsuite/ld-riscv-elf/table-jump.s
- 分析方式：仅规则分析
- 中文摘要：检测到 RISC-V 其他变更相关更新，请结合原始标题和链接核对。
- 影响：规则优先级为低；未验证构建、运行或发布状态。
- 打包建议：保留跟踪，暂不列为优先打包候选；需结合实际版本和测试结果人工评估。
- 分析警告：LLM 请求失败或响应无效，使用规则结果。
