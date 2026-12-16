# 知历（ZhiLi）

安静、离线、无广告的安卓万年历日历：**万年历黄历 · 中国法定节假日与调休 · 十二时辰知识**。界面视觉、交互设计与十二时辰表盘均为原创设计。

- 包名：`com.zhili.calendar` ｜ 版本 1.2.0 ｜ Android 8.0+（minSdk 26，targetSdk 34）
- Kotlin + Jetpack Compose
- 零广告、零联网：不声明 `INTERNET` 权限，不集成广告 / 统计 / 推送 SDK，无账号与内购

## 功能一览

| 版本 | 内容 |
| --- | --- |
| V1.0 | 日历月 / 周视图、农历节气节日、休班角标、日期详情（宜忌、值神、建星、冲煞、星宿、胎神、纳音、彭祖百忌、节气交节时刻）、假日页（倒计时、2026 / 2027 放假安排、24 节气）、时辰页（十二时辰圆盘、进度弧、倒计时、知识卡）、五套主题（自动 / 墨夜 / 青瓷 / 朱砂 / 素笺）、长辈模式 |
| V1.1 | 三款桌面小组件（今日 2×2、月历 4×5、表盘 2×2）、本地提醒（调休上班 / 节气 / 纪念日）、日签长图分享、周起始日切换、显示开关 |
| V1.2 | 时辰表盘动态壁纸、节假日数据包导入导出、农历生日与纪念日、时辰提示音（默认关闭） |

## 权限与隐私

仅声明两项权限：

- `POST_NOTIFICATIONS`：仅用于本地提醒通知（Android 13+ 动态申请）
- `RECEIVE_BOOT_COMPLETED`：开机后重新安排已开启的本地提醒

不申请网络、定位、通讯录、存储、相机、麦克风、日历读写等权限；设置、纪念日与导入的数据包仅保存在本机应用私有目录。

## 构建与测试

```bash
./gradlew :app:testDebugUnitTest   # 运行全部单元测试
./gradlew :app:assembleRelease     # 输出 app/build/outputs/apk/release/app-release.apk
```

环境要求：JDK 17、Android SDK（platform android-34、build-tools 34.0.0）。`local.properties` 指向本机 SDK，不纳入版本管理。

更多说明（工程结构、历法口径、签名说明、已知限制）见仓库根目录的 [README](https://github.com/Kyson-666/calander/blob/main/README.md)。

## 免责声明

黄历宜忌、值神、胎神、彭祖百忌等属传统民俗文化展示；十二时辰养生内容属传统中医养生文化展示，均不构成医疗、择日或其他专业建议。