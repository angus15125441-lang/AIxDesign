# 汽车照明场景调研 / Automotive Lighting Scenes Research

> 本文档汇总汽车摄影/渲染中的照明场景设计方案

## 项目概况

本调研项目整理了 **17个完整的汽车照明场景模板**，涵盖经典展示、自然环境、城市氛围三大类别，每个场景提供详细的光照参数和可直接使用的 Prompt 模板。

### 文档结构

- [lighting-theory-summary.md](./lighting-theory-summary.md) - 照明理论基础（5种布光方案、10种光源类型、色温情绪对应表）
- [scene-prompt-templates.md](./scene-prompt-templates.md) - 场景模板库（17个完整场景）

---

## 场景速查表

| 编号 | 场景名称 | 英文名称 | 主要情绪 | 适用车型 | 复杂度 | 类别 |
|-----|---------|---------|---------|---------|-------|------|
| 1.1 | 白色展厅 | White Studio | 简洁专业 | 全部车型 | 低 | 经典展示 |
| 1.2 | 旋转台展示 | Turntable Showcase | 现代科技 | 轿车/SUV/电动车 | 低 | 经典展示 |
| 1.3 | 暗调工作室 | Dark Studio | 神秘高级 | 豪华/跑车/性能车 | 中 | 经典展示 |
| 1.4 | 黑色背景工作室 | Black Background Studio | 极致简约 | 跑车/豪华/概念车 | 中 | 经典展示 |
| 1.5 | 极简灰色展厅 | Minimalist Gray Studio | 中性平衡 | 全部车型 | 低 | 经典展示 |
| 2.1 | 沙漠日落 | Desert Sunset | 史诗壮阔 | SUV/越野/皮卡 | 中 | 自然环境 |
| 2.2 | 海岸公路 | Coastal Highway | 自由驰骋 | 轿车/跑车/旅行车 | 中 | 自然环境 |
| 2.3 | 山区雾景 | Mountain Fog | 神秘静谧 | SUV/越野/豪华 | 高 | 自然环境 |
| 2.4 | 森林晨光 | Forest Morning Light | 清新自然 | SUV/电动车/家用车 | 中 | 自然环境 |
| 2.5 | 雪地山景 | Snowy Mountain | 纯净极致 | SUV/越野/性能车 | 高 | 自然环境 |
| 2.6 | 草原黄昏 | Prairie Twilight | 辽阔自由 | 轿车/旅行车/SUV | 中 | 自然环境 |
| 3.1 | 城市雨夜霓虹 | Urban Rain Night | 赛博朋克 | 跑车/豪华/性能车 | 高 | 城市氛围 |
| 3.2 | 摩天楼顶黄昏 | Skyscraper Rooftop | 高端都市 | 豪华/高端SUV/GT | 中 | 城市氛围 |
| 3.3 | 地下车库 | Underground Parking | 工业冷峻 | 跑车/性能/都市SUV | 低 | 城市氛围 |
| 3.4 | 都市街景路口 | Urban Intersection | 都市繁华 | 轿车/都市SUV/电动车 | 中 | 城市氛围 |
| 3.5 | 现代建筑立面 | Architecture Facade | 现代设计 | 豪华/电动/概念车 | 中 | 城市氛围 |
| 3.6 | 隧道光轨 | Tunnel Light Trails | 速度激情 | 跑车/性能/运动车 | 高 | 城市氛围 |

### 按复杂度筛选

- **低复杂度（新手友好）**：1.1, 1.2, 1.5, 3.3
- **中等复杂度**：1.3, 1.4, 2.1, 2.2, 2.4, 2.6, 3.2, 3.4, 3.5
- **高复杂度（进阶）**：2.3, 2.5, 3.1, 3.6

---

## 光照参数速查

### 色温范围参考

| 场景类型 | 色温范围 | 主要用途 | 情绪特征 |
|---------|---------|---------|---------|
| **超暖调** | 1800-2500K | 复古、烛光、老街灯 | 怀旧温馨 |
| **暖调** | 2500-3500K | 日出日落、黄金时刻 | 温暖浪漫 |
| **中性偏暖** | 3500-4500K | 室内灯光、霓虹暖色 | 自然舒适 |
| **中性** | 4500-5500K | 日光、闪光灯、展厅 | 真实专业 |
| **中性偏冷** | 5500-6500K | 日光、LED灯、车灯 | 清爽现代 |
| **冷调** | 6500-8000K | 雪景、阴天、蓝调 | 科技冷峻 |
| **超冷调** | 8000-12000K+ | 蓝调时刻、霓虹蓝 | 神秘梦幻 |

### 对比度设定

- **低对比度**（柔和）：展厅展示、雾景、森林、草原 → 适合展现细节和色彩
- **中对比度**（平衡）：日落、海岸、城市街景 → 最常用，视觉舒适
- **高对比度**（戏剧性）：暗调工作室、雨夜霓虹、隧道、雪景 → 视觉冲击强

### 光源方向速查

| 光源位置 | 效果 | 适用场景 | 注意事项 |
|---------|------|---------|---------|
| **前侧方45°** | 标准三点光主光 | 展厅、产品摄影 | 最安全的选择 |
| **侧光90°** | 强调线条和曲面 | 黑背景、暗调 | 需要补光避免死黑 |
| **逆光/背光** | 勾勒轮廓、剪影 | 日落、黄昏 | 容易过曝，需控制曝光 |
| **顶光** | 蝴蝶光、均匀照明 | 灰色展厅、旋转台 | 需地面反光补充 |
| **底光** | 环境反射补光 | 雪地、沙漠、水面 | 自然场景常见 |

### 常用术语中英对照（精选）

| 中文 | 英文 | 使用场景 |
|-----|------|---------|
| 黄金时刻 | Golden Hour | 日出日落前后30-60分钟 |
| 蓝调时刻 | Blue Hour | 日落后20-40分钟 |
| 三点布光 | Three-Point Lighting | 经典工作室布光 |
| 伦勃朗光 | Rembrandt Lighting | 暗调戏剧性布光 |
| 柔光箱 | Softbox | 工作室大面积柔和光源 |
| 轮廓光 | Rim Light | 边缘勾勒 |
| 长曝光 | Long Exposure | 光轨、动态效果 |
| 高光 | Highlights | 最亮区域 |
| 色温 | Color Temperature | 以K（开尔文）为单位 |
| 景深 | Depth of Field | f值控制 |

---

## 使用建议

### 按车型推荐场景组合

#### 豪华轿车（如：奔驰S级、宝马7系、奥迪A8）
**推荐场景**：
1. **暗调工作室** (1.3) - 展现高级感和雕塑质感
2. **摩天楼顶黄昏** (3.2) - 成功人士视角，都市奢华
3. **现代建筑立面** (3.5) - 对称美学，商务气质

**Prompt关键词**：luxury, sophisticated, executive, premium quality, elegant

#### 性能跑车（如：保时捷911、法拉利、兰博基尼）
**推荐场景**：
1. **黑色背景工作室** (1.4) - 线条美学，视觉冲击
2. **城市雨夜霓虹** (3.1) - 动感前卫，赛博美学
3. **隧道光轨** (3.6) - 速度与激情

**Prompt关键词**：dynamic, powerful, aggressive, high-performance, sporty

#### SUV/越野车（如：路虎卫士、Jeep牧马人、丰田陆巡）
**推荐场景**：
1. **沙漠日落** (2.1) - 冒险精神，越野能力
2. **山区雾景** (2.3) - 探索未知，全地形
3. **雪地山景** (2.5) - 极限挑战，四驱实力

**Prompt关键词**：adventure, rugged, off-road, exploration, capability

#### 电动车/概念车（如：特斯拉、蔚来、概念车型）
**推荐场景**：
1. **极简灰色展厅** (1.5) - 科技感，未来美学
2. **现代建筑立面** (3.5) - 前沿设计，创新
3. **森林晨光** (2.4) - 环保理念，清新自然

**Prompt关键词**：futuristic, innovative, eco-friendly, technology, sustainable

#### 家用轿车/旅行车
**推荐场景**：
1. **白色展厅** (1.1) - 产品展示，清晰专业
2. **海岸公路** (2.2) - 家庭旅行，自由惬意
3. **都市街景路口** (3.4) - 日常生活，实用性

**Prompt关键词**：practical, family-friendly, comfortable, everyday, reliable

### 新手友好场景 Top 3

| 排名 | 场景 | 理由 | 难度要点 |
|-----|------|------|---------|
| 1 | 白色展厅 (1.1) | 光线均匀，容易控制，适合所有车型 | 控制好主辅光比例即可 |
| 2 | 极简灰色展厅 (1.5) | 中性背景，色彩准确，对称布光 | 蝴蝶光位置容易掌握 |
| 3 | 地下车库 (3.3) | 封闭环境，灯光可控，电影感强 | 注意冷色调统一 |

### 出效果最快场景 Top 3

| 排名 | 场景 | 效果特点 | 关键成功因素 |
|-----|------|---------|-------------|
| 1 | 城市雨夜霓虹 (3.1) | 赛博朋克风格，视觉冲击强 | 湿润地面反射是关键 |
| 2 | 黑色背景工作室 (1.4) | 极简高级，线条突出 | 轮廓光要足够强 |
| 3 | 沙漠日落 (2.1) | 史诗感，色彩冲击 | 把握黄金时刻色温对比 |

### 场景组合策略

#### 产品展示套装（适合官网、宣传册）
1. 白色展厅 (1.1) - 正面标准照
2. 极简灰色展厅 (1.5) - 侧面3/4视角
3. 旋转台展示 (1.2) - 多角度展示

#### 情感营销套装（适合广告、社交媒体）
1. 沙漠日落 (2.1) - 冒险主题
2. 海岸公路 (2.2) - 自由主题
3. 摩天楼顶黄昏 (3.2) - 成功主题

#### 电影级套装（适合品牌大片、视频）
1. 暗调工作室 (1.3) - 开场氛围镜头
2. 城市雨夜霓虹 (3.1) - 动作场景
3. 隧道光轨 (3.6) - 速度镜头

---

## 测试集：运动轿车（Sport Sedan）5场景完整方案

以下提供一套完整的测试方案，针对**运动轿车**（如：宝马M3、奥迪RS5、奔驰AMG C63）的5个不同场景，可直接复制使用。

### 场景1：黑色背景工作室（展现线条）

**预期效果**：极简高级，突出车身线条和运动姿态

**完整Prompt**：
```
A sleek BMW M3 sport sedan floating on pure black background, dramatic strip softbox lighting (4×0.5m) creating linear highlights along muscular body lines, side lighting emphasizing aggressive character lines and sculpted surfaces, low-angle front fill light (5500K) illuminating iconic kidney grille and M badge, strong rim light (6000K, 70% intensity) from rear quarter separating car from black void, high-end minimalist automotive photography, precise lighting control creating strong visual impact, neutral to cool color temperature (5000-6000K), professional studio strobe setup, perfect isolation on black, automotive fine art photography, f/8, sharp focus throughout
```

---

### 场景2：城市雨夜霓虹（赛博朋克风格）

**预期效果**：动感前卫，高饱和度色彩反射

**完整Prompt**：
```
Audi RS5 sport sedan on wet urban street at night, vibrant neon lights (red 2800K, electric blue 12000K, purple and green mixed) reflecting on rain-soaked pavement creating perfect mirror effect, cyberpunk atmosphere with high color saturation, warm orange street lamps (2500K) providing ambient glow in background, bokeh light effects from distant city lights, cinematic Blade Runner aesthetic, mysterious and futuristic mood, strong color contrast between warm and cool tones, urban nightlife energy, water droplets on car surface catching neon reflections, reflections doubling all light sources, moody and aggressive atmosphere, f/2.8 for bokeh, long exposure 1-2 seconds
```

---

### 场景3：摩天楼顶黄昏（都市成功感）

**预期效果**：高端奢华，冷暖色温对比

**完整Prompt**：
```
Mercedes-AMG C63 sport sedan on skyscraper rooftop parking at sunset, dramatic city skyline in background with buildings starting to light up, golden hour sun (2500-3500K) creating warm sidelight from horizon against cool deep blue twilight sky (7000-8000K), glass building reflections adding urban complexity and layered lighting, sense of achievement and luxury lifestyle, elevated perspective overlooking metropolis, cinematic urban landscape photography, cool-warm color contrast creating depth, modern and sophisticated atmosphere, slight wind effect, high-end lifestyle photography, f/5.6, balanced exposure, professional automotive commercial style
```

---

### 场景4：海岸公路（自由驰骋）

**预期效果**：浪漫旅程，公路电影质感

**完整Prompt**：
```
BMW M3 sport sedan on winding coastal highway during blue hour, dramatic cliffside road with Pacific Ocean on one side, fading golden sunset (3000K) on horizon transitioning to deep blue-purple twilight sky (9000K), ocean surface reflecting gradient sky colors creating shimmering natural light, cinematic road trip atmosphere, sense of freedom and adventure, long exposure capturing slight motion in clouds, balanced exposure between warm horizon glow and cool twilight dome, epic coastal landscape, car positioned on curve showing dynamic stance, f/11 for depth, golden ratio composition, automotive travel photography
```

---

### 场景5：隧道光轨（速度与性能）

**预期效果**：动感张力，速度可视化

**完整Prompt**：
```
Audi RS5 sport sedan in urban tunnel with strong perspective vanishing point, linear ceiling lights (4000-5000K) creating powerful leading lines toward infinity, long exposure light trails from other vehicles (red taillights 2800K trailing behind, white headlights 5500K approaching from opposite direction), sense of speed and motion frozen in time, tunnel wall ceramic tile reflections with slight orange-yellow ambient tone, dynamic and energetic atmosphere, cinematic motion photography capturing velocity, futuristic transit aesthetic, streaking lights emphasizing movement and performance, thrilling and fast-paced mood, RS5 sharp in focus while background shows motion, f/8, 4-6 second exposure, professional automotive action photography
```

---

### 测试集使用说明

1. **替换车型**：将提示词中的车型名称（BMW M3、Audi RS5等）替换为你需要的具体车型
2. **调整参数**：
   - 色温可根据需求微调±500K
   - 光圈值可根据景深需求调整（f/2.8浅景深，f/11深景深）
   - 曝光时长根据动态效果需求调整
3. **预期差异**：
   - 场景1：最简洁，突出产品本身
   - 场景2：最炫酷，年轻市场
   - 场景3：最高端，商务精英
   - 场景4：最浪漫，情感共鸣
   - 场景5：最动感，性能展示

---

## 快速参考卡片

### 选择场景的3个关键问题

1. **目标受众是谁？**
   - 商务人士 → 摩天楼顶、建筑立面、暗调工作室
   - 年轻群体 → 雨夜霓虹、隧道光轨、地下车库
   - 家庭用户 → 白色展厅、森林晨光、海岸公路
   - 冒险者 → 沙漠日落、山区雾景、雪地山景

2. **想传达什么情绪？**
   - 专业可靠 → 展厅系列 (1.1, 1.2, 1.5)
   - 激情动感 → 城市夜景系列 (3.1, 3.6)
   - 自由探索 → 自然风光系列 (2.1, 2.2, 2.6)
   - 神秘高级 → 暗调系列 (1.3, 1.4, 2.3)

3. **制作难度要求？**
   - 新手/快速 → 低复杂度场景
   - 进阶/精品 → 中高复杂度场景
   - 追求极致 → 雨夜、雾景、长曝光场景

### 色温速记口诀

- **2000-3000K**：日落火，暖如橙
- **4000-5000K**：正午光，自然白
- **6000-8000K**：雪地冷，科技蓝
- **对比用光**：冷主暖辅（或反之），电影感强

---

## 项目总结

### 完成内容清单

✅ **17个完整场景模板**
- 5个经典展示场景
- 6个自然环境场景
- 6个城市氛围场景

✅ **理论基础文档**
- 5种基础布光方案
- 10种光源类型详解
- 色温情绪对应表

✅ **实用工具**
- 场景速查表（按情绪、车型、复杂度分类）
- 光照参数速查（色温、对比度、光源方向）
- 场景-车型匹配指南
- 5场景测试集（运动轿车）

### 使用流程建议

1. **确定需求** → 查看"按车型推荐场景组合"
2. **选择场景** → 参考"场景速查表"和复杂度
3. **查阅理论** → 阅读 [lighting-theory-summary.md](./lighting-theory-summary.md)
4. **获取Prompt** → 在 [scene-prompt-templates.md](./scene-prompt-templates.md) 找到完整模板
5. **测试调整** → 使用"测试集"作为参考，微调参数

### 后续扩展方向

- 添加特殊场景（赛博朋克、科幻、历史主题等）
- 补充不同天气条件（暴雨、雪天、大雾、沙尘暴）
- 增加动态场景（漂移、跳跃、行驶中）
- 细化不同车型的专属场景（卡车、摩托、老爷车等）

---

**文档维护**：本调研基于经典摄影和电影照明理论整理，适用于AI图像生成、3D渲染、实际摄影等多种应用场景。

*最后更新：2025-11-17*
*场景总数：17个*
*理论条目：15+项*
