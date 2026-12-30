# revc

**作者：ftop学长**

revc 是面向 AI 的反编译引擎：**C++ 开发，二进制仅 6 MB，启动快、内存占用低、省token**。覆盖 APK、AAB、DEX/CDEX、ELF、Flutter/Dart、Unity IL2CPP、资源的解包与打包，直接输出 AI 可消费的结构化结果。

![revc 宣传图](assets/revc-banner.png)

## 编译产物

### 🔥 开发不易，用了夸克网盘，支持一下！ 📦 **[点击下载 revc（夸克网盘）](https://pan.quark.cn/s/d71e8c49bc37)**

| 产物                   | 系统 / 架构         | 大小          |   用途 |
| -------------------- | --------------- | ----------- | ---: |
| `revc-linux-x86_64`  | Linux / x86\_64 | **6.0 MiB** |  云逆向 |
| `revc-android-arm64` | Android / arm64 | **6.3 MiB** | 真机逆向 |

## 亮点

- **AI-first 输出**：专为 AI 设计而非供人使用的反编译器，没有全量反编译 Java 伪代码的冗余，也没有 ASC 的激进；原生支持 JSONL、稳定 ID、地址定位、分页与显式不确定性标记。
- **体积小巧约 6 MB 单文件**：Linux 6.0 MiB、Android 6.3 MiB。
- **多生态统一**：DEX、native、Flutter/Dart、IL2CPP、ARSC、AXML、assets 共用 `load → 查询 → 修改 → 打包` 工作流。
- **地址可追溯**：反编译带 `code_off` 和 `statements[{addr,text}]`；`method ir` 提供基本块、CFG 边、指令 `refs/target`、try/switch。
- **端到端回包**：manifest、resources.arsc、assets、DEX、`.so` 字节补丁（`native patch`）修改后可直接重打包、签名、验签。
- **APK + AAB**：支持读写 manifest/DEX/资源/assets，AAB 保留模块与 `BundleConfig.pb`、JAR v1 签名；重打包产物已通过 bundletool 交叉验证。
- **宿主 + 真机**：同一套命令在 Linux 与 Android arm64 上运行，真机可直接分析手机内的 APK。
- **省 token**：`--limit/--offset`、`method context`、`--with smali,xref,strings`；`method smali` 比整类 Java 更适合按需读取。

## 实测覆盖

真机（Redmi K30i / Android 12 / arm64）逐条跑过 27 个真实 App，181 KB ~ 2.11 GB；云服务器上已完成约 200 个真实 App 的全面测试（含 0.2.10 新一轮 100 App 测试审计），覆盖 Android/DEX、Flutter/Dart 多版本、native、IL2CPP、资源与重打包全链路。以下为代表性样本：

| App | 大小 | 结果 |
| --- | --- | --- |
| 剪映 | 322 MB | 42 dex / 293,551 类，索引 86.5 s |
| 微信 | 255 MB | 227,802 类 / 841,611 方法 / 174 so |
| Chrome（+21 split） | 238 MB | 3 dex / 30,357 类，split 内类可反编译 |
| 智慧校园 | 75 MB | Dart 2.19.6 完整解析 |
| 中国移动云盘 | 114.6 MB | 壳内 Dart 3.10.7 完整恢复 |
| gkld / 快加速 | 172.6 / 33.6 MB | Dart 3.9.2 / 3.13.0 完整解析 |
| PUBG | 2.11 GB | load 48 s 不崩溃 |

完整数据见 [真机批量实测-20261228.md](../开发/真机批量实测-20261228.md)。

***

## 能力对照

评分5 分制，按“AI 驱动 Android + native 综合分析”场景主观评估

| 能力             |  revc |  JADX | apktool | Ghidra |   IDA | radare2 |
| -------------- | ----: | ----: | ------: | -----: | ----: | ------: |
| Java 语义还原      |   ★★★ | ★★★★★ |       ★ |      — |     — |       ★ |
| smali 读取/编辑    | ★★★★★ |    ★★ |   ★★★★★ |      — |     — |      ★★ |
| native 反编译     |  ★★★★ |     — |       — |  ★★★★★ | ★★★★★ |    ★★★★ |
| Flutter / Dart |  ★★★★ |     — |       — |      — |     — |       — |
| Unity IL2CPP   |  ★★★★ |     — |       — |      — |     — |       — |
| 资源/manifest 编辑 | ★★★★★ |    ★★ |   ★★★★★ |      — |     — |       ★ |
| APK 重打包/签名     | ★★★★★ |     — |    ★★★★ |      — |     — |       — |
| AAB 读取/写回      |  ★★★★ |    ★★ |      ★★ |      — |     — |       — |
| AI / JSON 输出   | ★★★★★ |    ★★ |       ★ |      — |     — |      ★★ |
| 安装体积           | ★★★★★ |    ★★ |    ★★★★ |      ★ |     ★ |    ★★★★ |
| 内存/启动          |  ★★★★ |    ★★ |     ★★★ |     ★★ |    ★★ |    ★★★★ |
| 一体化程度          | ★★★★★ |    ★★ |     ★★★ |      ★ |     ★ |      ★★ |
| 综合             | ★★★★½ |   ★★½ |     ★★★ |   ★★½ |   ★★½ |    ★★½ |

### AI 接入形态

MCP 和 Skill 不是独立引擎，实际能力取决于它们封装的后端；这里按“常见 MCP 服务器 / 常见逆向 Skill”评估。

| 维度      | revc           | 传统 MCP           | Skill       |
| ------- | ------------------ | ---------------- | ----------- |
| 接口      | 命令行 + JSONL        | JSON-RPC 工具调用    | 提示词 + 脚本/命令 |
| 固定上下文开销 | 低，按需 `schema`      | 中到高，工具 schema 常驻 | 低到中         |
| 结构化输出   | 强，稳定 ID/地址/`_meta` | 强，取决于服务器         | 取决于脚本       |
| 状态与缓存   | 磁盘索引，可复用           | 服务器内存态，冷启动慢      | 依赖宿主与缓存     |
| 冷启动     | 毫秒到秒级              | 秒到分钟（JVM/Ghidra） | 取决于后端       |
| 可组合性    | 高，命令可串联            | 中，受工具集限制         | 高，可编排       |
| AI 友好度  | 高                  | 中                | 高           |
| AI 工作流  | ★★★★★              | ★★★              | ★★★★        |

***

## 能力详解

### 索引与输入

`load` 支持 APK、AAB、DEX/CDEX、ELF、DEX/so 目录，以及 `--split` / `--splits-dir` 加载 split APK。索引包含类、方法、字段、字符串、调用边、native 符号、JNI 绑定、Dart/IL2CPP 元数据，并持久化到 `--cache`。

CDEX（ART CompactDex，`cdex001`）会在加载/导入/打包时自动转码为标准 DEX，后续分析与编辑统一走标准链路，重打包输出标准 DEX；支持独立 `.cdex`、目录及 ZIP 内 `.cdex` 条目，暂不解析 VDEX 容器。

大 APK 逐个 DEX/.so 解析并流式写盘，内存峰值可控：4 GiB 容器可正常 `load` Alipay（峰值约 2.0 GiB）、Bilibili（约 3.2 GiB）等；设置 `REVC_MEM_TRACE=1` 可打印各阶段 `rss/peak`。

### DEX / Java

- 类/方法/字段浏览：`class list/show`、`dex list`。
- 反编译：`method decompile` 输出伪 Java，同时提供 `code_off`、`statements[{addr,text}]`、`warnings`、`partial`。
- smali：`method smali` 直接读方法体，也支持 `--format json`；`edit smali` 可写回。
- IR/CFG：`method ir` 输出基本块、边、指令、try/catch、switch。
- 上下文：`method context` 一次给出代码、调用方、被调方、字符串。
- 检索：`search`（类/方法/字段/字符串/native）、`strings`、`xref`（含 `--sites` 字符串引用点）、`callgraph`（支持 `--reverse`、`--cross`、`--edges`）。
- 重命名：`java annotate` 全局修改类/字段/方法显示名，只影响 revc 输出，不改 DEX。

### Native

- `native list/info/funcs/imports/exports/syms`：ELF 布局、ABI、符号、导入导出、JNI（只读分析）。
- `native decompile`：AArch64，JNI-aware，可配合 `native annotate`、`native type` 注入命名/类型。
- `native patch`：**改 `.so` 字节**。支持 `--vaddr SYM+0xN` / `--file-offset` + `--hex` / `--nop`，带 `--dry-run` 和 4 字节对齐校验。默认写 edit overlay，`package build` 时把补丁嵌进 APK/AAB 里的 `.so`；加 `--output` 则直接生成 patched `.so`。
- `jni map`：DEX native 方法与 `.so` 符号的绑定映射。
- `annotate/type` 是 revc 侧的命名/类型覆盖层，不改字节；要改字节用 `native patch`。
- `lib/<abi>/` 下不是 ELF 的 `.so`（加壳方加密 blob、`.zip.so` 内嵌包）在 `load` 时跳过并记录；`native info/funcs/decompile` 查这类路径会明确报 `skipped at load: not an ELF file`，与“路径写错”区分开。

### Flutter / Dart

- `dart list/libs/channels/strings/classes/funcs/fields/aot` 解析 AOT snapshot；`dart decompile/callgraph/addr` 支持反编译（常量池与语义提示）、调用链与崩溃 PC 映射。
- 支持 Dart 2.14–3.14，已用 24 个真实 APK 全链路验证；未知快照自动探测布局，fill 不完整时保留 **partial** 结果。
- `dart list` 标注 VM 版本、快照版本、布局支持与恢复状态；PC 按 `code_index - 1 - first_entry_with_code` 映射，`pc=0` 为无机器码的 LazyCompile/抽象桩；混淆快照仅输出保留名称。

### Unity IL2CPP

`il2cpp` 支持 metadata 浏览、类继承解析、方法与字段查询及 AArch64 反编译；重载方法用 `il2cpp methods` 的 `@index` 选择，也可用 `--metadata/--binary` 直接分析。

### Manifest / 资源 / assets

- `manifest show/summary/set`：读、摘要、修改 AXML；`manifest permission add/remove/list` 管理权限。
- `resource list/get/set/add/remove`：读写 APK 的 `resources.arsc` 与 AAB 的 `base/resources.pb`，支持 `--text/--int/--bool/--ref` 和 `--config`。
- `assets list/get/put/diff`：查看、提取、写入、对比 assets。
- 所有修改进入 edit overlay，不直接改源文件。

### 编辑

- `edit smali`：替换方法体，自动重组 DEX 并修复校验和。
- `edit patch`：`return_const`、`nop_method`、`bypass_call`、`replace_string`、`ir_patch`。
- `edit import-dex`：替换/导入 DEX，修复 header checksum；输入 CDEX 时自动转标准 DEX。
- `edit ir list|clear`：分析用伪代码修正。
- `edit validate/diff/history/status/revert`：校验、差异、历史、状态、回滚；所有编辑共用一条历史，支持 `--last` 或指定序号回退，无参数清空。

### 打包与签名

- `package build`：重打包 APK 或 AAB；APK 支持 v1+v2+v3，AAB 使用 JAR v1。
- `package sign`：对已有 APK/AAB 重新签名。
- `package verify`：验证 APK v1/v2/v3 或 AAB JAR 签名并输出签名证书 sha256。
- `package keystore init`：生成 2048 位 debug key/cert。

### AI / 工程化

- `schema`：机器可读的命令/参数表。
- `session [source]`：交互式会话。
- JSONL 契约：一行一个 JSON 对象；列表带 `_meta{total,offset,limit}`；错误为 `{"error":"...","code":N}`。

***

## 全部命令

| 命令                                                        | 说明                                                            |
| --------------------------------------------------------- | ------------------------------------------------------------- |
| `load <apk\|aab\|dex\|cdex\|elf\|dir>`                    | 建索引，CDEX 自动转标准 DEX；支持 `--split`、`--splits-dir`             |
| `info`                                                    | 索引摘要                                                          |
| `index status`                                            | 索引状态                                                          |
| `dex list`                                                | DEX 文件列表                                                      |
| `class list [filter]`                                     | 类列表，支持 `--limit/--offset`                                     |
| `class show <class>`                                      | 类成员                                                           |
| `class decompile <class> [--limit/--offset]`              | 批量反编译一个类的全部方法（省调用次数）                                          |
| `method decompile <class> <method> [proto]`               | 伪 Java，支持 `--with smali,xref,strings`                         |
| `method smali <class> <method> [proto]`                   | 方法 smali                                                      |
| `method ir <class> <method> [proto]`                      | CFG/指令/try/switch                                             |
| `method context <class> <method> [proto]`                 | 代码 + 调用方/被调方 + 字符串                                            |
| `java annotate set\|list\|clear`                          | Java 类/字段/方法显示名                                               |
| `search <text> [kind]`                                    | 符号/字符串搜索，默认加权排序，`--no-rank` 回到索引顺序                    |
| `strings [filter]`                                        | DEX 字符串                                                       |
| `xref <text>`                                             | 调用关系或字符串引用，支持 `--cross/--edges/--sites`                       |
| `callgraph <text>`                                        | 递归调用链，支持 `--depth/--reverse/--cross/--edges`                  |
| `native list`                                             | `.so` 列表与 ABI                                                 |
| `native info <lib>`                                       | ELF 布局与符号摘要                                                   |
| `native funcs\|imports\|exports\|syms [lib] [filter]`     | 符号查询；AArch64 无 `.symtab` 时按函数序言补全本地函数                    |
| `native decompile <lib> <func>`                           | AArch64  反编译                                                  |
| `native disasm <lib>`                                      | 未内置反汇编器（E_UNSUPPORTED；用 native decompile / objdump / Ghidra） |
| `native annotate set\|list\|clear`                        | native 命名/签名覆盖                                                |
| `native patch <lib> --vaddr A\|SYM+N --hex B\|--nop N`    | 按虚拟地址/符号+偏移/文件偏移改 `.so` 字节；默认写 edit overlay（`package build` 嵌入），带 `--output` 时直接输出 patched `.so`；支持 `--dry-run`/`--abi` |
| `native type set\|list\|clear`                            | struct/union/enum 定义                                          |
| `jni map [filter]`                                        | JNI 绑定映射                                                      |
| `dart list`                                               | Flutter/Dart 概况                                               |
| `dart libs [filter]`                                      | Dart 库                                                        |
| `dart channels [filter]`                                  | platform channel + DEX 桥                                      |
| `dart strings [filter]`                                   | Dart 字符串                                                      |
| `dart classes [filter]`                                   | Dart 类                                                        |
| `dart funcs [filter]`                                     | Dart 函数                                                       |
| `dart fields [filter]`                                    | Dart 字段                                                       |
| `dart aot [lib]`                                          | AOT snapshot/cluster census                                   |
| `dart decompile <owner.name\|name>`                       | 单函数反编译；标注 PP/x27 常量池、间接调用点、参数/返回签名、closure/async/exception 语义提示、async 状态机与 landing pad |
| `dart callgraph <owner.name\|name>`                       | Dart 调用图；直接调用 + `<virtual selector=...>` / `<closure ...>` / `<indirect ...>` |
| `dart addr <0xADDRESS>`                                   | 崩溃 PC → Dart 函数                                               |
| `il2cpp info\|classes\|class\|methods\|fields\|strings [filter]` | IL2CPP 元数据；`class` 给出单个类的方法+字段 |
| `il2cpp method\|decompile <Class.Method\|@INDEX>`         | 方法 RVA/字节/反编译                                                 |
| `manifest show\|summary`                                  | manifest 查看/摘要                                                |
| `manifest set <element> <attr> <value>`                   | 修改 manifest                                                   |
| `manifest permission add\|remove\|list`                   | 权限编辑                                                          |
| `resource list [filter]`                                  | ARSC 资源列表                                                     |
| `resource get <id\|type/name>`                            | 读资源                                                           |
| `resource set <id\|type/name> ...`                        | 改资源，支持 `--text/--int/--bool/--ref/--config`；AAB compound 用 `--text` 传 JSON/DSL |
| `resource add <type/name> ...`                            | 新增资源；AAB style/array/plurals/attr 同样用 `--text`                 |
| `resource remove <id\|type/name>`                         | 删除资源                                                          |
| `assets list [filter]`                                    | assets 列表                                                     |
| `assets get <path> [--output f]`                          | 提取 asset                                                      |
| `assets put <path> --file f\|--text s`                    | 写入 asset                                                      |
| `assets diff [filter]`                                    | overlay 与源对比                                                  |
| `edit smali <class> <method> [proto]`                     | 替换方法体，`--file/--text`                                         |
| `edit import-dex <entry> --file <dex>`                    | 替换/导入 DEX                                                     |
| `edit patch <json>`                                       | `return_const/nop_method/bypass_call/replace_string/ir_patch` |
| `edit ir list\|clear [class] [method]`                    | 分析用伪代码修正                                                      |
| `edit validate\|diff\|history\|status\|revert`            | 校验/差异/历史/状态/回滚                                                |
| `package build`                                           | 重打包 APK/AAB，支持 `--unsigned` 或 `--key/--cert`                  |
| `package sign`                                            | 对 APK/AAB 重新签名                                                |
| `package verify`                                          | 验签并输出 signer sha256                                           |
| `package keystore init`                                   | 生成 debug key/cert                                             |
| `schema`                                                  | 机器可读命令表                                                       |
| `session [source]`                                        | 交互式会话                                                         |
| `guide [scenario]`                                        | 按场景给出命令组合（java-trace/patch-rebuild/native-jni/flutter/il2cpp/crash-addr/resource-i18n/batch-class） |

常用参数：`--cache`、`--format json|text`、`--limit/--offset`、`--depth`、`--reverse`、`--cross`、`--edges`、`--sites`、`--with`、`--file/--text`、`--input/--output`、`--key/--cert`、`--unsigned`、`--metadata/--binary`、`--name/--signature`、`--fields/--kind`、`--config`、`--int/--bool/--ref`、`--rank/--no-rank`、`--split/--splits-dir`、`--pretty`、`--quiet`、`--yes`、`--last`。

***

## 快速开始

```bash
cd revc-src-20261127

# 宿主
./scripts/build_release.sh host

# Android（按实际 NDK 路径替换）
ANDROID_NDK=/path/to/android-ndk-r27c ./scripts/build_release.sh android
```

产物在 `dist/`；发布时把两个二进制同步到项目根目录。

```bash
revc load app.apk --cache ./c
revc info --cache ./c
revc class list --cache ./c --limit 20
revc class show 'Lcom/x/Y;' --cache ./c
revc method smali 'Lcom/x/Y;' check --cache ./c
revc method decompile 'Lcom/x/Y;' check --cache ./c --format json
```

***

## 常用工作流

### DEX 分析

```bash
revc search checkSignature --cache ./c
revc xref checkSignature --cache ./c --format json
revc callgraph checkSignature --depth 2 --cache ./c
revc method context 'Lcom/x/Y;' checkSignature --cache ./c --format json
revc method ir 'Lcom/x/Y;' checkSignature --cache ./c --format json
```

CDEX 可直接加载分析；要写入 APK 时导入为 `classes.dex`：

```bash
revc load classes.cdex --cache ./c
revc edit import-dex classes.dex --file classes.cdex --cache ./c
```

### 修改并重打包 APK

```bash
revc edit smali 'Lcom/x/Y;' check --cache ./c --file new.smali
revc edit patch '{"target":"Lcom/x/Y;->check()Z","patch_type":"return_const","value":true}' --cache ./c
revc edit validate --cache ./c

revc package keystore init --output ./keys
revc package build --cache ./c --key ./keys/debug-key.pem --cert ./keys/debug-cert.pem --output app-signed.apk
revc package verify --input app-signed.apk --format json
```

### AAB

```bash
revc load app.aab --cache ./ca
revc manifest set android:versionName 1.2.3 --cache ./ca
revc manifest permission add android.permission.CAMERA --cache ./ca
revc resource set string/app_name --text "New name" --config default --cache ./ca
revc assets put config.json --text '{"k":1}' --cache ./ca
revc edit import-dex classes2.dex --file extra.dex --add --cache ./ca
revc package build --cache ./ca --key ./keys/debug-key.pem --cert ./keys/debug-cert.pem --output app-mod.aab
revc package verify --input app-mod.aab --format json
```

AAB 保留原模块、`BundleConfig.pb`、资源和未编辑条目；manifest、DEX、`resources.pb`（含 compound 与配置）及各模块 assets 均可读写。

AAB compound 示例：

```bash
revc resource set style/AppTheme --text '{"parent":"@style/Base","items":{"@attr/colorPrimary":"@color/primary"}}' --cache ./ca
revc resource set array/countries --text '["@string/cn","@string/us"]' --cache ./ca
revc resource set plurals/a_hour_ago --text 'one=@string/one,other=@string/other' --cache ./ca
revc resource set attr/myAttr --text 'format=reference|string;min=0;max=10;symbols=@string/a' --cache ./ca
revc assets put feature/assets/hello.txt --text 'hi' --cache ./ca
```

ZIP 读取支持 ZIP64（含 EOCD/central directory extra）；写出在条目数或大小超过 32 位字段时自动切 ZIP64，但 APK v2 签名仍要求非 ZIP64 输出。加密 ZIP 条目在提取/重打包时明确报错，不做破解。

### Native / Flutter / IL2CPP

```bash
revc native funcs libfoo.so --cache ./c --limit 20
revc native decompile libfoo.so JNI_OnLoad --cache ./c

revc dart funcs --cache ./c --limit 20
revc dart decompile <owner.name|name> --cache ./c

revc il2cpp methods --cache ./c --limit 20
revc il2cpp decompile @123 --cache ./c
```

### 真机

```bash
adb push revc-android-arm64 /data/local/tmp/revc
adb shell chmod 755 /data/local/tmp/revc
adb shell /data/local/tmp/revc load /data/local/tmp/app.apk --cache /data/local/tmp/c
adb shell /data/local/tmp/revc method smali 'Lcom/x/Y;' check --cache /data/local/tmp/c
```

***

## 使用建议

- 先 `search → xref → callgraph → method context/smali` 定位，不要整类全量 dump；整类读取用 `class decompile --limit`。
- 不确定命令组合时先跑 `revc guide <scenario>`；它给出有序步骤，而不是单条命令。
- 字符串已进索引：`search <text> string` / `strings` 不再重读 APK，`id` 在 `0x40000000` 区间稳定。
- 结构化消费用 `--format json`；只读 smali 用文本更省 token。
- 列表命令用 `--limit/--offset`，结果带 `_meta`。
- 需要证据包时用 `method decompile --with smali,xref,strings`。
- `warnings/partial`、`resolved:false`、`inferred:true` 表示不确定或信息缺失。
- `revc schema` 可替代猜参数；同一目标复用 `--cache`。
