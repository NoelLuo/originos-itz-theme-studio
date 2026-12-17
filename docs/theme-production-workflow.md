# OriginOS 7 完整主题制作流程指南

本文档总结基于 **OriginOS .itz Theme Studio** 制作并验证一套完整 **vivo / iQOO（OriginOS 6 / 7）`.itz` 主题**的标准生产流程，涵盖素材准备、全系统模块构建、自动打包校验与真机验收。

---

## 一、环境与工作流入口

### 1. 环境准备

- **Python**：3.10+
- **依赖安装**：

```bash
pip install -r requirements.txt
```

### 2. 两种制作入口

- **可视化工作台（交互微调与预览）**：运行 `python server.py`（Windows 可双击 `start.bat`），在浏览器打开 `http://127.0.0.1:18765/`。
- **脚本化批量构建（可复现整包构建）**：导入 `itz_engine.py` 中的 `ThemeProject` 与各模块生成函数，按固定流水线组装并导出。

### 3. 基础资产准备

1. **核心视觉原画**：桌面壁纸、锁屏壁纸、设置背景图、横向插画（用于音量/音乐磁贴与卡包等）。
2. **专属组件素材**：桌面图标集、Q 版角色开关头像、点九图边框与弹窗底图、控制中心开关图标。
3. **只读基础替换底包**：用于最终合并直用替换包（可在 Web 端选择，或置于根目录命名为 `base_replacement_pack.itz`）。

---

## 二、全系统模块制作与集成

### 1. 工程初始化与元数据

- 使用 `ThemeProject.load_bytes()` 载入基础主题结构或 `ThemeProject.new_blank()` 新建工程。
- 填写 `metadata`：`title`、`author`、`designer`、`version`、`sysromver`（`17.0`）、`description`。
- **包体精简原则**：主 `.itz` 专注视觉与交互资源，不内嵌 `fonts/`；如需配套字体，通过 `ThemeProject.export_font_itz()` 单独导出。

### 2. 壁纸、预览图与全局设置背景

- **壁纸与预览图**：
  - 桌面壁纸：`wallpaper/default_wallpaper.jpg`（推荐 `1440×3200` 高质量 JPEG）
  - 锁屏壁纸：`wallpaper/default_lock_wallpaper.jpg` 与 `lockscreen/bg.jpg`（`1440×3200` JPEG）
  - 主题预览图：`preview/preview_lockscreen_0.jpg`、`preview_lockscreen_1.jpg`、`preview_lockscreen_2.jpg`（`720×1600` JPEG）
- **设置与全局页面背景**：
  - `vivo/vigour_window_bg_light.png` 与 `vigour_window_settting_background_light.png`（`1080×2400` PNG，叠加轻量浅色柔光遮罩保证列表文字清晰度）。
  - 调用 `proj.apply_dark_backgrounds(brightness=0.26, contrast=1.12)` 同步生成深色模式背景。
  - 可选联动背景：`com.android.contacts/dialer_bbk_dialpad_background.png`（OriginOS 7 实机拨号盘资源，详见 `originos7-architecture.md` 第 9 节；旧版兼容位为 `dialpad_bg.png`）、`com.android.incallui/incall_bg.png`、`com.android.bbkcalculator/calculator_bg.png`、`com.vivo.weather/weather_bg.png`。

### 3. 桌面应用图标与系统映射

- 可通过 `apk_icon_extractor.py` 从已连接设备提取已安装应用原版图标与 `图标索引清单.csv`，作为适配清单。
- 将透明底桌面图标（推荐 `192×192` RGBA PNG）写入 `icons/<包名>.png`。
- 调用 `proj.map_vivo_system_icons()` 自动补齐 vivo 系统包名映射，并按需补充拨号盘别名（`com.android.dialer.png`、`com.android.dialer.TwelveKeyDialer.png` 等）。
- 在 `launcher/` 下配置未绘制图标统一遮罩与底板（`icon_mask.png`、`icon_bg_default.png`、`icon_cover.png`、`iconsize.xml`）。

### 4. 设置页图标与散热风扇

- 在 `com.android.settings` 模块中写入统一风格的设置页图标。
- 同步设置 `ic_cooling_fan_image.png`（可直接复用或定制 `set_fan_light_layer0.png`）以适配散热风扇入口。

### 5. 控制中心与音量面板

同时写入 `com.vivo.systemuiplugin` 与 `com.android.systemui`：

- **控制中心开关图标（Wi-Fi / 移动数据 / 蓝牙）**：
  - 开启态：支持写入全彩动图 WebP（`RIFF....WEBP` 且含 `ANIM` 块，以 `.png` 路径写入对应槽位），完整保留彩色视觉效果。
  - 关闭态：使用透明底清晰轮廓 PNG。
- **音量面板字形与磁贴背景**：
  - 调用 `make_volume_glyph_icon()` 生成媒体、静音、铃声、通知、闹钟的浅/深色双态透明底字形（`84×84`）。
  - 写入 `vivo_footer_volume_bg.png`（`640×480`）与 `control_center_music_qs_tile_bg.png`（`540×540`）。
- **系统配色**：
  - 调用 `proj.set_systemui_colors()` 统一配置控制中心主色（`qs_main_color`、`switcher_text_light`）、状态栏文字色以及音量条完整配色（自动写入 `new_style`、`is_color_style`、`vigour_color_track_gradient_startcolor` 与展开面板 4 条轨道底色）。

### 6. 全系统角色头像开关（`VMoveBoolButton`）

- 将透明底 Q 版头像合成为 `150×90` 开启态（头像在左）与关闭态（头像在右）胶囊轨道，写入 `vivo` 模块：
  - 开启态：`vigour_bool_btn_bg_on_light.png` / `_on_dark.png` / `_press.png` / `vigour_switch_btn_bg_on_light.png`
  - 关闭态：`vigour_bool_btn_bg_off_light.png` / `_off_dark.png` / `_normal.png` / `vigour_switch_btn_bg_off_light.png`
- 滑块使用 `make_switch_thumb_9patch(..., nine_patch=True)` 生成源 `.9.png`，并将 `handleft` / `handright` 指示线置为透明 PNG。

### 7. 短信智能卡片与卸载底部弹窗（源 `.9.png`）

- 所有点九图资源（`com.android.mms/sms_card_view_bg.9.png`、`_pressed.9.png`、`vivo/vigour_dialog_full_light.9.png` / `_dark.9.png`、`com.bbk.launcher2/launcher_vigour_popup_background.9.png` 等）统一采用 **1px 透明外框 + 1px 纯黑（`#000000`）拉伸与内容区标线** 的 32-bit RGBA 源 `.9.png`（`0` 个二进制 `npTc` 块）。
- 同步在 `com.vivo.originui.aar`、`com.vivo.originui`、`com.bbk.launcher2`、`com.android.packageinstaller` 与 `vivo` 模块写入裁去 1px 标线的纯 PNG 回退背景及 `theme_values.xml` 弹窗配色。

### 8. 世界时钟（`com.android.BBKClock`）

- 生成 `600×600` 圆形表盘（`clock_plate_bg_circle.png`、`clock_plate_normal_bg_circle.png`、`clock_plate_day_6_0.png`、`clock_plate_day_2_0.png`）及对应的时/分指针图。

### 9. 超级卡包（`com.vivo.card` / SuperCard）

- 准备付款卡、镜头套件与卡包主视觉图。
- 通过 `write_supercard_assets()` 或读取 `supercard_obf_map.json`，在写入明文槽位的同时，自动按原始尺寸与格式（PNG / WebP）生成全部 **49 组 / 141 枚 AAPT2 混淆名资源**。

### 10. 锁屏模块

- **原生锁屏组件**：使用 `make_lockscreen_pin_key_bg`、`make_lockscreen_pin_dot`、`make_lockscreen_quick_bg`、`make_lockscreen_charge_icon`、`make_lockscreen_unlock_indicator` 写入 `com.android.systemui` 与 `com.vivo.systemuiplugin`。
- **进阶动态锁屏（`lockscreen/advance/`）**：
  - 编写精简高效的 `manifest.xml`（`frameRate="60"`、`screenWidth="1080"`），组织待机主图、多层动效、充电动效与上滑解锁器。
  - 若需内嵌自定义字体，使用 `fontTools.subset` 仅保留锁屏日期、星期与提示文案所需字符，保持包体轻量与亮屏瞬时响应。

---

## 三、打包、自动化校验与真机验收

### 1. 导出源主题与合并直用替换包

```python
out_bytes = proj.export_bytes()
repl_bytes = build_replacement_pack(out_bytes)
```

也可直接在 Web 工作台点击 **「📦 导出替换包」** 或 **「📲 直推替换包到手机」**，自动完成 `themeicon/icons.zip`、`preview/`、`wallpaper/` 与 `lockscreen/` 向只读替换底包的合入。

### 2. 运行校验脚本

在推送设备前，对源主题包与合并后的直用替换包分别执行标准库校验：

```bash
python .agents/skills/originos-itz-theme/scripts/verify_itz.py path/to/theme.itz
python .agents/skills/originos-itz-theme/scripts/verify_itz.py path/to/replacement_pack.itz --replacement-pack
```

确认以下关键指标全部达标：

- `binary_npTc_count == 0`
- `font_files == 0`（独立字体包除外）
- `supercard_obf_files == 141`
- `volume_new_style == True` 且 `volume_track_gradient == True`
- 替换包内 `.dwd/.../T/*.itz` 同时包含 `themeicon/icons.zip` 与同步更新的 `preview/`、`wallpaper/`

### 3. 推送与真机目视验收

将校验通过的替换包推送至设备对应目录并在系统主题中套用后，按模块完成目视确认：

1. **桌面与锁屏**：壁纸裁切构图、桌面图标覆盖率、锁屏时间/解锁交互与充电效果。
2. **控制中心与音量面板**：Wi-Fi/数据/蓝牙开关开启与关闭态显示、音量展开面板 4 条进度条配色与图标对比度。
3. **系统设置与全局控件**：设置页浅/深色背景可读性、散热风扇图标、`VMoveBoolButton` 头像开关左右切换效果。
4. **弹窗与卡片**：应用卸载底部弹窗构图与按钮文字、短信智能卡片拉伸效果、世界时钟表盘、超级卡包付款卡与镜头套件卡面。

## 四、成品绘制补充（正式版 v2.1 与独立动态锁屏 v8）

- **桌面图标与局部精修**：保留品牌主体的轮廓、孔洞和识别色。从浅底、深底的实际桌面尺寸检查字形和透明边缘。亚津子设置图标的发光光环沿用原来的无外勾边轮廓与镂空，用冰白亮芯及淡青紫柔光显出亮度层次。
- **设置页与开关**：v2.1 的设置立绘在浅色页用冷灰柔光压低背景反差，深色页用低亮度底图。成品开关为 `150×90` 紫荆花瓣轨道，开启态用蓝紫渐变和向右上飘散的花瓣，关闭态用较淡的轨道和右侧花瓣，两个状态都保留清楚的白色滑块。
- **控制中心的按钮边界**：先按设备截图确认原有按钮的边缘和文字区域，再合成 `144×144` 透明图。Wi-Fi 是戴圆顶兜帽的亚津子抱路由器，从圆形按钮左上缘探出。蓝牙使用带白色蓝牙标志的蓝色耳机，构图沿原圆角矩形收口。蜂窝数据只绘制锅盖天线，放在用量文字上方的安全区。三个开启态用动画 WebP 接入，关闭态沿用对应原图。
- **卡片与弹窗的文字区**：短信卡片把全身 Q 版放在右下固定区，纵向拉伸带留在角色上方，成对检查普通和按压态。卸载弹窗让头纱略探出上沿，立绘下部淡入卡面，留足正文和底部操作区。付款卡与镜头套件按实际按钮位置留白，缩略图和唤出卡面分别核对主体位置。
- **独立动态锁屏 v8**：独立包用 `lockscreen.zip` 承载清单、动效图层与锁屏专用的精简字体。按设备实际位置对齐指纹光环，给时钟数字留足下缘空间，按亮屏、插拔电源及上滑分别检查正逆位背景、充电星云和解锁层。v2.1 主主题内的 `lockscreen/` 是配套的原生锁屏资源。
- **成品与实机证据**：v2.1 的源主题及直用包通过校验，均含 36 个 `.9.png`（二进制 `npTc` 数量为 0）、141 枚 SuperCard 短名资源及三枚全彩动画 WebP 开启图。设备演示截图展示了柔化背景、花瓣开关和控制中心展开时的彩色显示。独立动态锁屏 v8 已核对外层及内部 ZIP 的 CRC 和三个清单 XML。

## 五、控制中心与超级卡包实测补充（佳代子主题 v8）

### 1. 控制中心资源定位与成品

先用目标机的 APK 资源表核对 `com.vivo.systemuiplugin` 和 `com.android.systemui` 的 drawable 名，再将图片写入主题内对应模块 ZIP 的根目录。按控件分别记录开启、关闭、切换动画和样式别名。v5 测试包在 iQOO V2546A 上实测能替换的控件如下。表内路径为该机资源表和测试包核对后的常用资源组，各别名的独立命中仍需切换对应状态确认。

| 控件 | 插件 `com.vivo.systemuiplugin` | 宿主 `com.android.systemui` |
| --- | --- | --- |
| 蓝牙 | `vivo_super_qs_bluetooth_*.png`、`vivo_ic_qs_bluetooth_detail.png` | `qs_bluetooth_icon_*.png` |
| 定位 | `vivo_super_qs_location_{on,off,run_on,run_off}.png` | `qs_location_icon_{on,off}.png` |
| 竖向屏幕锁定 | `vivo_super_qs_portrait_*.png`、`vivo_super_qs_potrait_off2.png` | `qs_auto_rotate_icon_{on,off}.png` |
| 护眼模式 | `vivo_super_qs_eye_mode_{on,off}.png`、`vivo_super_qs_eye_run_{on,off}.png` | `qs_nightlight_icon_{on,off}.png` |
| 手电筒 | `vivo_super_qs_flashlight_*.png`、`vivo_super_qs_falshlight_off*.png` | `qs_flashlight_icon_{on,off}.png` |
| 个人热点 | `vivo_super_qs_hotspot_{on,run_on,run_off}.png` | `qs_hotspot_icon_*.png` |
| 屏幕录制 | `vivo_super_qs_screen_record.png`、`vivo_qs_tile_record_{on,off}.png` | `qs_screen_record_icon.png`、`qs_screen_record_icon_{on,off}.png` |

- **小尺寸且带小字的圆形控件**。蜂窝数据的小天线与飞行模式的折纸飞机使用生图原稿，打包时将图案裁到相同大小和高度。v8 的两枚主图都用 `144×144` 透明画布，图案为 `54×52`，左上角在 `(45, 39)`，底部留出 53 px 透明区给系统小字。这个尺寸是本主题的制作参数。以手机上展开和折叠面板的用量或状态文字位置验收。
- **状态资源**。蜂窝数据核对 `vivo_super_qs_cellular_*.png`、数据切换别名及 `vivo_ic_qs_cellular_detail.png`。飞行模式核对 `vivo_super_qs_airplane_{on,off,run_on,run_off}.png` 及宿主 `qs_airplane_icon_{on,off}.png`。v8 的两枚开启图和切换动画以实际含两帧的 WebP 封装，沿用系统查找的 `.png` 文件名。
- **恢复系统默认前景**。从两个模块撤掉测试用的图标覆盖，保留 `theme_values.xml` 等原有颜色配置。佳代子成品对控制中心前景只定制 WLAN、蜂窝数据、飞行模式和蓝牙，WLAN 为无唱片版，蓝牙沿用此前确认的彩图。

### 2. 超级卡包按选择器槽位覆盖

- 按目标机选择器实际列出的付款卡和镜头套件槽位分配图案。每个主题槽位的大图、缩略图和 AAPT2 短名使用同一张原稿，分别按原尺寸和编码输出。
- 本机的 iQOO 付款卡选择器固定加入 `14`、`15`、`12`、`10`、`13`、`00`，成品在这六个基础槽位布置不同图案。「廊下」同时写入付款卡 `bg_paycard10` 和本机选择器分支会加入的镜头套件 `bg_camera_card05`。额外槽位按机型开放，可复用卡面。
- 包内检查以短名数量和实际图案覆盖为准。真机套用后，分别打开付款卡和镜头套件的选择器比对缩略图，再唤出相应卡面核对。卡包 v6 调整已继承到 v8，六张图在真机选择器中的显示仍待确认。

### 3. 打包与交付记录

- v8 源主题和直用包均通过校验，含 42 个源 `.9.png`、0 个二进制 `npTc`、0 个内嵌字体和 141 个 SuperCard 短名资源。直用包中 `themeicon/icons.zip` 与同版源主题条目一致。
- 每次以唯一版本名交付到设备，用文件大小和 SHA-256 核对后再录入已传输状态。佳代子 v8 的手机文件与电脑上的直用包 SHA-256 一致。已记录 v5 的控件级实测，v8 纸飞机、小天线及卡面选择器的实际显示待套用验收。
