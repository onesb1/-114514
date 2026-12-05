# XringChipVolt — 玄戒 O1「芯片性能面板」电压解锁（LSPosed 模块）

把小米 15S Pro（玄戒 O1，设备代号 `dijun`，HyperOS `OS4.0 / V816`）开发者选项里的
**芯片性能面板**的电压调节放开到 **-30mV ~ +10mV**，并且让原本“不给调”的核组/频点也能调。

> ⚠️ 改 CPU 电压有风险：调太低会重启/卡死，极端情况可能损坏硬件。面板自身有
> “开机自检 → 不稳定自动恢复默认配置”的兜底，但请一次只动一个频点、每次 -5mV 地试。

---

## 一、这个功能是怎么实现的（实测逆向结果）

| 层 | 位置 | 说明 |
|---|---|---|
| 入口 | 设置 → 开发者选项 → 芯片性能面板 | 由 `com.android.settings.development.DiyChipPreferenceController` 控制显示 |
| 判断 | 系统属性 `ro.vendor.persist.hardware.perfflinger.support_diy_freq` | `ChipUtils.isSupportDiyFreq()` 读它 |
| 页面 | `com.android.settings.chip.ChipActivity` / `ChipDetailActivity` | 总览页 / 每核组的频点+电压编辑页 |
| 工具 | `com.android.settings.chip.ChipUtils` | `getEnableVoltage()` 把范围展开成可选项，`formatVoltage()` 负责 “-5mv / 默认” 文本 |
| 客户端 | `com.android.settings.chip.ChipClient` | 反射加载 `/system_ext/framework/PerfFlingerClient.jar` |
| Jar | `com.xring.perf.PerfFlingerClient` | 通过 AIDL 调 vendor 服务 |
| 服务 | `vendor.xring.hardware.perfflinger.IPerfFlinger/default` | native HAL，`/vendor/bin/hw/vendor.xring.hardware.perfflinger.service`，开机时把配置写进 CPNV，重启生效 + 开机自检 |

关键 API（签名直接从 dex 里读出来的）：

```java
// com.android.settings.chip.ChipClient
boolean checkReady();
Map     getDeviceList();
Map     getAvailableProfileInfos(int type);
int[]   getFreqRange(int type);
int[]   getVoltageRange(int type, int freq);      // ← 限制就在这：返回 {min, max}
boolean addProfile(int type, int freq, int voltage);
boolean updateProfile(int type, int freq, int voltage, int newFreq);
boolean resetProfile(int type, int freq);
boolean resetProfiles();
boolean needReboot();

// com.android.settings.chip.ChipUtils
LinkedHashMap getEnableVoltage(Resources res, int[] range);
String         formatVoltage(Resources res, int voltage);
boolean        enableAddFreq(List<?> list);
```

**限制从哪来**

* 某个核组“完全不能调” → `getVoltageRange()` 返回 `null`/空，
  或该频点不在 `getAvailableProfileInfos()` 里；
* 某个频点“只能 -15mV” → `getVoltageRange()` 的下界就是 -15。

UI 只是把服务给的 `{min,max}` 用 `getEnableVoltage()` 展开成滚轮选项，
所以把 `getVoltageRange()` 的返回值改大，滚轮里就会出现更低的档位。

**改完之后为什么还要重启**：面板只是把 “频点→电压偏移” 写进 vendor 侧的配置（CPNV），
真正改电压是开机时由 vendor 服务/固件做的，开机自检通过才会保留。

---

## 二、模块做了什么

作用域：**设置（`com.android.settings`）**。全部是 Java 层 hook，不碰 native：

1. `ChipClient.getVoltageRange(int, int)`（after）
   把返回值合并成 `{min(原值, -30), max(原值, +10)}`；
   原返回 `null` 时直接给 `{-30, +10}`（`UNLOCK_MISSING`）。
   只在数值“像 mV 偏移”（绝对值 ≤200）时才改，避免误伤绝对电压表。
2. `ChipUtils.getEnableVoltage()`（after）→ 把最终选项表打进 LSPosed 日志。
3. `ChipClient.addProfile / updateProfile / resetProfile`（after）→ 打印参数和 `result`。
   **如果 `result=false`，说明 native 服务把越界的值拒了**，日志里能直接看到。
4. `ChipUtils.enableAddFreq()`（before）→ 强制返回 `true`，允许给任意核组加频点。
5. `ChipDetailActivity.setVolPickerData / saveAndCloseSheetModel` → 记录 UI 动作。

想改目标范围就改 `HookEntry.java` 顶部的：

```java
private static final int TARGET_MIN_MV = -30;
private static final int TARGET_MAX_MV = 10;
```

---

## 三、编译

> 本机（手机）没有 JDK，所以这里只给工程，APK 需要你在电脑/CI 上编。

### 方式 A：Android Studio
1. Android Studio 打开本目录（Gradle 8.7 / AGP 8.5.2 / JDK 17）
2. Build → Build Bundle(s)/APK(s) → Build APK(s)
3. APK：`app/build/outputs/apk/debug/app-debug.apk`（release 用的是 debug 签名，能直接装）

### 方式 B：命令行
```bash
gradle assembleDebug
# 或先 gradle wrapper 生成 gradlew 再 ./gradlew assembleDebug
```

### 方式 C：白嫖 GitHub Actions（没有电脑也行）
把整个目录推到 GitHub 仓库 → Actions 里跑 `build-apk` → 下载 `XringChipVolt-apk` 产物。
工作流已经写好：`.github/workflows/build.yml`。

> 如果 `de.robv.android.xposed:api:82` 拉不下来（`api.xposed.info` 访问不了），
> 去下 `XposedBridgeApi-82.jar` 放到 `app/libs/`，然后把
> `compileOnly 'de.robv.android.xposed:api:82'` 换成 `compileOnly files('libs/XposedBridgeApi-82.jar')`。

---

## 四、安装 & 验证

1. 安装 APK → 打开 LSPosed → 模块 → 启用「玄戒电压解锁」
2. **作用域**勾选 `设置`（com.android.settings）
3. 重启手机
4. 打开 开发者选项 → 芯片性能面板 → 大核 → 点一个频点：
   电压滚轮里应该能看到 `-30 … 默认 … +10`
5. 选 `-30mv` → 确认 → 保存（面板会提示需要重启）
6. 看 LSPosed 日志（过滤 `XringChipVolt`）：
   * `getVoltageRange(type=…, freq=…) [a, b] -> [-30, 10]` = hook 生效
   * `updateProfile(...) result=true` = 服务接受了
   * `result=false` = 服务把值挡了（见下）

---

## 五、如果 native 服务也做范围校验

`PerfFlingerClient` 只是 AIDL 壳，真正的校验大概率在
`/vendor/lib64/libperfflinger_config.so`、`libperfflinger_controller.so`
或 CPNV 配置里（未 root 读不到，`/vendor/lib64` 是 0700）。

真遇到 `result=false`，有两条路：

1. **hook 到服务侧**：这层是 native C++，LSPosed 管不到，
   需要 Zygisk/native hook（如 LSPosed 的 native hook 或 Pine）去改 HAL 里的比较判断；
2. **直接写 CPNV / 调内核**：需要 root 下找到 CPNV 分区/节点，
   风险明显更高（写坏分区 = 开不了机）。

所以在动手前先用第 4、5 步确认服务是否接受 -30mV ——
如果服务认，这个模块就够了。

---

## 六、附：本机核对过的信息

* 机型：`25042PN24C`（小米 15S Pro），`ro.board.platform=O1_asic`，`ro.build.version.release=17`
* 4 个簇：cpu0-1 (1.7952GHz)、cpu2-3 (1.8912GHz)、cpu4-7 (3.3984GHz)、cpu8-9 (3.8976GHz)
* 面板资源串：`芯片性能面板`、`电压（mV）`、`可选择允许范围内的电压偏移量`、
  `芯片参数调整失败`、`开机自检未通过`、`已恢复到默认配置`
* `PerfFlingerClient.jar` 位于 `/system_ext/framework/PerfFlingerClient.jar`（33 KB，9 个类）
