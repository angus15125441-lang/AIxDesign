# 汽车材质与涂装专业描述体系调研报告

## 目录

1. [车漆类型与效果](#车漆类型与效果)
2. [表面处理工艺](#表面处理工艺)
3. [光泽度分级](#光泽度分级)
4. [特殊效果涂装](#特殊效果涂装)
5. [材质物理特性](#材质物理特性)
6. [行业标准与术语](#行业标准与术语)
7. [专业材质库](#专业材质库)
8. [优质资源清单](#优质资源清单)
9. [汽车材质关键词对照表](#汽车材质关键词对照表)
10. [Prompt使用示例](#prompt使用示例)
11. [材质组合推荐](#材质组合推荐)
12. [材质变体Prompt集](#材质变体prompt集)

---

## 车漆类型与效果

### 1. Solid Paint 素色漆
- **英文术语**: Solid Paint, Single Stage Paint
- **特征**: 无闪光效果，仅含颜色
- **结构**: 三层体系（底漆 + 色漆 + 清漆）
- **应用**: 基础车型，商用车辆
- **AI关键词**: `solid color`, `flat paint`, `non-metallic finish`, `single-tone paint`

### 2. Metallic Paint 金属漆
- **英文术语**: Metallic Paint, Metal Flake Paint
- **特征**: 含铝粉颗粒，产生闪烁效果
- **结构**: 金属粉末添加到标准车漆中
- **视觉效果**: 闪光、颗粒感、光泽变化
- **AI关键词**: `metallic paint`, `metal flake`, `aluminum particles`, `sparkling finish`, `grainy metallic effect`

### 3. Pearl/Pearlescent Paint 珠光漆
- **英文术语**: Pearlescent Paint, Pearl Paint, Mica Paint
- **特征**: 含云母颗粒，产生彩虹般的光泽
- **结构**:
  - 2-stage: 珠光底色 + 清漆
  - 3-stage: 底色 + 珠光中涂层 + 清漆
- **视觉效果**: 随角度变化的彩虹光泽
- **AI关键词**: `pearlescent`, `pearl finish`, `iridescent`, `mica flakes`, `color-shifting pearl`, `multi-dimensional finish`

### 4. Candy Paint 糖果漆
- **英文术语**: Candy Paint, Candy Coat
- **特征**: 半透明色层覆盖在高反射金属底上
- **结构**: 金属底色（通常银色/金色）+ 半透明糖果层 + 清漆
- **视觉效果**: 深邃、透明、强烈的色彩饱和度
- **AI关键词**: `candy paint`, `translucent coating`, `deep glossy finish`, `candy apple red`, `layered transparent color`

### 5. Matte Finish 哑光漆
- **英文术语**: Matte Finish, Flat Finish
- **特征**: 无光泽，"平面"外观
- **技术**: 高环氧底漆 / 高PVC含量涂料 / 消光剂清漆
- **视觉效果**: 柔和、低调、无反射
- **AI关键词**: `matte finish`, `flat paint`, `non-reflective`, `satin matte`, `subdued sheen`

### 6. High Gloss 高光漆
- **英文术语**: High Gloss, Mirror Finish, Wet Look
- **特征**: 极高反射率，镜面效果
- **视觉效果**: 深邃、湿润感、强烈反射
- **AI关键词**: `high gloss`, `mirror finish`, `wet look`, `ultra-glossy`, `glass-like finish`, `deep shine`

---

## 表面处理工艺

### 1. Polishing 抛光
- **英文术语**: Polishing, Buffing, Mirror Polishing
- **效果**: 光滑、镜面、高反射
- **应用**: 铝合金轮毂、装饰条、标识
- **AI关键词**: `polished metal`, `mirror-polished`, `buffed finish`, `high-polish chrome`

### 2. Brushed Finish 拉丝
- **英文术语**: Brushed, Satin Finish, Directional Finish
- **效果**: 单向纹理、柔和光泽、不锈钢质感
- **应用**: 门把手、装饰件、内饰面板
- **AI关键词**: `brushed metal`, `satin finish`, `directional grain`, `brushed aluminum`, `linear texture`

### 3. Sandblasting 喷砂
- **英文术语**: Sandblasting, Bead Blasting, Abrasive Blasting
- **效果**: 均匀磨砂质感、无方向性、柔和触感
- **应用**: 结构件、隐藏部件预处理
- **AI关键词**: `sandblasted`, `matte texture`, `uniform grain`, `blasted finish`

### 4. Anodizing 阳极氧化
- **英文术语**: Anodizing, Anodized Coating
- **效果**: 增强硬度、耐腐蚀、可着色
- **应用**: 铝合金零件、装饰件
- **颜色**: 自然银、黑色、金色、蓝色、红色
- **AI关键词**: `anodized aluminum`, `black anodized`, `colored anodizing`, `hard-anodized`, `electrochemical finish`

### 5. Chrome Plating 电镀铬
- **英文术语**: Chrome Plating, Chromium Plating
- **效果**: 镜面反射、高硬度（HV 800-1200）、60-70%反射率
- **类型**: 装饰铬、硬铬、刷面铬
- **应用**: 保险杠、装饰条、门把手、轮毂
- **AI关键词**: `chrome plated`, `mirror chrome`, `polished chrome`, `bright chrome`, `brushed chrome`, `satin chrome`

### 6. Carbon Fiber Texture 碳纤维纹理
- **英文术语**: Carbon Fiber, CF Weave, Twill Pattern
- **类型**:
  - **2×2 Twill**: 最常见，对角线纹理
  - **Plain Weave**: 棋盘格纹理
  - **4×4 Twill**: 更大的对角纹理
  - **Forged Carbon**: 随机碎片纹理
- **视觉效果**: 技术感、轻量化、高性能
- **应用**: 引擎盖、扰流板、内饰件
- **AI关键词**: `carbon fiber`, `2x2 twill weave`, `plain weave carbon`, `forged carbon`, `CF texture`, `woven carbon pattern`

### 7. Electroplating 电镀
- **英文术语**: Electroplating, Metal Plating
- **类型**: 镍铬电镀、铜镍电镀、双工层
- **效果**: 金属光泽、耐腐蚀、装饰性
- **AI关键词**: `electroplated`, `nickel-chrome plating`, `multi-layer plating`

---

## 光泽度分级

### 专业分级系统

| 光泽度等级 | 英文术语 | 光泽度值 (GU) | 视觉效果 | 应用场景 |
|----------|---------|-------------|---------|---------|
| **超高光** | High Gloss / Mirror Finish | 90-100 | 镜面反射、湿润感 | 豪华轿车、展示车 |
| **高光** | Gloss | 70-89 | 明亮反射、深邃色彩 | 标准车漆 |
| **半光** | Semi-Gloss | 41-69 | 适度光泽、柔和反射 | 装饰件、功能部件 |
| **缎面** | Satin | 26-40 | 丝绸质感、柔和光泽 | 特殊涂装、内饰 |
| **哑光** | Matte | 11-25 | 低光泽、柔和外观 | 个性化涂装 |
| **平光** | Flat | 0-10 | 无光泽、完全漫反射 | 底漆、特殊效果 |

### AI关键词组合
- **高光系列**: `high gloss`, `ultra-glossy`, `mirror-like`, `wet look`, `glass finish`, `deep shine`
- **半光系列**: `semi-gloss`, `egg-shell finish`, `moderate sheen`
- **缎面系列**: `satin finish`, `silk-like sheen`, `soft luster`, `low-gloss`
- **哑光系列**: `matte`, `flat`, `non-reflective`, `chalky finish`, `velvet texture`

---

## 特殊效果涂装

### 1. Chameleon/Flip-Flop Paint 变色龙漆
- **英文术语**: Chameleon Paint, Color-Shift, Flip-Flop, Beetle Paint
- **特征**: 多重反射，随角度变化颜色（2-6种颜色）
- **结构**: 黑色底漆 + 多层珠光颜料 + 清漆（3-stage工艺）
- **常见配色**:
  - Green to Purple
  - Blue to Red
  - Gold to Green
  - Teal to Purple
- **AI关键词**: `chameleon paint`, `color-shifting`, `flip-flop effect`, `multi-chromatic`, `angle-dependent color`, `iridescent shift`

### 2. Gradient/Fade 渐变涂装
- **英文术语**: Gradient Paint, Fade, Ombre Effect
- **技术**: 喷枪分层过渡
- **AI关键词**: `gradient fade`, `ombre effect`, `color transition`, `blended colors`, `graduated tones`

### 3. Metal Flake 金属片效果
- **英文术语**: Metal Flake, Large Flake, Glitter
- **特征**: 大尺寸金属颗粒，强烈闪光
- **尺寸**: 微小、中等、大片
- **AI关键词**: `metal flake`, `large flake effect`, `chunky glitter`, `sparkle finish`, `flake paint`

### 4. Prismatic/Holographic 幻彩效果
- **英文术语**: Prismatic, Holographic, Rainbow Effect
- **特征**: 彩虹色散射、多色反射
- **AI关键词**: `holographic`, `prismatic effect`, `rainbow shimmer`, `multi-color refraction`, `spectral shift`

### 5. Satin Chrome/Brushed Metal 缎面铬/拉丝金属
- **英文术语**: Satin Chrome, Frozen Metal, Brushed Steel Look
- **特征**: 金属质感 + 哑光表面
- **AI关键词**: `satin chrome`, `brushed metal finish`, `frozen chrome`, `matte metallic`

### 6. Texture Finish 纹理涂装
- **英文术语**: Textured Paint, Wrinkle Finish, Hammer Finish
- **类型**:
  - Hammer Finish（锤纹）
  - Wrinkle Finish（皱纹）
  - Orange Peel（橘皮纹）
- **AI关键词**: `textured surface`, `hammer finish`, `wrinkle effect`, `tactile coating`

---

## 材质物理特性

### PBR材质参数体系

#### 1. Albedo/Base Color 反照率/基础色
- **定义**: 漫反射颜色，无方向光照的固有色
- **非金属**: 用作漫反射颜色
- **金属**: 用作镜面反射颜色
- **AI关键词**: `base color`, `albedo map`, `diffuse color`, `surface color`

#### 2. Metallic 金属度
- **范围**: 0.0（非金属/电介质）到 1.0（金属）
- **典型值**:
  - 塑料/橡胶: 0.0
  - 车漆（非金属层）: 0.0-0.1
  - 铝合金: 0.9-1.0
  - 铬: 1.0
  - 碳纤维: 0.0-0.2
- **AI关键词**: `metallic surface`, `metal material`, `non-metallic`, `metalness value`

#### 3. Roughness 粗糙度
- **范围**: 0.0（完全光滑/镜面）到 1.0（完全粗糙/漫反射）
- **视觉效果**:
  - 低值：锐利、明亮的镜面反射
  - 高值：宽广、模糊的漫反射
- **典型值**:
  - 高光车漆: 0.05-0.15
  - 哑光车漆: 0.6-0.9
  - 抛光金属: 0.1-0.2
  - 拉丝金属: 0.3-0.5
  - 碳纤维(清漆): 0.1-0.2
- **AI关键词**: `roughness`, `surface smoothness`, `glossy surface` (low), `rough texture` (high)

#### 4. Specular/Reflectivity 镜面反射率
- **定义**: 法线入射角的反射率（F0值）
- **非金属典型值**: 0.02-0.05（4%）
- **金属**: 由Albedo定义
- **清漆层**: 汽车涂装的额外镜面层（roughness通常为0或极小值）
- **AI关键词**: `specular reflection`, `reflective surface`, `mirror-like`, `F0 value`

#### 5. Transparency/Opacity 透明度
- **范围**: 0.0（完全透明）到 1.0（完全不透明）
- **应用**: 玻璃、灯罩、透明塑料
- **AI关键词**: `transparent`, `translucent`, `opacity`, `see-through`, `clear material`

#### 6. Refraction/IOR 折射率
- **常见值**:
  - 空气: 1.0
  - 水: 1.33
  - 汽车玻璃: 1.51-1.52
  - 塑料: 1.4-1.6
  - 钻石: 2.42
- **AI关键词**: `refractive`, `index of refraction`, `glass IOR`, `transparent refraction`

#### 7. Subsurface Scattering 次表面散射
- **应用**: 皮革、某些塑料、有机材料
- **效果**: 光线穿透表面，内部散射后返回
- **AI关键词**: `subsurface scattering`, `translucent material`, `light penetration`, `soft diffusion`

#### 8. Clear Coat 清漆层
- **特性**: 汽车涂装的额外透明保护层
- **参数**:
  - IOR: 1.5
  - Roughness: 0-0.1
  - Thickness: 影响反射和深度
- **AI关键词**: `clear coat`, `automotive lacquer`, `protective top layer`, `glossy clear finish`

---

## 行业标准与术语

### 1. OEM涂装规范

#### 主要汽车涂料供应商
- **PPG**: 全球领先的汽车涂料供应商
  - Paint Manager XI® 色彩管理系统
  - OEM Color Code定位指南
  - 国际汽车色彩标准制定者

- **Axalta** (前DuPont)
  - 独立的库存编号系统
  - 色彩配方数据库

- **BASF**
  - 品牌：Glasurit, Diamont, Onyx, Limco, Baslac
  - OEM认证最多的修补漆品牌
  - 覆盖北美99%在售车型

#### 行业术语
- **1K/2K系统**: One-part (1K) vs Two-part (2K) 配方
- **Mottling**: 金属漆/珠光漆不均匀的明暗斑点
- **OEM Color Code**: 原厂色号，通常位于车门框或引擎舱

### 2. 色卡系统

| 系统名称 | 供应商 | 应用场景 | 特点 |
|---------|--------|---------|------|
| PPG Color System | PPG | OEM涂装、修补漆 | 全球标准化色彩代码 |
| Axalta Color Database | Axalta | 汽车修补 | 跨品牌色彩交叉参考 |
| BASF Color Collections | BASF | 高端修补漆 | 最广泛的OEM认证 |
| RAL Classic | RAL | 工业涂装 | 欧洲标准色卡 |
| Pantone Automotive | Pantone | 设计开发 | 设计师色彩沟通标准 |

---

## 专业材质库

### 1. Substance Source (Adobe)
- **网站**: substance3d.adobe.com
- **类型**: 商业PBR材质库
- **内容**:
  - 扫描材质
  - 程序化材质
  - 智能材质
- **汽车相关**:
  - Metallic Car Paint
  - Chrome/Metal surfaces
  - Carbon Fiber
  - Leather/Fabric
- **命名规范**: `Material_Type_Variation_Resolution`
  - 示例: `Metal_Chrome_Polished_4K`
- **核心关键词**: `automotive paint`, `polished metal`, `brushed aluminum`, `carbon fiber weave`, `leather grain`

### 2. Quixel Megascans
- **网站**: quixel.com
- **类型**: 扫描PBR材质库（对UE免费）
- **规模**: 数万个材质和3D模型
- **技术**: 真实世界扫描数据
- **工具**: Quixel Mixer（免费）
- **命名规范**: 描述性名称 + 分辨率
- **核心关键词**: `scanned metal`, `photogrammetry surface`, `realistic texture`, `high-detail material`

### 3. Poliigon
- **网站**: poliigon.com
- **类型**: 商业PBR纹理库
- **集成**: KeyShot官方集成
- **内容**: 纹理、模型、HDRI
- **汽车材质**:
  - Car Metal Texture
  - Paint Surfaces
  - Interior Materials
- **核心关键词**: `photorealistic`, `4K/8K texture`, `seamless material`, `tiling texture`

### 4. KeyShot Material Library
- **软件**: KeyShot渲染器
- **内容**: 700+预设材质
  - DuPont汽车涂装
  - Sørensen皮革
  - 金属/玻璃/宝石
  - 织物/液体
- **设计理念**: 极简参数，易于使用
- **核心关键词**: `preset material`, `KeyShot paint`, `automotive finish`, `DuPont coating`

### 5. VRED Material Library
- **软件**: Autodesk VRED（汽车可视化专业软件）
- **专业性**: 专为汽车行业设计
- **材质类型**:
  - Automotive Paint
  - Metallic/Pearlescent
  - Interior Materials
  - Glass/Transparent
- **核心关键词**: `automotive visualization`, `VRED material`, `car paint shader`, `professional rendering`

### 6. Unreal Engine Automotive Materials
- **平台**: Epic Games
- **资源**: 186+汽车材质和材质实例
- **包含**:
  - Car Paint
  - Metals
  - Glass
  - Leather
  - Textiles
  - Wood
  - Carbon Fibre
- **优势**: 实时渲染、免费
- **核心关键词**: `real-time material`, `UE automotive`, `game-engine quality`, `PBR shader`

### 7. BlenderKit
- **网站**: blenderkit.com
- **类型**: 开源/免费材质库
- **汽车资源**:
  - Metallic Car Paint（免费）
  - Procedural Vehicle Paint
  - Metal Materials
- **优势**: 开源社区、免费资源
- **核心关键词**: `free material`, `Blender shader`, `procedural paint`, `open-source asset`

---

## 优质资源清单

### 车漆与涂装工艺

#### 1. **Eastwood - Candy, Pearl and Metallic Paints Guide**
- **链接**: https://www.eastwood.com/garage/what-is-the-difference-between-candy-pearl-and-metallic-paint/
- **资源类型**: 工艺手册 / 教育内容
- **核心关键词**:
  - `candy paint layering`
  - `pearl vs metallic`
  - `3-stage paint process`
- **分类覆盖**: 车漆（糖果漆、珠光、金属漆）
- **Prompt适用性**: ⭐⭐⭐⭐⭐ - 提供清晰的视觉效果描述，直接可用于AI生成

#### 2. **UreChem Paints - Pearl vs Metallic vs Candy**
- **链接**: https://www.urechem-paints.com/pearl-vs-metallic-vs-candy-choosing-the-right-finish-for-your-project/
- **资源类型**: 术语词典 / 对比指南
- **核心关键词**:
  - `multi-dimensional shimmer`
  - `translucent candy coat`
  - `aluminum flake sparkle`
- **分类覆盖**: 车漆对比分析
- **Prompt适用性**: ⭐⭐⭐⭐⭐ - 详细对比，帮助选择合适的材质描述词

#### 3. **Paint With Pearl - Chameleon Paint**
- **链接**: https://www.paintwithpearl.com/chameleon-paint/
- **资源类型**: 产品目录 / 视觉案例
- **核心关键词**:
  - `color-shifting pigment`
  - `6-color transition`
  - `multi-chromatic effect`
  - `flip-flop finish`
- **分类覆盖**: 特殊效果涂装
- **Prompt适用性**: ⭐⭐⭐⭐⭐ - 丰富的配色案例，直接参考

#### 4. **The Candy Shop - Flip Flop Paint Guide**
- **链接**: https://thecandeshop.com/flip-flop-paint/
- **资源类型**: 工艺手册 / 应用指南
- **核心关键词**:
  - `angle-dependent color`
  - `reflective base layer`
  - `chameleon effect`
- **分类覆盖**: 特殊效果 / 变色涂装
- **Prompt适用性**: ⭐⭐⭐⭐ - 技术细节丰富，有助于理解效果原理

### 金属材质与表面处理

#### 5. **AMG Industries - Surface Finishing Methods**
- **链接**: https://www.amgindustries.com/surface-finishing/
- **资源类型**: 工艺手册
- **核心关键词**:
  - `polished chrome`
  - `electroplating finish`
  - `buffed surface`
- **分类覆盖**: 金属表面处理（抛光、电镀、粉末涂装）
- **Prompt适用性**: ⭐⭐⭐⭐ - 专业术语清晰，适合高端金属效果

#### 6. **Aixihardware - Chrome Plating vs Anodizing**
- **链接**: https://www.aixihardware.com/what-is-the-difference-between-chrome-plated-and-anodized/
- **资源类型**: 术语词典 / 对比指南
- **核心关键词**:
  - `mirror chrome finish`
  - `anodized aluminum`
  - `hard-coat anodizing`
  - `decorative plating`
- **分类覆盖**: 金属表面处理对比
- **Prompt适用性**: ⭐⭐⭐⭐⭐ - 清晰区分不同工艺的视觉效果

#### 7. **Alizn Carbon Fiber - Plain vs Twill Weave**
- **链接**: https://www.alizn-carbon-fiber.com/plain-vs-twill-carbon-fiber-weave-in-customization/
- **资源类型**: 工艺手册 / 视觉案例
- **核心关键词**:
  - `2x2 twill weave`
  - `plain weave checkerboard`
  - `diagonal pattern`
  - `carbon fiber texture`
- **分类覆盖**: 碳纤维纹理
- **Prompt适用性**: ⭐⭐⭐⭐⭐ - 具体纹理描述，非常适合AI生成

#### 8. **RPM Carbon - Carbon Fiber Weaves Explained**
- **链接**: https://rpmcarbon.com/pages/carbon-fiber-weaves-twill-plain-forged
- **资源类型**: 术语词典 / 视觉案例
- **核心关键词**:
  - `forged carbon`
  - `twill line pattern`
  - `woven texture`
  - `CF finish`
- **分类覆盖**: 碳纤维各类编织
- **Prompt适用性**: ⭐⭐⭐⭐⭐ - 详细图解，易于理解和应用

### 玻璃与透明材质

#### 9. **Window Tinting 101 - Tint Terminology**
- **链接**: https://www.atomicautosalon.com/single-post/window-tinting-101-learning-window-tint-terminology
- **资源类型**: 术语词典
- **核心关键词**:
  - `VLT (Visible Light Transmittance)`
  - `reflective tint`
  - `ceramic coating`
  - `IR rejection`
- **分类覆盖**: 玻璃 / 窗膜
- **Prompt适用性**: ⭐⭐⭐⭐ - 专业术语，适合精确控制透明度

#### 10. **Tint Depot - Silver Reflective/Mirror Tint**
- **链接**: https://tintdepot.com/product/silver-reflective-mirror-tint-5-15-30-50-70/
- **资源类型**: 产品目录 / 视觉案例
- **核心关键词**:
  - `mirror tint`
  - `reflective coating`
  - `tinted glass`
  - `privacy glass`
- **分类覆盖**: 玻璃反射效果
- **Prompt适用性**: ⭐⭐⭐⭐ - 不同透光度的视觉参考

### 内饰材质

#### 11. **Compo-Sil - Automotive Interior Trim**
- **链接**: https://www.compo-sil.com/automotive-interior-trim/
- **资源类型**: 材质手册
- **核心关键词**:
  - `leather upholstery`
  - `fabric trim`
  - `wood veneer`
  - `soft-touch plastic`
- **分类覆盖**: 内饰材质（皮革、织物、木饰、塑料）
- **Prompt适用性**: ⭐⭐⭐⭐ - 全面覆盖内饰材质类型

#### 12. **Upholstery Supply USA - Automotive Upholstery Materials**
- **链接**: https://www.upholsterysupplyusa.com/resources/common-automotive-upholstery-materials
- **资源类型**: 材质手册 / 术语词典
- **核心关键词**:
  - `nylon fabric`
  - `vinyl upholstery`
  - `perforated leather`
  - `suede texture`
  - `Alcantara`
- **分类覆盖**: 内饰织物和皮革
- **Prompt适用性**: ⭐⭐⭐⭐⭐ - 详细的材质特性描述

### 3D渲染与PBR材质

#### 13. **Substance 3D - PBR Guide Part 2**
- **链接**: https://substance3d.adobe.com/tutorials/courses/the-pbr-guide-part-2
- **资源类型**: 教程 / 技术文档
- **核心关键词**:
  - `metallic workflow`
  - `roughness map`
  - `albedo texture`
  - `PBR parameters`
- **分类覆盖**: 所有材质的PBR参数
- **Prompt适用性**: ⭐⭐⭐ - 技术向，帮助理解材质物理属性

#### 14. **Physically Based - PBR Values Database**
- **链接**: https://physicallybased.info/
- **资源类型**: 数据库 / 参数参考
- **核心关键词**:
  - `IOR values`
  - `metalness reference`
  - `F0 reflectance`
  - `measured materials`
- **分类覆盖**: 真实材质的物理参数
- **Prompt适用性**: ⭐⭐⭐ - 用于精确的材质参数设置

#### 15. **Lightmap - Car Studio Lighting for CGI**
- **链接**: https://www.lightmap.co.uk/blog/lighting-for-automotive-rendering/
- **资源类型**: 教程 / 视觉案例
- **核心关键词**:
  - `studio lighting setup`
  - `automotive CGI`
  - `reflective surface lighting`
  - `glancing angle reflection`
- **分类覆盖**: 汽车渲染照明（影响材质表现）
- **Prompt适用性**: ⭐⭐⭐⭐ - 理解材质如何在不同光照下表现

### AI生成模型资源

#### 16. **PromptHero - Stable Diffusion Car Prompts**
- **链接**: https://prompthero.com/stable-diffusion-car-prompts
- **资源类型**: Prompt案例库
- **核心关键词**:
  - `glossy metallic textures`
  - `polished finish`
  - `aerodynamic curves`
  - `reflective panels`
- **分类覆盖**: 车漆 / 金属 / 整车
- **Prompt适用性**: ⭐⭐⭐⭐⭐ - 直接可用的AI生成案例

#### 17. **Geeky Gadgets - 100 Midjourney Material Prompts**
- **链接**: https://www.geeky-gadgets.com/midjourney-texture-and-material-text-prompts/
- **资源类型**: Prompt词典
- **核心关键词**:
  - `glossy`
  - `metallic`
  - `hammered metal`
  - `polished stone`
  - `iridescent`
  - `holographic`
- **分类覆盖**: 各类材质纹理
- **Prompt适用性**: ⭐⭐⭐⭐⭐ - 针对Midjourney优化的关键词列表

#### 18. **AIarty - Midjourney Car Prompts**
- **链接**: https://www.aiarty.com/midjourney-prompts/midjourney-car-prompts.htm
- **资源类型**: Prompt案例库
- **核心关键词**:
  - `sleek aerodynamic lines`
  - `glossy polished finish`
  - `chrome accents`
  - `carbon fiber details`
- **分类覆盖**: 汽车整体 + 材质细节
- **Prompt适用性**: ⭐⭐⭐⭐⭐ - 完整的汽车生成示例

### 行业标准与色彩系统

#### 19. **PPG Refinish - OEM Color Code Guide**
- **链接**: https://www.ppg.com/en-US/refinish/support/user-guides-and-manuals/oem-color-code-locations-guide
- **资源类型**: 官方标准 / 参考手册
- **核心关键词**:
  - `OEM color code`
  - `factory paint specification`
  - `automotive color standard`
- **分类覆盖**: 车漆色彩标准
- **Prompt适用性**: ⭐⭐⭐ - 色彩名称参考，间接应用

#### 20. **HD Paint Code - Vehicle Color Database**
- **链接**: https://hdpaintcode.com/
- **资源类型**: 数据库 / 色彩查询
- **核心关键词**:
  - `paint code lookup`
  - `manufacturer color name`
  - `OEM finish type`
- **分类覆盖**: 全品牌车漆代码
- **Prompt适用性**: ⭐⭐⭐⭐ - 可以用真实车型色彩名称作为参考

---

## 汽车材质关键词对照表

### 车漆类别（50个关键词）

| 中文 | 英文术语 | 视觉效果描述 | Prompt关键词 |
|-----|---------|------------|-------------|
| **基础车漆** |
| 素色漆 | Solid Paint | 纯色无闪光，均匀一致 | `solid color`, `flat paint`, `single-tone` |
| 金属漆 | Metallic Paint | 铝粉闪烁，粒状光泽 | `metallic`, `metal flake`, `sparkling finish` |
| 珠光漆 | Pearl Paint | 彩虹光泽，角度变色 | `pearlescent`, `pearl shimmer`, `iridescent` |
| 糖果漆 | Candy Paint | 深邃透明，高饱和度 | `candy finish`, `translucent coating`, `deep gloss` |
| 哑光漆 | Matte Finish | 无光泽，柔和低调 | `matte`, `flat finish`, `non-reflective` |
| 高光漆 | High Gloss | 镜面反射，湿润感 | `high gloss`, `mirror finish`, `wet look` |
| **特殊效果** |
| 变色龙漆 | Chameleon Paint | 多色角度变化 | `color-shifting`, `chameleon effect`, `flip-flop` |
| 渐变漆 | Gradient Paint | 颜色平滑过渡 | `gradient fade`, `ombre`, `color transition` |
| 幻彩漆 | Holographic Paint | 彩虹棱镜效果 | `holographic`, `prismatic`, `rainbow shimmer` |
| 大金属片 | Large Flake | 粗颗粒强闪光 | `large flake`, `chunky glitter`, `heavy sparkle` |
| 缎面铬 | Satin Chrome | 金属哑光结合 | `satin chrome`, `brushed metal look`, `frozen chrome` |
| 镜面铬 | Mirror Chrome | 极致镜面反射 | `mirror chrome`, `ultra-reflective`, `polished chrome` |
| **光泽度** |
| 镜面光泽 | Mirror Gloss | 完美镜面，100%反射感 | `mirror-like`, `glass finish`, `perfect reflection` |
| 超高光 | Ultra Gloss | 湿润深邃，强反射 | `ultra-glossy`, `wet appearance`, `deep shine` |
| 标准高光 | Standard Gloss | 明亮光泽，标准车漆 | `glossy`, `shiny finish`, `bright reflection` |
| 半光 | Semi-Gloss | 适度光泽，柔和 | `semi-gloss`, `egg-shell`, `moderate sheen` |
| 缎面 | Satin | 丝绸质感，低光泽 | `satin`, `silk-like`, `soft luster` |
| 哑光 | Matte | 无反射，天鹅绒感 | `matte`, `velvet`, `non-shiny` |
| 平光 | Flat | 完全漫反射，粉笔感 | `flat`, `chalky`, `dead flat` |
| **颜色效果** |
| 金属红 | Metallic Red | 红色+金属闪光 | `metallic red`, `ruby sparkle`, `red metal flake` |
| 珠光白 | Pearl White | 白色+彩虹光泽 | `pearl white`, `white iridescence`, `pearlescent ivory` |
| 糖果苹果红 | Candy Apple Red | 深红透明光泽 | `candy apple red`, `translucent crimson`, `deep red candy` |
| 冰川银 | Glacier Silver | 冷色调银色 | `glacier silver`, `ice silver`, `cool metallic silver` |
| 钛金灰 | Titanium Gray | 金属质感灰色 | `titanium gray`, `gunmetal`, `metallic graphite` |
| 极光蓝 | Aurora Blue | 蓝色变色效果 | `aurora blue`, `color-shift blue`, `mystique blue` |
| 日落金 | Sunset Gold | 温暖金色渐变 | `sunset gold`, `warm metallic gold`, `amber gold` |
| 幽灵紫 | Phantom Purple | 紫色变色龙效果 | `phantom purple`, `chameleon purple`, `mystic violet` |
| 赛车黄 | Racing Yellow | 高饱和度亮黄 | `racing yellow`, `vibrant yellow`, `speed yellow` |
| 午夜蓝 | Midnight Blue | 深蓝珠光 | `midnight blue`, `deep pearl blue`, `navy shimmer` |
| **工艺特征** |
| 单层漆 | Single Stage | 一步到位涂装 | `single-stage paint`, `one-step finish` |
| 双层漆 | Two Stage | 底色+清漆 | `base-clear system`, `two-stage paint` |
| 三层漆 | Three Stage | 底+效果+清漆 | `tri-coat`, `three-layer system` |
| 清漆层 | Clear Coat | 透明保护层 | `clear coat`, `glossy topcoat`, `protective lacquer` |
| 底色层 | Base Coat | 颜色基础层 | `base color`, `undercoat`, `color layer` |
| **纹理效果** |
| 桔皮纹 | Orange Peel | 细微波纹质感 | `orange peel texture`, `subtle grain` |
| 镜面平整 | Glass Smooth | 完全平滑无纹理 | `glass-smooth`, `perfectly flat`, `mirror-flat` |
| 微粒感 | Fine Grain | 细腻颗粒质感 | `fine metallic grain`, `micro-texture` |
| 深邃感 | Deep Finish | 多层次深度感 | `deep finish`, `layered depth`, `dimensional paint` |
| 湿润感 | Wet Look | 永久湿润外观 | `wet-look`, `liquid appearance`, `freshly painted` |
| **专业术语** |
| 金属基底 | Metallic Base | 反射金属底层 | `reflective base`, `metallic ground`, `metal undercoat` |
| 效果层 | Effect Layer | 特殊效果中间层 | `effect coat`, `special mid-layer` |
| 双色效果 | Two-Tone | 双颜色设计 | `two-tone paint`, `dual-color`, `bi-color finish` |
| 条纹涂装 | Racing Stripe | 赛车条纹装饰 | `racing stripes`, `rally stripes`, `hood stripes` |
| 拉花图案 | Graphics/Decal | 图案涂装 | `painted graphics`, `custom artwork`, `livery design` |
| 原厂漆 | OEM Paint | 原厂涂装 | `factory finish`, `OEM coating`, `original paint` |
| 改装漆 | Custom Paint | 定制涂装 | `custom paint job`, `aftermarket finish` |
| 修补漆 | Refinish Paint | 修复重涂 | `refinish coating`, `repair paint` |

### 金属件类别（30个关键词）

| 中文 | 英文术语 | 表面处理工艺 | Prompt关键词 |
|-----|---------|------------|-------------|
| **抛光金属** |
| 镜面抛光 | Mirror Polish | 极致抛光，镜面效果 | `mirror-polished`, `highly polished`, `reflective chrome` |
| 高度抛光 | High Polish | 明亮反射抛光 | `high-polish`, `bright metal`, `buffed finish` |
| 标准抛光 | Standard Polish | 常规抛光光泽 | `polished metal`, `smooth finish`, `lustrous surface` |
| **拉丝金属** |
| 拉丝不锈钢 | Brushed Stainless | 单向线性纹理 | `brushed stainless steel`, `linear grain`, `directional texture` |
| 拉丝铝 | Brushed Aluminum | 铝合金拉丝 | `brushed aluminum`, `satin aluminum`, `anodized brush` |
| 缎面金属 | Satin Metal | 柔和拉丝效果 | `satin metal`, `soft brushed`, `matte metallic` |
| **电镀处理** |
| 装饰铬 | Decorative Chrome | 镜面铬电镀 | `chrome plated`, `bright chrome`, `mirror chrome` |
| 缎面铬 | Satin Chrome | 哑光铬电镀 | `satin chrome`, `brushed chrome`, `matte chrome` |
| 黑铬 | Black Chrome | 黑色铬电镀 | `black chrome`, `dark chrome plating`, `smoked chrome` |
| 镍铬 | Nickel Chrome | 镍铬复合电镀 | `nickel-chrome`, `triple-plated`, `layered chrome` |
| **阳极氧化** |
| 自然阳极 | Natural Anodized | 银色铝阳极 | `natural anodized`, `clear anodized aluminum` |
| 黑色阳极 | Black Anodized | 黑色阳极氧化 | `black anodized`, `hard-coat anodized`, `type III anodizing` |
| 彩色阳极 | Colored Anodized | 染色阳极氧化 | `colored anodizing`, `dyed anodized`, `red/blue/gold anodized` |
| 硬质阳极 | Hard Anodized | 硬质氧化层 | `hard anodized`, `type III coating`, `military-spec anodizing` |
| **特殊工艺** |
| 喷砂 | Sandblasted | 均匀磨砂质感 | `sandblasted`, `bead-blasted`, `matte texture` |
| 锤纹 | Hammer Finish | 锤击纹理 | `hammer-tone`, `hammered metal`, `textured finish` |
| 粉末涂装 | Powder Coated | 粉末喷涂 | `powder coated`, `durable coating`, `textured powder` |
| 电解抛光 | Electropolished | 电化学抛光 | `electropolished`, `chemically polished`, `smooth electrofinish` |
| **材质类型** |
| 铝合金 | Aluminum Alloy | 轻质铝材 | `aluminum alloy`, `lightweight metal`, `aircraft aluminum` |
| 不锈钢 | Stainless Steel | 耐腐蚀钢材 | `stainless steel`, `corrosion-resistant`, `polished steel` |
| 钛合金 | Titanium | 高强度钛材 | `titanium`, `titanium alloy`, `lightweight titanium` |
| 镁合金 | Magnesium | 超轻镁材 | `magnesium alloy`, `ultra-light metal` |
| 黄铜 | Brass | 金色铜合金 | `brass`, `polished brass`, `golden metal` |
| 铜 | Copper | 红铜材质 | `copper`, `polished copper`, `reddish metal` |
| **特殊效果** |
| 拉丝金 | Brushed Gold | 金色拉丝 | `brushed gold`, `gold anodized`, `satin gold` |
| 枪灰色 | Gunmetal | 深灰金属色 | `gunmetal`, `dark metallic gray`, `charcoal metal` |
| 玫瑰金 | Rose Gold | 粉金色电镀 | `rose gold`, `pink gold plating`, `copper-toned gold` |
| 古铜色 | Antique Bronze | 仿古铜效果 | `antique bronze`, `aged copper`, `patina finish` |
| 缎面镍 | Satin Nickel | 哑光镍电镀 | `satin nickel`, `brushed nickel`, `matte nickel plating` |
| 抛光铝 | Polished Aluminum | 镜面铝材 | `polished aluminum`, `mirror aluminum`, `bright alloy` |

### 玻璃类别（20个关键词）

| 中文 | 英文术语 | 透明度/反射/着色 | Prompt关键词 |
|-----|---------|----------------|-------------|
| **透明度等级** |
| 透明玻璃 | Clear Glass | 高透光（90%+ VLT） | `clear glass`, `transparent`, `crystal clear`, `see-through` |
| 浅色玻璃 | Light Tint | 中透光（50-70% VLT） | `lightly tinted`, `subtle tint`, `smoke tint` |
| 中色玻璃 | Medium Tint | 低透光（30-50% VLT） | `medium tint`, `privacy glass`, `dark tint` |
| 深色玻璃 | Dark Tint | 极低透光（5-20% VLT） | `dark tint`, `limo tint`, `blackout glass` |
| 隐私玻璃 | Privacy Glass | 原厂深色玻璃 | `privacy glass`, `factory tint`, `OEM dark glass` |
| **反射效果** |
| 镜面玻璃 | Mirror Glass | 高反射镜面 | `mirror glass`, `reflective tint`, `one-way mirror` |
| 银色反射 | Silver Reflective | 银色镜面 | `silver reflective`, `chrome mirror tint` |
| 金色反射 | Gold Reflective | 金色镜面 | `gold reflective`, `amber mirror glass` |
| 蓝色反射 | Blue Reflective | 蓝色镜面 | `blue reflective`, `sky mirror tint` |
| 绿色反射 | Green Reflective | 绿色镜面 | `green reflective`, `emerald tint` |
| **着色玻璃** |
| 烟灰色 | Smoke Gray | 灰色着色 | `smoke gray`, `charcoal tint`, `neutral gray glass` |
| 炭黑色 | Charcoal Black | 深黑着色 | `charcoal black`, `jet black tint`, `midnight glass` |
| 绿色玻璃 | Green Tint | 绿色着色 | `green tint`, `jade glass`, `emerald tinted` |
| 蓝色玻璃 | Blue Tint | 蓝色着色 | `blue tint`, `sapphire glass`, `ocean blue` |
| 古铜色 | Bronze Tint | 棕色着色 | `bronze tint`, `amber glass`, `golden brown` |
| **特殊玻璃** |
| 磨砂玻璃 | Frosted Glass | 半透明磨砂 | `frosted glass`, `etched glass`, `translucent matte` |
| 渐变玻璃 | Gradient Tint | 渐变着色 | `gradient tint`, `fade glass`, `graduated shade` |
| 陶瓷膜 | Ceramic Tint | 高端陶瓷着色 | `ceramic tint`, `nano-ceramic`, `IR-rejection glass` |
| 防爆膜 | Security Film | 增强防护 | `security film`, `shatter-resistant`, `laminated glass` |
| 抬头显示玻璃 | HUD Glass | 特殊涂层挡风玻璃 | `HUD windshield`, `head-up display glass`, `coated windscreen` |

### 内饰材质类别（35个关键词）

| 中文 | 英文术语 | 材质+纹理+颜色效果 | Prompt关键词 |
|-----|---------|------------------|-------------|
| **皮革材质** |
| 真皮 | Genuine Leather | 天然皮革纹理 | `genuine leather`, `full-grain leather`, `natural hide` |
| 纳帕皮 | Nappa Leather | 柔软高级皮革 | `Nappa leather`, `soft leather`, `premium supple hide` |
| Alcantara | Alcantara | 意大利麂皮绒 | `Alcantara`, `suede-like`, `premium microfiber` |
| 打孔皮革 | Perforated Leather | 透气孔皮革 | `perforated leather`, `ventilated hide`, `breathable leather` |
| 荔枝纹皮革 | Pebble Grain Leather | 细颗粒纹理 | `pebble grain`, `textured leather`, `fine grain hide` |
| 平滑皮革 | Smooth Leather | 光滑细腻 | `smooth leather`, `sleek hide`, `fine leather` |
| 磨砂皮革 | Suede | 麂皮质感 | `suede`, `nubuck`, `soft brushed leather` |
| 人造皮革 | Faux Leather | 合成皮革 | `faux leather`, `synthetic leather`, `vinyl upholstery` |
| 双色皮革 | Two-Tone Leather | 双色拼接 | `two-tone leather`, `contrasting hide`, `dual-color upholstery` |
| 菱形绗缝 | Diamond Quilted | 菱形缝线图案 | `diamond quilted`, `quilted leather`, `stitched pattern` |
| **织物材质** |
| 尼龙织物 | Nylon Fabric | 耐用编织面料 | `nylon fabric`, `woven textile`, `durable cloth` |
| 聚酯纤维 | Polyester | 合成纤维 | `polyester fabric`, `synthetic textile` |
| 麂皮绒 | Suede Fabric | 仿麂皮织物 | `suede fabric`, `microsuede`, `soft-touch textile` |
| 网眼织物 | Mesh Fabric | 透气网状 | `mesh fabric`, `breathable textile`, `perforated cloth` |
| 碳纤维布 | Carbon Fiber Fabric | 碳纤维编织 | `carbon fiber cloth`, `woven CF`, `technical textile` |
| 赛车织物 | Racing Fabric | 运动型织物 | `racing fabric`, `sport textile`, `performance cloth` |
| **木饰材质** |
| 胡桃木 | Walnut Wood | 深色木纹 | `walnut wood`, `dark wood grain`, `rich veneer` |
| 碳化木 | Ebony | 黑色木材 | `ebony`, `black wood`, `dark veneer` |
| 枫木 | Maple Wood | 浅色木纹 | `maple wood`, `light grain`, `blonde veneer` |
| 钢琴漆木饰 | Piano Black Wood | 高光黑木饰 | `piano black`, `high-gloss wood`, `lacquered veneer` |
| 开孔木饰 | Open Pore Wood | 自然开孔纹理 | `open-pore wood`, `natural grain`, `matte wood` |
| 碳纤维木饰 | Carbon Fiber Wood | 碳纤维+木材组合 | `carbon fiber wood trim`, `CF veneer`, `hybrid material` |
| **塑料材质** |
| 软触塑料 | Soft-Touch Plastic | 柔软触感涂层 | `soft-touch plastic`, `rubberized coating`, `tactile surface` |
| 高光塑料 | Glossy Plastic | 高光泽塑料 | `glossy plastic`, `piano black plastic`, `shiny trim` |
| 哑光塑料 | Matte Plastic | 哑光质感 | `matte plastic`, `flat finish plastic`, `non-reflective trim` |
| 纹理塑料 | Textured Plastic | 压纹表面 | `textured plastic`, `grained surface`, `embossed trim` |
| 金属漆塑料 | Metallic Plastic | 金属效果涂层 | `metallic plastic`, `painted trim`, `metal-look plastic` |
| 碳纹塑料 | Carbon-Look Plastic | 仿碳纤维纹理 | `carbon-look plastic`, `faux carbon`, `CF-pattern trim` |
| **金属内饰** |
| 拉丝铝饰板 | Brushed Aluminum Trim | 拉丝铝装饰 | `brushed aluminum`, `satin metal trim`, `anodized accents` |
| 抛光金属 | Polished Metal | 镜面金属饰件 | `polished metal`, `chrome trim`, `bright accents` |
| 钛金属饰件 | Titanium Trim | 钛合金装饰 | `titanium trim`, `lightweight metal`, `titanium accents` |
| **特殊效果** |
| 氛围照明材质 | Ambient Lit Material | 背光材质 | `ambient lighting`, `backlit trim`, `illuminated surface` |
| 反光缝线 | Contrast Stitching | 对比色缝线 | `contrast stitching`, `accent thread`, `decorative seam` |
| 香槟金装饰 | Champagne Gold Trim | 金色金属饰件 | `champagne gold`, `rose gold trim`, `warm metal accent` |
| 碳纤维+金属 | CF + Metal Hybrid | 复合材质 | `carbon fiber metal hybrid`, `mixed materials`, `CF with aluminum` |

---

## Prompt使用示例

### 车漆类别示例

#### 示例1: 高端珠光白涂装
```
A luxury sports car with pearlescent white paint finish, iridescent shimmer,
rainbow-like color shift under sunlight, multi-dimensional pearl coating,
high gloss clear coat, mirror-smooth surface, wet-look appearance,
studio lighting, photorealistic automotive photography
```
**适用场景**: 高端轿车、概念车展示
**材质关键词**: `pearlescent white`, `iridescent shimmer`, `high gloss`, `wet-look`

#### 示例2: 哑光黑赛车涂装
```
Aggressive race car with matte black finish, flat non-reflective coating,
velvet-like texture, carbon fiber accents, satin black trim,
racing graphics in contrasting colors, low-key appearance,
dramatic lighting, motorsport photography style
```
**适用场景**: 性能车、赛车、改装车
**材质关键词**: `matte black`, `flat finish`, `non-reflective`, `velvet texture`

#### 示例3: 糖果红金属涂装
```
Custom hot rod with candy apple red paint, translucent deep red coating
over silver metallic base, glossy mirror finish, layered depth effect,
wet-look shine, ultra-glossy clear coat, chrome accents,
classic car photography, sunset lighting
```
**适用场景**: 改装车、古董车、展示车
**材质关键词**: `candy apple red`, `translucent coating`, `silver metallic base`, `ultra-glossy`

#### 示例4: 变色龙紫蓝涂装
```
Modern supercar with chameleon paint finish, color-shifting from purple to blue,
multi-chromatic effect, flip-flop coating, angle-dependent colors,
iridescent surface, 6-color transition, high-gloss clear coat,
automotive studio setup, dynamic angle photography
```
**适用场景**: 超跑、概念车、特殊定制
**材质关键词**: `chameleon paint`, `color-shifting`, `purple to blue`, `multi-chromatic`

#### 示例5: 金属灰珠光涂装
```
Premium sedan with titanium gray metallic paint, subtle pearl effect,
silver metal flakes, semi-gloss finish, sophisticated elegance,
brushed aluminum accents, chrome trim details,
professional automotive photography, soft natural lighting
```
**适用场景**: 豪华轿车、行政座驾
**材质关键词**: `titanium gray`, `metallic`, `subtle pearl`, `semi-gloss`

---

### 金属件类别示例

#### 示例1: 镜面抛光铬装饰
```
Automotive detail shot of mirror-polished chrome trim,
ultra-reflective surface, bright chrome plating, flawless finish,
perfect mirror reflection, high-polish buffed surface,
luxury car accents, macro photography, studio lighting
```
**适用场景**: 高端装饰件、保险杠、格栅
**材质关键词**: `mirror-polished chrome`, `ultra-reflective`, `bright chrome plating`

#### 示例2: 拉丝铝轮毂
```
Close-up of brushed aluminum alloy wheel, directional linear grain,
satin finish, anodized surface, precision machined,
lightweight metal, modern design, technical photography
```
**适用场景**: 轮毂、装饰面板
**材质关键词**: `brushed aluminum`, `directional grain`, `satin finish`, `anodized`

#### 示例3: 黑色阳极氧化装饰
```
Performance car with black anodized aluminum accents,
hard-coat anodizing, matte black metal finish,
type III coating, durable surface, tactical appearance,
carbon fiber integration, motorsport aesthetic
```
**适用场景**: 性能车零件、运动装饰
**材质关键词**: `black anodized`, `hard-coat`, `matte black metal`, `type III`

---

### 玻璃类别示例

#### 示例1: 深色隐私玻璃
```
Luxury SUV with dark privacy glass, 5% limo tint,
charcoal black windows, reflective surface,
ceramic tint technology, UV protection,
sleek mysterious appearance, professional photography
```
**适用场景**: 豪华SUV、行政车辆
**材质关键词**: `dark privacy glass`, `limo tint`, `charcoal black`, `ceramic tint`

#### 示例2: 渐变玻璃顶棚
```
Panoramic sunroof with gradient tint glass,
fade from dark to light, smooth color transition,
UV-blocking coating, crystal clear top section,
architectural automotive design, interior lighting
```
**适用场景**: 全景天窗、概念车
**材质关键词**: `gradient tint`, `fade effect`, `UV-blocking`, `crystal clear`

---

### 内饰材质类别示例

#### 示例1: 菱形绗缝真皮座椅
```
Premium car interior with diamond quilted Nappa leather seats,
soft supple hide, precision stitching pattern,
contrasting thread, perforated leather inserts,
luxury upholstery, studio automotive interior photography
```
**适用场景**: 豪华轿车、高端SUV内饰
**材质关键词**: `diamond quilted`, `Nappa leather`, `perforated`, `contrast stitching`

#### 示例2: 碳纤维+Alcantara组合
```
Race car interior with carbon fiber dashboard,
2x2 twill weave pattern, glossy clear-coated CF,
Alcantara-wrapped steering wheel, suede-like texture,
brushed aluminum accents, motorsport design
```
**适用场景**: 性能车、赛车内饰
**材质关键词**: `carbon fiber`, `2x2 twill`, `Alcantara`, `suede-like`, `brushed aluminum`

#### 示例3: 开孔胡桃木+金属装饰
```
Executive sedan interior with open-pore walnut wood veneer,
natural grain texture, matte finish, handcrafted details,
brushed aluminum inlays, ambient lighting integration,
sophisticated luxury, premium automotive interior
```
**适用场景**: 豪华轿车、高端内饰
**材质关键词**: `open-pore walnut`, `natural grain`, `brushed aluminum`, `ambient lighting`

---

## 材质组合推荐

### 1. 高端豪华风格 (Luxury Premium)

**外观材质组合**:
- **车漆**: Pearl White (珠光白) / Titanium Gray Metallic (钛金灰金属)
- **轮毂**: Mirror-Polished Chrome / Brushed Aluminum
- **装饰件**: Bright Chrome Trim
- **玻璃**: Light Smoke Tint (浅烟灰)

**内饰材质组合**:
- **座椅**: Diamond Quilted Nappa Leather (菱形绗缝纳帕皮)
- **仪表台**: Open-Pore Wood Veneer + Brushed Aluminum
- **方向盘**: Perforated Leather with Contrast Stitching
- **饰板**: Piano Black + Champagne Gold Accents

**Prompt示例**:
```
Ultra-luxury sedan with pearlescent white paint, mirror-polished chrome trim,
brushed aluminum wheels, diamond quilted Nappa leather interior,
open-pore walnut wood veneer, champagne gold accents,
ambient lighting, photorealistic automotive visualization
```

---

### 2. 运动性能风格 (Performance Sporty)

**外观材质组合**:
- **车漆**: Matte Black / Candy Red / Chameleon Purple-Blue
- **轮毂**: Black Anodized Aluminum / Forged Carbon Fiber
- **装饰件**: Carbon Fiber Accents (2×2 Twill)
- **玻璃**: Dark Tint (深色)

**内饰材质组合**:
- **座椅**: Alcantara + Perforated Leather
- **仪表台**: Carbon Fiber (Glossy Clear Coat)
- **方向盘**: Alcantara with Racing Stitching
- **饰板**: Brushed Aluminum + Carbon Fiber

**Prompt示例**:
```
High-performance sports car with matte black finish, carbon fiber body kit,
2x2 twill weave pattern, black anodized wheels,
Alcantara racing interior, carbon fiber dashboard,
red contrast stitching, aggressive motorsport design
```

---

### 3. 未来科技风格 (Futuristic Tech)

**外观材质组合**:
- **车漆**: Satin Chrome / Holographic Finish / Ultra Gloss White
- **轮毂**: Polished Aluminum / Titanium
- **装饰件**: LED-Integrated Trim / Mirror Chrome
- **玻璃**: Gradient Tint / HUD Windshield

**内饰材质组合**:
- **座椅**: Smooth White Leather + Perforated Inserts
- **仪表台**: Glossy White Plastic + Backlit Panels
- **方向盘**: Soft-Touch with Ambient Lighting
- **饰板**: Brushed Titanium + LED Accents

**Prompt示例**:
```
Futuristic concept car with satin chrome finish, holographic accents,
gradient tint glass canopy, polished titanium wheels,
minimalist white leather interior, backlit dashboard panels,
ambient LED lighting, ultra-modern automotive design
```

---

### 4. 复古经典风格 (Vintage Classic)

**外观材质组合**:
- **车漆**: Candy Apple Red / Racing Green / Cream Ivory
- **轮毂**: Polished Chrome Wire Wheels
- **装饰件**: Bright Chrome Bumpers
- **玻璃**: Clear Glass / Light Green Tint

**内饰材质组合**:
- **座椅**: Tan Leather / Red Vinyl
- **仪表台**: Walnut Wood Veneer
- **方向盘**: Wooden Rim with Chrome Spokes
- **饰板**: Chrome + Bakelite

**Prompt示例**:
```
Classic vintage roadster with candy apple red paint,
bright chrome bumpers, wire-spoke wheels,
tan leather bench seats, walnut wood dashboard,
chrome-spoke steering wheel, retro automotive styling
```

---

### 5. 越野硬派风格 (Rugged Off-Road)

**外观材质组合**:
- **车漆**: Matte Military Green / Textured Black / Desert Tan
- **轮毂**: Black Powder Coated Steel / Beadlock
- **装饰件**: Black Anodized / Protective Coating
- **玻璃**: Medium Tint

**内饰材质组合**:
- **座椅**: Heavy-Duty Fabric / Vinyl
- **仪表台**: Textured Plastic / Rubberized Coating
- **方向盘**: Rubberized Grip
- **饰板**: Powder-Coated Metal / Tactical Black

**Prompt示例**:
```
Rugged off-road SUV with matte military green paint,
textured powder-coated bumpers, black beadlock wheels,
heavy-duty fabric interior, rubberized surfaces,
tactical design, adventure-ready vehicle
```

---

## 材质变体Prompt集

### 同一设计的5种材质表现 - 概念跑车

#### 基础描述
```
Futuristic supercar with aggressive aerodynamic design,
sharp angular bodywork, LED lighting strips,
large air intakes, active rear spoiler,
low-profile racing wheels, studio lighting setup
```

---

#### 变体1: 高光珠光白
```
+ pearlescent white paint finish, iridescent shimmer,
rainbow color shift, ultra-glossy clear coat,
mirror-smooth surface, wet-look appearance,
polished chrome accents, crystal clear windows
```
**风格**: 高端展示、概念车发布会
**情感**: 纯净、未来、精致

---

#### 变体2: 哑光黑碳纤维
```
+ matte black finish, exposed carbon fiber body panels,
2x2 twill weave pattern, satin clear coat,
black anodized aluminum trim, dark tinted windows,
stealth appearance, motorsport aesthetic
```
**风格**: 性能导向、赛道机器
**情感**: 力量、神秘、专业

---

#### 变体3: 变色龙紫蓝
```
+ chameleon paint finish, color-shifting from deep purple to electric blue,
multi-chromatic effect, flip-flop coating,
angle-dependent iridescence, high-gloss clear coat,
chrome mirror accents, reflective glass
```
**风格**: 个性化定制、展车
**情感**: 动感、独特、前卫

---

#### 变体4: 缎面铬银
```
+ satin chrome finish, brushed metal appearance,
frozen silver coating, matte metallic surface,
mirror chrome accents on details,
semi-reflective windows, futuristic metal aesthetic
```
**风格**: 科幻、概念展示
**情感**: 冷峻、科技、未来

---

#### 变体5: 糖果红金属
```
+ candy apple red paint, translucent deep red coating
over gold metallic base, ultra-glossy mirror finish,
layered depth effect, polished gold wheels,
lightly tinted windows, exotic supercar appearance
```
**风格**: 激情性能、超跑
**情感**: 速度、激情、奢华

---

## 针对现有提示词库的材质关键词集成方案

### 集成策略

#### 1. **分层插入法** (Layered Insertion)

在现有prompt结构中分3个层次插入材质关键词:

**Layer 1: 主材质定义** (Primary Material Definition)
- 位置: 车辆类型描述之后
- 示例: `sports car` → `sports car with metallic blue paint`

**Layer 2: 材质细节** (Material Details)
- 位置: 设计特征描述中
- 示例: `aerodynamic body` → `aerodynamic body with glossy carbon fiber accents`

**Layer 3: 视觉效果** (Visual Effects)
- 位置: 光照/氛围描述前
- 示例: `studio lighting` → `mirror-like reflective surface, studio lighting`

#### 示例应用:
```
原始prompt:
"Modern sports car, aggressive design, large wheels, studio photography"

集成后:
"Modern sports car with pearlescent white paint (Layer 1),
aggressive design with carbon fiber splitter and side skirts (Layer 2),
large polished aluminum wheels, mirror-smooth glossy surface (Layer 3),
studio photography"
```

---

#### 2. **材质标签系统** (Material Tag System)

创建可复用的材质标签组合:

**车漆标签组**:
- `#LuxuryPaint`: `pearlescent finish, high gloss clear coat, mirror-smooth`
- `#SportPaint`: `matte finish, carbon fiber accents, aggressive coating`
- `#ExoticPaint`: `candy paint, metallic base, ultra-glossy, deep shine`
- `#StealthPaint`: `matte black, flat finish, non-reflective, tactical`

**金属标签组**:
- `#ChromeAccents`: `polished chrome trim, mirror-finish, bright metal`
- `#BrushedMetal`: `brushed aluminum, satin finish, directional grain`
- `#BlackMetal`: `black anodized, hard-coat, matte black trim`

**使用方法**:
```
Prompt: "Luxury sedan, elegant design, #LuxuryPaint, #ChromeAccents, studio lighting"

展开为:
"Luxury sedan, elegant design, pearlescent finish, high gloss clear coat,
mirror-smooth surface, polished chrome trim, mirror-finish accents,
bright metal details, studio lighting"
```

---

#### 3. **风格预设集成** (Style Preset Integration)

为不同用途创建完整的材质预设:

**预设A: 豪华展示** (Luxury Showcase)
```yaml
paint: pearlescent white / titanium gray metallic
finish: ultra-gloss clear coat
metal: polished chrome + brushed aluminum
glass: light tint
interior: Nappa leather, wood veneer
lighting: soft studio, high-key
```

**预设B: 性能运动** (Performance Sport)
```yaml
paint: matte black / candy red / chameleon
finish: satin clear / flat matte
metal: black anodized, carbon fiber
glass: dark tint
interior: Alcantara, CF dashboard
lighting: dramatic, low-key
```

**预设C: 未来科技** (Futuristic Tech)
```yaml
paint: satin chrome / holographic / ultra-gloss white
finish: metallic sheen / mirror
metal: polished titanium, LED-integrated
glass: gradient tint, HUD
interior: white leather, backlit panels
lighting: ambient LED, futuristic
```

**使用方法**:
```
Prompt: "Electric supercar, [Performance Sport Preset], race track background"

自动展开预设并生成完整prompt
```

---

#### 4. **参数化材质控制** (Parametric Material Control)

使用参数化语法精确控制材质属性:

**语法格式**:
```
material_type[property1: value1, property2: value2]
```

**示例**:
```
paint[type: metallic, color: blue, gloss: 0.9, flake_size: medium]
metal[type: aluminum, finish: brushed, direction: horizontal]
glass[tint: 20%, reflection: medium, color: smoke_gray]
carbon_fiber[weave: 2x2_twill, coating: glossy, visibility: high]
```

**完整Prompt示例**:
```
Sports car with paint[type: candy, color: red, base: gold, gloss: 1.0],
carbon_fiber[weave: 2x2_twill, coating: satin] body kit,
metal[type: aluminum, finish: black_anodized] wheels,
glass[tint: 35%, color: charcoal], racing livery
```

---

#### 5. **条件材质切换** (Conditional Material Switching)

根据场景/用途自动切换材质描述:

**场景识别关键词**:
- `studio` → 高光材质 (high gloss, mirror finish)
- `race track` → 性能材质 (matte, carbon fiber)
- `city night` → 反光材质 (glossy, reflective)
- `desert` → 保护涂层 (matte, protective coating)

**自动切换示例**:
```
Input: "SUV, [scene: desert]"
Output: "SUV with matte desert tan paint, protective coating,
        powder-coated bumpers, sandblasted accents,
        medium tint glass, desert environment"

Input: "SUV, [scene: studio]"
Output: "SUV with pearlescent paint, high-gloss finish,
        polished chrome trim, mirror-smooth surface,
        studio lighting"
```

---

#### 6. **分类材质库引用** (Material Library Reference)

建立材质库编码系统:

**车漆库**:
- `P001`: Pearlescent White
- `P002`: Metallic Blue
- `P003`: Candy Apple Red
- `P004`: Matte Black
- `P005`: Chameleon Purple-Blue

**金属库**:
- `M001`: Mirror Chrome
- `M002`: Brushed Aluminum
- `M003`: Black Anodized
- `M004`: Polished Titanium

**玻璃库**:
- `G001`: Clear Glass
- `G002`: 35% Smoke Tint
- `G003`: Mirror Reflective
- `G004`: Gradient Tint

**使用示例**:
```
Prompt: "Luxury sedan [P001, M001, G002]"

展开为:
"Luxury sedan with pearlescent white paint, iridescent shimmer,
high gloss clear coat (P001), mirror chrome trim accents,
polished bright metal (M001), 35% smoke tint glass,
charcoal windows (G002)"
```

---

### 实施建议

1. **建立材质词典文件**: 创建JSON/YAML格式的材质关键词库
   ```json
   {
     "paint": {
       "pearlescent_white": {
         "keywords": ["pearlescent white", "iridescent shimmer", "rainbow shift"],
         "gloss": 0.9,
         "style": "luxury"
       }
     }
   }
   ```

2. **开发prompt生成器**: 编写脚本自动组合基础描述+材质标签

3. **版本控制**: 为不同AI模型(Midjourney/SD/Flux)维护优化版本

4. **测试优化**: 批量测试材质关键词效果，建立最佳实践库

5. **文档化**: 为每个材质预设创建视觉参考图和效果说明

---

## 总结与应用指南

### 关键要点

1. **材质描述 = 基础类型 + 表面处理 + 光泽度 + 特殊效果**
   - 示例: `metallic paint` + `polished` + `high gloss` + `color-shifting`

2. **分层描述提高精确度**
   - Layer 1: 材质类型 (what)
   - Layer 2: 表面特征 (how)
   - Layer 3: 视觉效果 (appearance)

3. **行业术语提升专业性**
   - 使用OEM/PBR/汽车行业标准术语
   - 参考真实品牌材质名称 (Nappa, Alcantara, 2×2 Twill)

4. **针对不同AI模型优化**
   - Midjourney: 视觉描述词 (glossy, iridescent, mirror-like)
   - Stable Diffusion: 技术术语 (PBR, metallic workflow)
   - Flux: 混合使用专业术语+视觉描述

### 快速参考检查清单

创建汽车材质prompt时,确保包含:
- [ ] 车漆类型 (solid/metallic/pearl/candy/matte)
- [ ] 光泽度 (gloss/semi-gloss/satin/matte/flat)
- [ ] 金属装饰 (chrome/brushed/anodized/polished)
- [ ] 玻璃着色 (clear/tint percentage/reflective)
- [ ] 特殊效果 (如适用: chameleon/carbon fiber/gradient)
- [ ] 内饰材质 (如需要: leather/Alcantara/wood/CF)
- [ ] 光照环境 (影响材质表现)

---

**文档版本**: 1.0
**最后更新**: 2025-11-17
**用途**: AI汽车设计生成材质关键词参考

---
