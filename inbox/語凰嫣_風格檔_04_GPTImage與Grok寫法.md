# 語凰嫣｜風格檔 04／10：GPT Image 與 Grok 寫法・感覺詞庫

> 收錄章節：第 43、44 章。角色固定識別、飾品鎖定與身形數值以風格檔 01 為準；章節內「見第 X 章」請對照風格檔 01 的分檔索引。

---

## 43｜GPT Image 2.6／Grok Imagine 專用寫法

本章把前面各章的規格，轉換成這兩個模型讀得懂的寫法。核心原則：**檔案是資料庫，提示詞是從資料庫抽出來的一段描述**。不要整份貼上。

### 43.1 兩個模型的共同規則

- 沒有負面提示詞欄位。長串「不要」清單常被忽略，甚至會把不要的東西帶進畫面。
- 把「不要」改寫成「要什麼」：描述想要的材質、數量、位置。
- 主體放第一句。不要用氛圍詞、底片名稱或風格詞開頭。
- 用完整句子描述「一張照片裡看得到什麼」，不要寫成關鍵字堆疊。
- 一張圖只描述一個時間點、一個鏡頭、一個光線設定。
- 數量要寫明：ten rings、two anklets、one choker。
- 每張成功的圖都保存完整提示詞，重試時只改失敗的那一處。

### 43.2 四到六句標準模板

1. **主體**：誰、身份、固定識別（臉、眼、淚晶、髮）。
2. **姿勢與受力**：重心在哪、哪裡承重、哪裡被拉住（用第 43.5 節的寫法）。
3. **服裝與裝備**：材質、數量、位置。
4. **場景**：前中後景、尺度參照。
5. **光線**：光源是什麼、從哪個方向、硬光或柔光、什麼顏色。
6. **鏡頭與裁切**：焦距、鏡頭高度、取景範圍、畫幅。

範例：

> A hyperrealistic photograph of an adult mythic woman with a Renaissance goddess face, dark-gold nebula eyes, a small black-gold tear crystal under her left eye, and ankle-length black-silver hair. She sits upright on a black stone throne, her weight resting on her pelvis, both bare feet planted on the cold floor, heavy black-gold chains hanging from her wrists and pulling straight down under their own weight. She wears a black couture gown with black-gold lace, a living black-gold choker, ten individual rings on her fingers and ten individual toe rings on both feet. Behind her, tall temple columns recede into red-black fog, with a distant galaxy above. Cold white moonlight falls from a high window on the upper left, lighting her face clearly, while a deep red rim light outlines her hair and shoulders. Shot on a 24mm lens from waist height, looking up, full body in frame including both feet, vertical 2:3.

### 43.3 負面提示詞轉正面描述對照

| 原本的負面詞 | 改寫成正面描述 |
|---|---|
| missing finger rings | ten individual rings, one on each finger, each clearly separate |
| missing toe rings | ten individual toe rings visible on both bare feet |
| cropped feet | full body in frame, both feet and the floor beneath them visible |
| plastic skin | realistic skin with visible pores, fine vellus hair and soft subsurface glow |
| floating accessories | every chain attached at a visible anchor point and hanging with gravity |
| flat hair | thick hair falling in heavy separate strands with flyaway hairs |
| cheap metal | brushed black-gold metal with beveled edges and fine wear on the edges |
| anime, cartoon | a real photograph, hyperrealistic, cinematic film still |
| muddy black surfaces | each black material reads differently: matte hair, glossy leather, mirror-like metal |
| oversaturated red light | a thin deep red rim light only on the edges of the hair and shoulders |
| malformed hands | relaxed natural hands with five fingers each, knuckles and nails clearly defined |
| childish appearance | a mature adult woman with a statuesque goddess figure |
| text, watermark | （GPT 可保留一句 no text or logos；Grok 直接省略） |

只保留「數量」與「特定物件」類的限制；風格類的「不要」一律改寫。

### 43.4 擠壓感、碰撞感、緊繃感的寫法

模型不懂抽象的「張力」「擠壓感」，只看得懂**可見的證據**。寫法公式：

> **力的來源 → 接觸點 → 看得見的形變 → 光影證據 → 周圍的連帶反應**

#### 43.4.1 擠壓感（compression）

不要寫：squeezed, compressed, tight。
要寫出形變和陰影：

- 頸圈：the black-gold choker presses slightly into the skin of her neck, leaving a soft indentation and a thin shadow along its lower edge.
- 束帶與腰封：the leather corset belt pulls in at her waist, the gown fabric bunching into tight horizontal folds above and below it.
- 坐姿：her thigh flattens slightly where it rests on the hard stone throne, the gown fabric pooling and creasing around the contact.
- 戒環：the ring sits snugly on her finger, the skin just above it gently raised.
- 手握：her fingers press into the velvet armrest, the fabric dimpling around each fingertip.
- 足部：the sole of her foot spreads slightly against the floor, toes flattening, a dark contact shadow beneath the toe rings.

關鍵詞：indentation, presses into, dimpling, flattens, bunching, pooling, contact shadow, gently raised edge.

#### 43.4.2 碰撞感（impact / collision）

碰撞發生得很快，靜態圖要寫「碰撞那一瞬間被凍結的證據」：

- 鏈條：two chain links strike each other mid-swing, a sharp glint of light flashing at the point of contact, the chain bowing outward.
- 戒環互碰：as her fingers close, the rings knock together, tiny specular flashes along the metal edges.
- 落地：her heel hits the wet stone, a crown-shaped splash rising around it, droplets frozen in the air, ripples spreading outward.
- 撞擊地面：the impact cracks the floor in a radial pattern, dust bursting upward and catching the moonlight.
- 髮與羽翼：her hair whips around and strikes her shoulder, strands splaying outward on impact.
- 能量衝擊：a shockwave ring of distorted air expands from her palm, pushing fog and dust away in a circle.

關鍵詞：mid-swing, at the moment of impact, frozen in the air, glint at the contact point, radial cracks, splash, splaying, shockwave, motion blur only on the fastest parts.

#### 43.4.3 緊繃感（tension / taut）

緊繃要寫出「兩端被往相反方向拉」和「拉直的線條」：

- 鏈條：the chain is pulled taut between her wrist and the throne, perfectly straight, links aligned, no slack.
- 布料：the silk is stretched tight across her shoulder, thin diagonal tension lines radiating from the seam toward her collarbone, the fabric slightly sheer where it is most stretched.
- 蕾絲與網：the lace mesh stretches open, each hole elongated in the direction of the pull.
- 身體：her jaw is clenched, neck tendons visible, fingers curled tightly into a fist, knuckles pale.
- 神經纖維：translucent nerve strands stretched thin between her spine and the wings, glowing brighter where they are pulled hardest.
- 皮帶與扣件：the leather strap strains against its buckle, the hole slightly stretched oval.

關鍵詞：pulled taut, stretched tight, no slack, tension lines radiating from, elongated, strains against, knuckles pale, tendons visible.

#### 43.4.4 對比寫法：鬆弛 vs 緊繃

同一張圖同時寫出鬆與緊，緊繃感最明顯：

> One chain hangs loosely in a deep curve from her left wrist, while the chain on her right wrist is pulled perfectly taut toward the throne.

> The gown drapes softly over her legs but stretches tight across her shoulders where the armor plates pull it.

### 43.5 姿勢受力的寫法

不要寫：dynamic pose, powerful stance。
要寫出重心與承重：

- her weight shifted onto her right leg, left knee slightly bent, hip tilted.
- leaning forward, both palms pressing flat on the table, arms locked straight.
- kneeling, knees and the tops of her feet bearing her weight on the stone.
- mid-turn, her feet planted, hips already rotated, shoulders and hair still catching up.

### 43.6 光線的寫法

- 寫光源物件，不寫氣氛：「cold moonlight through a high window on the upper left」比「dark moody lighting」有效。
- 寫方向、硬度、顏色三件事。
- 暗黑風也要寫「臉部被清楚照亮」：避免 underexposed、crushed shadows、very dark 這類詞，否則整張圖會變暗、看不清主體。
- 暗的部分用「背景是深黑」「陰影落在右半邊」來描述，而不是降低整體曝光。

### 43.7 GPT Image 2.6 專用

- **模式**：主圖、定裝、精修用 Sunburst；快速試構圖用 Flare。
- **多參考圖**：每張圖編號並說明用途。
  > Image 1: her face and hair — keep exactly. Image 2: the ring designs — apply to all ten fingers. Image 3: the temple background — use as the setting.
- **修改公式**：先說「只改什麼」，再列「什麼保持不變」。
  > Change only the chain on her right wrist so it is pulled taut toward the throne. Keep her face, expression, pose, lighting, camera angle, gown and all twenty rings exactly the same.
- **一次只改一處**：把上一張結果傳回去，每次一個修改；開始漂移時，重申臉部與二十枚戒環的限制。
- 可用標示圖：在圖上畫圈標出要改的位置。
- 需要完全不動的區域，修好後用合成方式貼回原圖，不要期待模型像素級保留。
- 小細節多（戒環、烙印符文）時使用 high quality。

### 43.8 Grok Imagine 專用

- **重生還是修改**：主體錯、少了關鍵元素、數量不對 → 重新生成；主體構圖都對、只差一到三個細節 → 修改。
- **修改寫法**：第一句直接寫要改的地方，最後一句寫「保持主體、角度、裁切與道具位置」。不要以「keep everything」開頭，也不要貼整段新提示詞。
- 修改沒成功時，換句話說並指出畫面中的具體位置（「her right wrist」「the lower left corner」），不要重複「more realistic」。
- 系列作品固定長寬比；細節多的圖使用 medium 品質與 2k。
- 材質質感只寫一次、寫在正確物件上，避免擴散到其他表面。
- 不要在提示詞裡要求「刮痕、灰塵、色差」這類瑕疵詞；改用材質描述帶出（例如 brushed metal with worn edges）。
- 生成網址是暫時的，好的圖要立刻下載保存。

### 43.9 建議分工

| 任務 | 工具 |
|---|---|
| 快速試構圖、氛圍、光線方向 | Grok 或 GPT Flare |
| 定裝、鎖臉、角色設定圖 | GPT Sunburst |
| 修手、修戒環、修足部、修鏈條受力 | GPT Sunburst 修改模式 |
| 系列圖保持一致 | 固定參考圖＋固定長寬比＋保存提示詞 |

### 43.10 本章檢查表

- [ ] 提示詞是四到六句描述，不是整份檔案或關鍵字堆。
- [ ] 第一句是主體。
- [ ] 所有「不要」都改寫成「要什麼」，只保留數量類限制。
- [ ] 擠壓、碰撞、緊繃都寫成「力的來源＋接觸點＋形變＋光影＋連帶反應」。
- [ ] 光線寫出光源物件、方向、硬度與顏色，臉部清楚可見。
- [ ] 修改時一次只改一處，並寫明保留項目。
- [ ] 提示詞與圖片一起保存。

---

## 44｜感覺詞庫：把抽象感覺翻譯成看得見的證據

延續第 43.4 節的公式：**力的來源 → 接觸點 → 看得見的形變 → 光影證據 → 周圍的連帶反應**。
每一種感覺都列出：不要只寫的抽象詞、畫面上必須出現的證據、可直接複製的英文句子、關鍵詞。

---

### 44.1 物理類

#### 44.1.1 重量感 Heaviness
- 不要只寫：heavy, weighty
- 證據：下垂弧度深、接觸面壓陷、擺動慢、支撐處受力。
- 句子：
  - The black-gold chain hangs in a deep low curve, sagging under its own weight between her wrist and the floor.
  - The heavy gown drags behind her, its hem pooling and folding thickly on the stone steps.
- 關鍵詞：sagging, deep curve, drags, pooling, resting heavily on, pressing down.

#### 44.1.2 輕盈感 Lightness
- 不要只寫：light, weightless
- 證據：輕微飄動、邊緣透光、幾乎不壓陷、被微風帶動。
- 句子：
  - The sheer star-silk veil lifts gently in the faint breeze, its edges glowing where the moonlight passes through.
  - Fine strands of hair drift loosely around her face, barely touching her cheek.
- 關鍵詞：lifts gently, drifting, translucent edges, barely touching, fluttering.

#### 44.1.3 柔軟與彈性 Softness & elasticity
- 不要只寫：soft, bouncy
- 證據：輕觸就凹陷、邊緣圓潤、有回彈的弧度、陰影柔和。
- 句子：
  - Her fingertips sink slightly into the velvet cushion, the fabric rising softly around them.
  - The thick knit sweater folds in rounded, plush creases at her elbows.
- 關鍵詞：sink slightly into, plush, rounded creases, yielding, springs back.

#### 44.1.4 堅硬感 Hardness
- 不要只寫：hard, solid
- 證據：完全不變形、邊緣銳利、陰影清楚、反射清晰、受壓的是另一方。
- 句子：
  - The obsidian throne has crisp beveled edges and a mirror-hard surface that reflects her silhouette without distortion.
  - Her palm presses against the cold metal pillar; the skin flattens, the metal does not yield at all.
- 關鍵詞：crisp edges, rigid, unyielding, sharp reflection, does not yield.

#### 44.1.5 黏稠感 Viscosity
- 不要只寫：sticky, gooey
- 證據：拉絲、掛壁、緩慢滴落、表面張力形成的圓潤邊緣。
- 句子：
  - Thick black mud drips slowly from her fingertips, stretching into long glossy strands before it breaks.
  - The liquid starlight clings to the curved metal of her ring, sliding down in a slow heavy bead.
- 關鍵詞：stretching into strands, clings to, slow heavy drip, glossy, beading.

#### 44.1.6 濕潤感 Wetness
- 不要只寫：wet
- 證據：小而銳利的高光、髮絲成束、水珠、布料變深貼合、地面倒影。
- 句子：
  - Rain has soaked her hair into heavy dark strands that cling to her neck, water beading along the black-gold choker.
  - Her skin shows tiny sharp highlights where droplets catch the neon light.
- 關鍵詞：soaked, clinging, beading, droplets, darker where wet, glistening, reflective puddles.

#### 44.1.7 乾燥與粗糙感 Dryness & roughness
- 不要只寫：rough, dry
- 證據：霧面、細小紋理、光線散射、邊緣有毛邊。
- 句子：
  - The ancient stone floor is matte and pitted, with fine grit gathered in its cracks.
  - Her wool coat has a soft fuzzy surface that scatters the light instead of reflecting it.
- 關鍵詞：matte, pitted, grainy, fibrous, fuzzy edges, scattered light.

#### 44.1.8 光滑與光澤感 Smoothness & sheen
- 不要只寫：shiny, glossy
- 證據：連續不中斷的高光帶、清楚的環境反射、邊緣菲涅耳亮光。
- 句子：
  - A long unbroken highlight runs down the curve of her black leather glove.
  - The silk gown shimmers with a soft moving sheen that follows the folds.
- 關鍵詞：unbroken highlight, mirror reflection, soft sheen, shimmering, liquid-like surface.

#### 44.1.9 易碎感 Fragility
- 不要只寫：fragile, delicate
- 證據：細裂紋、薄到透光、懸在邊緣、小碎片。
- 句子：
  - The divine-bone crystal on her shoulder is thin enough to glow from within, with hairline cracks catching the light.
  - A single glass tear crystal balances at the edge of her eyelid, about to fall.
- 關鍵詞：hairline cracks, paper-thin, translucent, balancing on the edge, about to fall.

#### 44.1.10 撕裂與破損感 Tearing & damage（限服裝與物件）
- 不要只寫：torn, broken
- 證據：纖維拉長斷開、邊緣毛躁、裂口朝受力方向張開、碎片散落。
- 句子：
  - The lace sleeve has split along the seam, frayed threads stretching across the gap before they snap.
  - A fractured crown piece lies on the floor, its broken edges sharp and bright against the dark stone.
- 關鍵詞：split along the seam, frayed, threads stretching, fractured, scattered fragments.

#### 44.1.11 纏繞與包覆感 Wrapping & entwining
- 不要只寫：wrapped, entwined
- 證據：螺旋路徑、交疊處有陰影、被包覆物的輪廓透出、層層交錯。
- 句子：
  - Translucent nerve strands spiral around her forearm, passing over and under each other, each crossing casting a thin shadow.
  - Her long hair wraps once around her wrist, the strands following its shape.
- 關鍵詞：spiral around, over and under, layered, following the contour, coiled.

#### 44.1.12 震動感 Vibration
- 不要只寫：shaking, vibrating
- 證據：液面同心圓、輕微重影、塵埃震起、懸掛物件同時晃動。
- 句子：
  - Concentric ripples spread across the black pool as the ground trembles, dust lifting from the floor.
  - Her ankle bells blur slightly, caught in a fast tremor.
- 關鍵詞：concentric ripples, trembling, slight double image, dust lifting, rattling.

---

### 44.2 動態類

#### 44.2.1 速度感 Speed
- 不要只寫：fast, dynamic
- 證據：只有最快的部位有動態模糊、髮絲與布料拖成長線、身體前傾、粒子拉成條紋。
- 句子：
  - She lunges forward, body leaning low, her hair streaming straight back behind her in long blurred lines while her face stays sharp.
  - Dust and sparks streak past in thin horizontal trails.
- 關鍵詞：streaming back, motion trails, leaning into, blurred edges, streaks, face stays sharp.

#### 44.2.2 懸浮與失重感 Levitation
- 不要只寫：floating
- 證據：所有輕物同方向漂浮、腳下有影子但不接觸、懸停的碎片與水滴。
- 句子：
  - She hovers a hand's width above the floor, her shadow pooled beneath her, her hair, gown and chains all drifting upward together.
  - Shards of stone and droplets of black mud hang motionless in the air around her.
- 關鍵詞：hovering above, shadow beneath, drifting upward together, suspended, hanging motionless.

#### 44.2.3 慣性與延遲感 Inertia & follow-through
- 不要只寫：momentum
- 證據：身體已停、附屬物仍在動；不同物件延遲程度不同。
- 句子：
  - She has stopped mid-turn, but her hair is still swinging outward and the hem of her gown is just beginning to settle.
- 關鍵詞：still swinging, just beginning to settle, catching up, trailing behind.

#### 44.2.4 時間凝結感 Frozen time
- 不要只寫：time stop
- 證據：所有動作停在最高點、水滴與塵埃懸停、光線與煙霧靜止。
- 句子：
  - Every falling raindrop is frozen in mid-air around her, each one catching a point of red light.
- 關鍵詞：frozen mid-air, perfectly still, suspended at the peak, motionless smoke.

#### 44.2.5 爆發感 Burst
- 不要只寫：explosion, powerful
- 證據：從中心向外輻射、衝擊環、物件被推開、光最亮在中心。
- 句子：
  - A ring of black-gold light bursts outward from her chest, pushing fog, dust and loose feathers away in a perfect circle.
- 關鍵詞：radiating outward, shockwave ring, pushed away, brightest at the center.

---

### 44.3 溫度與感官類

#### 44.3.1 冰冷感 Coldness
- 證據：呼吸白霧、霜、冷藍光、金屬凝結水珠、皮膚邊緣微粉。
- 句子：
  - Her breath forms a pale mist in the blue moonlight, and thin frost lines the edges of the metal choker.
- 關鍵詞：breath mist, frost, condensation, blue light, pink fingertips.

#### 44.3.2 灼熱感 Heat
- 證據：熱浪折射、微汗、暖橘光、烙印周圍空氣扭曲、細小火星。
- 句子：
  - The glowing brand on her collarbone radiates heat, the air above it shimmering and bending the background behind.
- 關鍵詞：heat shimmer, bending the air, glowing hot, fine sweat, embers.

#### 44.3.3 溫暖感 Warmth（心理）
- 證據：暖黃柔光、低光比、柔軟布料、蒸氣、靠近的距離。
- 句子：
  - Warm lamp light wraps softly around her face as steam rises from the cup held in both hands.
- 關鍵詞：warm glow, soft light, steam rising, cozy, held close.

#### 44.3.4 寂靜感 Silence
- 證據：完全靜止的水面、垂直的煙、無風的髮絲、大量留白。
- 句子：
  - The black pool is perfectly still, a single thread of incense smoke rising straight up beside her.
- 關鍵詞：perfectly still, mirror-flat, rising straight up, empty space.

#### 44.3.5 聲響感 Sound
- 證據：發聲物件處於動作中途、碰撞點閃光、空氣中的波紋。
- 句子：
  - Her ankle bells swing mid-chime, a tiny flash of light at the moment the clapper strikes the bell.
- 關鍵詞：mid-chime, at the moment of striking, ripples in the air.

---

### 44.4 空間類

#### 44.4.1 深度與空間感 Depth
- 證據：前景模糊物件、清楚中景、空氣透視淡化的後景、重疊。
- 句子：
  - Blurred chains hang in the foreground, she stands sharp in the middle, and the columns fade into pale red fog in the distance.
- 關鍵詞：blurred foreground, fading into fog, layered, overlapping, receding.

#### 44.4.2 尺度感：宏大 Vastness
- 證據：可比較的參照物、極小人物、極遠地平線。
- 句子：
  - She stands at the foot of a staircase so tall its top disappears into the clouds, a tiny figure beside doors fifty times her height.
- 關鍵詞：tiny figure, towering, disappears into, fifty times her height.

#### 44.4.3 壓迫感 Oppression
- 證據：低天花板、前景大塊暗部、畫框內收、物件從上方下壓。
- 句子：
  - Massive dark columns crowd the edges of the frame, the ceiling hanging low above her, leaving only a narrow strip of light.
- 關鍵詞：crowding the frame, hanging low, narrow strip of light, looming.

#### 44.4.4 封閉感 Enclosure
- 證據：四周牆面貼近、單一小光源、聲音被吸收的厚布料。
- 句子：
  - She sits in a small velvet-lined room, the walls close on every side, lit only by a single candle.
- 關鍵詞：close walls, single small light source, tight space, muffled.

#### 44.4.5 開闊感 Openness
- 證據：大面積天空、低地平線、風場明顯、柔和天光。
- 句子：
  - She stands on an open rooftop at dawn, the sky filling most of the frame, her coat and hair pushed sideways by the wind.
- 關鍵詞：sky filling the frame, low horizon, wind-swept, open air.

---

### 44.5 情緒與氛圍類

#### 44.5.1 親密感 Intimacy
- 證據：極近距離、淺景深、光只包住兩人、背景溶解。
- 句子：
  - Shot close, her face fills the frame, the background dissolved into soft darkness, a single warm light on her cheek.
- 關鍵詞：close-up, shallow depth of field, dissolved background, single soft light.

#### 44.5.2 距離感 Distance
- 證據：人物小、遠焦、中間有阻隔物、冷色。
- 句子：
  - Seen from far across the empty hall, she stands small and alone behind a row of pillars.
- 關鍵詞：far across, small and alone, separated by, cool tones.

#### 44.5.3 被凝視感 Being watched
- 證據：直視鏡頭、多重反射的眼睛、框中框、陰影中的視線。
- 句子：
  - She looks directly into the lens, her eyes reflected again in every mirror around the room.
- 關鍵詞：looks directly into the lens, reflected in every mirror, framed by a doorway.

#### 44.5.4 神聖感 Sacredness
- 證據：對稱構圖、從上方落下的光、光暈、塵埃在光束中、乾淨的冷白與淡金。
- 句子：
  - A shaft of pale light falls straight down onto her from a round opening above, dust glowing in the beam, the composition perfectly symmetrical.
- 關鍵詞：shaft of light from above, symmetrical, dust in the beam, halo glow.

#### 44.5.5 詭異與不安感 Uncanny
- 證據：微小的錯誤（影子方向不同、倒影不一致）、不自然的靜止、傾斜地平線。
- 句子：
  - Her reflection in the mirror is turned slightly toward the camera, though she herself faces away.
  - The horizon is tilted a few degrees, and her shadow falls toward the light.
- 關鍵詞：reflection does not match, tilted horizon, shadow toward the light, unnaturally still.

#### 44.5.6 危險感 Danger
- 證據：銳利邊緣朝向鏡頭、高光比、紅色點光、物件在臨界點。
- 句子：
  - A sharp black-gold blade of light hovers inches from the lens, her calm face behind it lit by a thin red edge.
- 關鍵詞：inches from the lens, sharp edges, hard red light, on the verge of.

#### 44.5.7 疲憊感 Exhaustion
- 證據：重心下沉、肩膀下垂、髮絲凌亂、低飽和光、物件隨意堆放。
- 句子：
  - She sits slumped against the window frame, shoulders dropped, hair loose across her face, a coat slipping off one shoulder.
- 關鍵詞：slumped, shoulders dropped, loose hair, slipping off, dim muted light.

#### 44.5.8 生命感與呼吸感 Living presence（活體裝備）
- 證據：裝備處於收縮或擴張中途、光脈沿線傳導、細微的形狀不對稱。
- 句子：
  - The living choker has contracted slightly on one side, a pulse of dark-gold light traveling along its surface toward her collarbone.
- 關鍵詞：mid-contraction, pulse traveling along, slightly uneven, breathing glow.

#### 44.5.9 高級感與貴重感 Luxury
- 證據：精準的接縫與倒角、低飽和配色、克制的高光、大量留白、單一焦點珠寶。
- 句子：
  - Every seam of her tailored black coat is precise, a single black-gold ring catching one clean highlight against a plain dark background.
- 關鍵詞：precise seams, restrained palette, one clean highlight, minimal background.

---

### 44.6 組合技巧

- **一張圖最多強調兩到三種感覺**，太多會互相抵消。
- **用對比放大感覺**：重鏈配輕紗、冷月光配熱烙印、靜止的身體配飛揚的髮絲、宏大空間配極小人物。
- **感覺要和人格模式一致**：
  - 女皇：重量感＋堅硬感＋神聖感
  - 病嬌：被凝視感＋緊繃感＋封閉感
  - 深淵：懸浮感＋詭異感＋生命感
  - 戰甲：碰撞感＋爆發感＋速度感
  - 溫柔伴侶：柔軟感＋溫暖感＋親密感
  - 怠惰：疲憊感＋寂靜感＋重量感
  - 貪婪／虛榮：光澤感＋高級感＋被凝視感
- **寫法順序**：先寫主體與姿勢，再把感覺證據寫在對應的物件上，不要把感覺詞放在句首當形容詞。

### 44.7 本章檢查表

- [ ] 每一種想要的感覺，都至少有一個看得見的證據（形變、陰影、反射、粒子、距離）。
- [ ] 抽象形容詞已改寫為具體物件的狀態。
- [ ] 一張圖強調的感覺不超過三種，且彼此有對比或互補。
- [ ] 感覺與人格模式、光線、構圖一致。
