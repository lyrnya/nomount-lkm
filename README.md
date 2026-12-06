# NoMount LKM for DragonHeart

此仓库为 Moto G54 5G（cancunf）的 DragonHeart `android12-5.10` 内核编译 ARM64 版 NoMount 可加载内核模块。

在仓库默认分支的 **Actions → Build NoMount Android 12 5.10 → Run workflow** 手动启动。每次运行将 DragonHeart `android12-5.10` 浅克隆到深度 1，并调用 NoMount 上游的 `kernel/setup.sh dev` 完成集成。工作流将脚本的源码拉取限制为深度 1，跳过标签抓取，成功后将 `nomount-android12-5.10.ko` 上传到该次运行的 GitHub Release。Release 说明会记录两个源码提交和实际的内核版本字符串。

构建使用 DragonHeart 的 `dragonheart_defconfig`、`version` 和 Android Clang r416183b。工作流运行 `modules_prepare` 后仅编译 NoMount 外部模块。手动运行时可通过 `symvers_url` 提供目标内核构建生成的 `Module.symvers`。未提供时，仍会生成 LKM，但无法验证内核符号的版本 CRC 或确认模块能在设备上加载。Release 说明会标明是否使用了符号表。

上游项目分别见 [DragonHeart 设备构建配置](https://github.com/cyberknight777/dragonheart_kernel_motorola_cancunf/blob/android12-5.10/build.config.cancunf) 和 [NoMount 内核集成说明](https://github.com/maxsteeel/nomount/blob/master/kernel/README.md#method-2-compile-as-lkm)。
