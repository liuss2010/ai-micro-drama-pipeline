# 《凌晨 3:17 的便利店》第 1 集 执行单（提示词全展开）

## 通用锚点（每条生图提示词都拼上）

- 风格：`cinematic anime-realism, vertical 9:16 composition, late night convenience store, cold fluorescent light, teal and warm orange color contrast, subtle film grain, moody suspense atmosphere, high detail`
- 主角阿澈：`a 26-year-old Chinese male convenience store clerk, short black hair, tired handsome face, white shirt, navy blue apron`
- 女孩：`a young Chinese woman in her early 20s, long black hair, beige coat, gentle face`
- 负面：`deformed hands, extra fingers, blurry face, distorted anatomy, low quality, watermark, text, logo, duplicate person`

## 第一步：定妆图（Colab 先出这 3 张，锁定后作参考图）

1. 阿澈定妆：`character reference sheet, [主角锚点], standing in convenience store aisle, front view, neutral expression, [风格锚点]`
2. 场景定版：`empty convenience store interior at night, shelves, checkout counter, milk refrigerator, glass door, no people, [风格锚点]`
3. 女孩定妆：`character reference sheet, [女孩锚点], standing at store entrance, front view, [风格锚点]`

每张出 4 选 1，选定后后续镜头用参考图/IP-Adapter 锁脸；没有参考图功能时靠角色锚点原文复用 + 固定种子。

## 第二步：14 镜头首帧生图提示词

1. `convenience store exterior at night, glowing sign, glass door with lone clerk silhouette inside, empty street, [风格]`
2. `CCTV security monitor close-up, surveillance footage showing [主角] standing motionless in aisle facing milk shelf, greenish night-vision tint, scan lines, [风格]`
3. `[主角] behind checkout counter rubbing his eyes, exhausted, dim store, [风格]`
4. `[主角] staring at CCTV monitor, frowning, screen light illuminating his face in dark store, [风格]`
5. `seven-panel CCTV grid collage, each panel shows [主角] standing in identical pose in store aisle, surveillance aesthetic, [风格]`
6. `single milk bottle on refrigerated shelf, cold blue light spotlight, condensation droplets, other bottles blurred, [风格]`
7. `view through narrow warehouse door gap into convenience store, [主角] silhouette hiding in shadow, [风格]`
8. `wall clock close-up in dim convenience store, clock hands near 3:17, shallow depth of field, [风格]`
9. `empty convenience store aisle at night, fluorescent ceiling lights, eerie stillness, [风格]`
10. `empty store aisle, a small paper note lying on the floor in center, dramatic light, [风格]`
11. `blank handwritten paper note close-up on store floor, paper texture, soft shadow, no text, [风格]`
12. `[主角] holding a paper note, pale shocked face, looking toward glass door, [风格]`
13. `[女孩] pushing open glass door entering convenience store, backlit by warm door light, night, [风格]`
14. `[女孩] hand reaching toward a milk bottle in refrigerated shelf, close-up, cold light, [风格]`

参数：竖屏 832x1216（或模型原生 9:16），每镜头 2 张选 1，选图标准：脸不崩、手正常、构图给字幕留底部空间。

## 第三步：7 个英雄镜头 Wan2.2 运动提示词

通用：480x832，5-6 秒，运动幅度小，负面 `morphing, warping, extra limbs, flickering face, camera shake`。

1. 镜头1：`slow dolly push-in toward the glass door, sign light gently glowing, subtle night atmosphere`
2. 镜头2：`static CCTV footage, slight scan-line noise, the man stands completely motionless, timestamp feeling`
3. 镜头5：`CCTV panels light up one by one, each panel identical still pose, subtle static noise`
4. 镜头9：`fluorescent lights flicker once, brief darkness then light returns, empty aisle`
5. 镜头10：`slow camera tilt down from empty aisle to the paper note on the floor`
6. 镜头13：`the woman pushes the glass door open and walks in slowly, door bell moment, backlit`
7. 镜头14：`her hand slowly reaches and touches the milk bottle, freeze at the moment of contact`

失败只重试一次（改种子），再失败该镜头降级静态图推拉，不烧额度。

## 第四步：配音 / 字幕 / 剪辑

- 旁白：男声，低沉克制，语速约 240 字/分钟；钩子句与结尾句加重；句间气口 0.3 秒。
- 字幕：白字黑边大字，底部安全区上方；「3:17」「别让她买那瓶牛奶」关键词放大变黄。
- 音效点：冰柜嗡嗡（镜头8）、灯闪电流声（镜头9）、门铃（镜头13）。
- BGM：悬疑氛围垫底，音量低于旁白 -18dB 左右。
- 结尾：镜头14 定格 0.5 秒 + 「未完待续」字幕。
- 封面：镜头2 监控画面裁切 + 大字「监控里的人，是我」。

## 质检清单

- [ ] 人脸全程不崩、阿澈前后是同一张脸
- [ ] 手部正常（镜头12、14 重点）
- [ ] 纸条文字后期叠加清晰，无生图乱码字
- [ ] 字幕不挡脸、不出安全区
- [ ] 旁白与画面对应，钩子在前 3 秒出现
- [ ] 结尾定格 + 未完待续，引导追更
- [ ] AI 内容标识按发布平台规则添加
