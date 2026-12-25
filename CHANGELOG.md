# 更新日志

## 1.0.5

- HarmonyOS HAR 候选（未发布）。最低兼容版本调整为 HarmonyOS 5.0.2（API 14），目标版本保持 API 22。

## 1.0.3（Maven / Swift Package 统一候选）

- Maven 与 Swift Package 准备统一到既有 HAR/OHPM `1.0.3`，同步消费默认版本与安装示例。
- 保留 Maven `1.0.2` 的 Android 解码实现及既有 Swift/HAR 功能；不改写已发布标签、归档或校验值。
- Maven / Swift Package 尚未发布，构建与精确公开消费须分别验收。

## Maven 1.0.2

- Android 相册图片解码改用 ZXing-C++ 3.1.1，提高拍屏二维码的识别能力；相机预览沿用现有实现。
- 解码前按 EXIF 处理旋转和镜像，覆盖全部八种方向。
- 保留 32 MiB 输入限制、最长边 2048 像素采样、后台执行、取消传播和 Bitmap 释放。
- Swift Package 与 HAR/OHPM 沿用各自现有版本；发布与公开消费结果以本轮收据为准。

## 1.0.3 （HAR 候选）

- 补齐包内当前版本更新记录，修复 OHPM 提交时缺少当前版本 CHANGELOG 的拒绝。
- 延续上一版组件能力及宿主可选的 Kuikly Renderer 范围；API、厂商依赖与生命周期行为不变。
- 使用新不可变 HAR 版本，不覆盖旧标签或制品；构建、公开消费、审核与 Registry 安装分别验收，当前尚未发布。

## HAR 1.0.2

- HAR 声明 Kuikly Renderer 兼容范围，由宿主精确选择；组件构建基线保持 2.29.1。
- Maven / Swift Package 复用 `1.0.1`，仅升级 HAR/OHPM `1.0.2`；源码能力、相机权限与设备验收边界不变。
- HAR 状态以精确 Release/Registry 及消费收据为准，不覆盖旧标签或摘要。

## 1.0.1 - 2026-10-25

- 为本轮最新 dev 配套候选使用新版本，保留既有 1.0.0 标签和制品摘要；源码验证、制品生产与公开消费重新执行，当前尚未发布。

## 1.0.0（正式版准备，尚未发布）

- Maven / Swift Package / HAR 统一准备 `1.0.0`；当前安装示例与默认消费者同步，历史渠道记录保持原样。
- Kuikly 保持 `2.29.1` 系列、Kotlin 保持 `2.2.21-1.0.0`。
- Jenkins、冻结归档、精确公开消费及 Registry 安装待本轮真实收据；不代表设备或宿主业务验收。

## 2.29.1 基线调整（历史准备）

- Kuikly KMP 与宿主统一为 `2.29.1-2.0.21-ohos`，配套 iOS/OHOS Renderer 固定 `2.29.1`；同步配置与锁文件，后续随宿主升级。尚未发布，完整 SDK 与消费验证分别记录。

## 0.1.10-rc.1（准备中，2026-10-18）

- ScannerModule 在原生 dispatch 前检查协程取消，已取消请求不再启动 native 操作。
- 保留原生及 KuiklyCompose 入口；仅准备 Maven 候选，Swift 0.1.8 / HAR 0.1.4 沿用。
- 完整归档、CI 与精确公开消费待对应 RC 证据；真实设备相机、权限及宿主业务仍分别验收。

## 0.1.9（发布候选，2026-10-08）

同步解码前后检查协程取消，保留非空空白二维码文本；Swift 0.1.8 / HAR 0.1.4 沿用。

## 0.1.8（2026-10-08）

- 统一32MiB解码输入上限和默认260识别框；修正OHOS ROI与反馈/owner；补平台边界及回归。
- 更新功能、测试覆盖与平台差异文档；设备业务验收范围保持明确。

## 未发布

- 鸿蒙自定义预览的 scanCodeRect 与 ViewControl 同单位，移除重复 px2vp；ROI 使用正面积相交，与 iOS 规则一致，缺失/非有限/零面积/反向矩形继续 rescan。
- 实际生产 ETS 回归与 API22 HAR 编译通过；真实相机边界、密度与方向仍待设备验收。

## 0.1.7 候选（未发布）

- iOS 预览在当前有效 ROI 配置完成后才允许交付二维码；尺寸变更、暂停、释放关闭入口，旧异步配置不重新打开入口。保留 AVFoundation 的正面积相交规则，不要求 metadata timestamp 有效。
- init 和 setScanFrameSize 均要求正且有限的尺寸，公开 API、静态图片解码、Android/OHOS 算法保持；Maven/SPM 同版候选，HAR 保持 0.1.3。
- 实际生产 Swift delegate 的 Simulator fixture 证明旧源码失败、新源码通过，不代表设备首帧或跨 restart capture 时间语义验收。详见 [ROI 候选](docs/0.1.7-iOS-ROI候选.md)。

## 0.1.5（待发布）

Kuikly decode/scanCode 的后台取消清理派回调用时的页面 dispatcher；注册期间取消也只注销一次 callback。补齐页面 Context 合同和后台取消交错检查。Maven 制品与远程消费待验；HAR 保持 `0.1.3`，Swift Package 保持 `0.1.1`。

## 0.1.4

修复 Kuikly scan/decode 回调已完成但协程尚未消费时页面销毁的迟交付，保留请求归属和 native cancel。新 POM 补齐 Apache-2.0 元数据。

| 渠道 | 本轮版本 | 状态 |
| --- | --- | --- |
| Maven core/Kuikly | 0.1.4 | JitPack 全文件/hash 与 Android/OHOS/三 iOS 编译、Simulator 链接通过 |
| HarmonyOS HAR | 0.1.3 | 原生源码未变，沿用旧 Release 已验产物 |
| Swift Package GycScannerNative | 0.1.1 | 原生源码未变，保持既有精确消费版本 |


历史版本与验证范围见 [Releases](https://github.com/gycrosskit/scanner/releases)；真实消费与 Registry 状态见本轮发布验收。
