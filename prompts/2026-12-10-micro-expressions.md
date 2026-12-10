# Micro-Expression Prompts - 2026-12-10

Six full, sourced prompt entries from X (search window: 2026-12-09T01:25Z to 2026-12-10T01:20Z, after the previous day's collection; the broader 48-hour window was also reviewed). All six come from one X thread by @huangxiaofei9: the main post shows a same-face, same-seed A/B (abstract emotion words vs. concrete micro-actions), and the author's reply (评论区 1 楼) links two rentry pages that hold the full prompt texts — the 《餐桌抓包》 four-shot prompts and the “H3 人物微表情与潜台词演技实战指南” skill with its 实测 A/B 原提示词对照档案. Texts are copied verbatim from those linked pages. Prompts already collected in the 2026-12-09, 2026-12-08, 2026-12-07, 2026-12-06 and 2026-12-05 files are excluded.

Skipped rather than inventing content: @x_sanjin's 微表情视频 post (skin-smoothing vs realism, three versions) links a full reply prompt — three hard-cut shots of 浅笑收成平静 / 嘴唇轻张再合上 / 垂眼再抬眼 — but neither the post nor the reply names the video model, so it is not confirmed as Seedance 2.5 or MiniMax H3. @MANISH1027512's HappyWan 表情测试 shares useful rules (写动作不写情绪词; 每 5 秒给一次视线切换) but not the prompt itself, and it was made with Higgsfield HappyWan + Banana3. @ilovevegas49341's “I Tried Not to Cry on Stage” describes micro-expression control and tear progression but includes no prompt text and no named model. @ou_zhen599 posted three full MiniMax-H3 / Seedance 2.5 prompts in replies (cave-temple candle-snuff confrontation, cyberpunk-alley “Residual Heat”, beach “The Hunt”); each has short micro-expression beats, but the spines are mystery confrontation, invitation and body-movement showcase. @ezekielw637's MiniMax H3 vs Seedance 2.5 vs WAN 3.0 tear comparison has no prompt text. @PixelAigc's pi-H3 1.5 初唐 reference-video prompt is a historical shot-reverse-shot dialogue. @fanju_ai's MiniMax H3 《时间停止》 prompt is a time-freeze gag. HappyWan launch and comparison posts discuss facial acting without sharing a usable Seedance 2.5 or MiniMax H3 micro-expression prompt.

## Prompt 1 — 《餐桌抓包 · 20 秒微表情对手戏》四镜 / 女方亮底牌 → 男方心虚硬顶 → 女方冷漠反杀 → 男方推眼镜圆谎哑火 (MiniMax H3)

- **Source**: [@huangxiaofei9](https://x.com/huangxiaofei9)
- **Model**: MiniMax H3（本地 H3；续写用 MiniMaxH3AddGuide，后期 RTX VSR 3x 超分到 4K）
- **Original post URL**: https://x.com/huangxiaofei9/status/2130488843925393627 （主帖，2026-12-09T02:24:57.000Z）；完整提示词在作者回复 https://x.com/huangxiaofei9/status/2130489081591116236 （2026-12-09T02:25:54.000Z）链接的 https://rentry.co/h3-table-catch-4shots
- **Posted**: 2026-12-09T02:24:57.000Z
- **Note**: 主帖是同脸同种子对照：左面提示词写了「心虚、紧张」，右面只写了眼神躲闪、连眨三下、喉结干咽和推眼镜。作者在链接页总结的做法：删掉「心虚、紧张、愤怒」等抽象情绪词，换成身体藏不住的小动作；用珍珠耳环放木桌的「嗒」声替代容易糊字的手机微信/小票；S03a / S03b 用上一镜末尾 22 帧画面 + 同步原声喂给 MiniMaxH3AddGuide（frame_idx=0）做热续写，锁脸锁声；声音栏写死 Strictly NO background music。下面四镜提示词按原页顺序逐字收录。

**第 1 镜（S01 · 6.58s / 158 帧）：女方亮底牌（交代为啥心虚）**

~~~
integrated_multimodal_description:
At crisp 1.0x real-time human speed (strictly NO slow-motion): A 6.583-second photorealistic 24fps theatrical domestic-drama medium close-up inside a quiet midnight apartment dining room, 16:9 full-bleed widescreen, 85mm cinema prime lens at f/2.0, warm 2900K overhead black-shade pendant lamp key light with moody dark negative fill on the left side of her cheek and dark cluttered kitchen shelving softly blurred behind, authentic Kodak Vision3 500T 35mm film grain. <Picture 1> defines the single 34-year-old East Asian woman: loose dark brown shoulder-length hair with stray wisps, natural unretouched skin pores and faint tired shadows under calm dark eyes, dark olive knit cardigan over soft cream cotton tee. Render one full-bleed live-action shot with one woman only, strictly off-camera gaze toward her partner seated off-camera frame-right, NEVER looking into the camera lens.

Scene baseline: Seated on the left side of a lived-in warm wooden dining table facing right at midnight; white porcelain dinner bowls and chopsticks sit nearby, and the bare wooden tabletop surface is clearly visible in the lower foreground.

00:00.000-00:02.000 (EVIDENCE PLACEMENT): Medium close-up angled down slightly toward the wooden table. Her eyes stay lowered on her fingers as her right hand briskly sets strictly ONE small gleaming gold-and-pearl women's earring down onto the bare wooden tabletop with a crisp metallic clink, slides it three centimeters forward toward frame-right with her fingertip, then immediately pulls her empty right hand back off the table. Strictly ONE earring resting on the wood—NEVER a second earring in her hand.
00:02.000-00:04.200 (COLD CONFRONTATION): Lifting her gaze cleanly off-camera right without raising her chin, her eyebrows stay completely flat and controlled, lips tight with zero shouting or tears. She speaks in a dangerously quiet, steady, flat Mandarin female voice: "我在你副驾缝里捡的。"
00:04.200-00:06.583 (SILENT PRESSURE): She pauses half a beat with one quiet nasal breath, her unblinking dark eyes locked strictly off-camera right as she lowers her pitch even colder to ask: "说吧，你昨晚到底去哪了？" Immediately after the final syllable, she presses her lips firmly shut and holds dead-still silent composure waiting for his answer. Zero melodrama, zero shouting, zero black bars, zero subtitles.

overall_soundscape:
Quiet midnight apartment refrigerator hum and faint wall clock tick; a sharp delicate metallic-pearl clink on bare wood at 00:01.1 followed by a tiny dry scrape as the earring slides across the table; then a calm, razor-cold, low-volume natural Mandarin female voice with a deliberate tense pause: "我在你副驾缝里捡的。……说吧，你昨晚到底去哪了？" Ending in dead tense room tone.
non_diegetic_music:
N/A. Strictly NO background music.
~~~

**第 2 镜（S02 · 5.17s / 124 帧）：男方第一轮心虚硬顶（同种子改 3 句微表情）**

~~~
integrated_multimodal_description:
A 5.167-second photorealistic 24fps theatrical domestic-drama close-up at an apartment dining table at night, 16:9 full-bleed widescreen, 85mm prime lens at f/2.0 with shallow depth of field, warm 2900K overhead pendant key light and dark cluttered kitchen depth behind, fine 35mm film grain. <Picture 1> defines the single 28-year-old East Asian man: thin gunmetal wire-rimmed glasses, natural pores, slightly messy dark hair, unbuttoned navy jacket over wrinkled white shirt and loosened dark tie. Render one full-bleed live-action scene with one man only.

Scene baseline: Seated across a lived-in wooden dining table with a half-full glass of water near his right hand; quiet tense midnight apartment.

00:00.000-00:01.600 (Eye Avoidance & Rapid Blinks): Tight medium close-up. Caught off-guard by an accusation across the table, his eyes refuse to hold direct contact—his pupils flick down-left toward the tabletop while he blinks rapidly three times in one second, lips pressing briefly dry as his Adam's apple visibly bobs down in a tight nervous swallow.
00:01.600-00:03.600 (Hesitation & Micro-Fidget): His right thumb unconsciously rubs the condensation on the water glass rim. He starts speaking in a slightly rushed, dry Mandarin voice ("我昨晚……"), pauses for a tense half-second with a tiny shallow breath and an awkward flick of his eyes back up behind his glasses, then forces a stiff defensive half-smile as he finishes: "一直在加班啊。"
00:03.600-00:05.167 (Lingering Evasion): The instant the lie leaves his mouth, the forced corner smile dies flat and his gaze immediately slides down to the glass again. Natural lived-in restraint, zero exaggerated cartoon guilt, zero black bars, zero subtitles.

overall_soundscape:
Quiet midnight apartment refrigerator hum and subtle distant clock tick; a slight dry throat swallow at 00:01.2, then a slightly rushed, hesitant natural young Mandarin male voice with a genuine half-second pause mid-sentence: "我昨晚……一直在加班啊。"
non_diegetic_music:
N/A. No background music.
~~~

**第 3 镜（S03a · 5.17s / 124 帧）：女方冷漠反杀（22 帧视频+原声热续写自 S01）**

~~~
integrated_multimodal_description:
At crisp 1.0x real-time human speed (strictly NO slow-motion): A 5.167-second photorealistic 24fps theatrical domestic-drama medium close-up seamlessly continuing at the exact same midnight apartment wooden dining table under warm 2900K overhead pendant lamps, 16:9 full-bleed widescreen, 85mm cinema prime lens at f/2.0, authentic Kodak Vision3 500T 35mm film grain. <Picture 1> locks the single 34-year-old East Asian woman: loose dark brown shoulder-length hair, natural skin pores, dark olive knit cardigan over cream cotton tee. Render one full-bleed live-action shot with one woman only, strictly off-camera gaze toward her partner seated off-camera frame-right, NEVER looking into the camera lens.

Scene baseline: Exact continuity at the same warm wooden dining table with the single small gold-and-pearl earring resting on the tabletop in front of her.

00:00.000-00:01.100 (COLD DISBELIEF): Continuing seamlessly from her dead-still silent stare after hearing his flimsy overtime excuse, she gives one crisp, unamused blink and tilts her chin down three degrees in ice-cold disbelief—zero shouting, zero exaggerated frown.
00:01.100-00:03.900 (RAZOR COUNTER-STRIKE): Keeping her head steady and eyes locked strictly off-camera right, she barely parts her lips to cut him off in the exact same dangerously quiet, flat, cold Mandarin female voice: "加班？那副驾里怎么会有女人的耳环？"
00:03.900-00:05.167 (DEAD SILENCE): Immediately after the word "耳环", she seals her lips shut in a tight flat line and holds an unblinking, devastating silent stare off-camera right. Zero shouting, zero melodrama, zero black bars, zero subtitles.

overall_soundscape:
Quiet midnight apartment refrigerator hum and faint distant clock tick; at 00:01.2 the exact same calm, razor-cold, low-volume natural Mandarin female voice interrupts flatly: "加班？那副驾里怎么会有女人的耳环？" Ending in dead tense room tone.
non_diegetic_music:
N/A. Strictly NO background music.
~~~

**第 4 镜（S03b · 8.00s / 192 帧）：男方推眼镜慌乱圆谎 → 越描越黑哑火（22 帧热续写自 S02）**

~~~
integrated_multimodal_description:
At crisp 1.0x real-time human speed (strictly NO slow-motion): An 8.000-second photorealistic 24fps theatrical domestic-drama medium close-up seamlessly continuing at the exact same midnight apartment wooden dining table, 16:9 full-bleed widescreen, 85mm cinema prime lens at f/2.0, identical warm 2900K black-shade overhead pendant lights and dark blurred kitchen shelves behind, authentic Kodak Vision3 500T 35mm film grain. <Picture 1> locks the single 28-year-old East Asian man's exact identity: thin gunmetal wire-rimmed glasses, messy black hair, natural skin pores, unbuttoned dark navy jacket over wrinkled white shirt and loosened dark navy tie. Render one full-bleed live-action shot with one man only, strictly off-camera gaze toward his girlfriend across the table frame-left, NEVER looking into the camera lens.

Scene baseline: Exact visual continuity seated at the warm wooden dining table with white ceramic bowls, stir-fried dish, and his right hand gripping the single half-full glass of clear water on the left side of the table.

00:00.000-00:02.100 (CAUGHT & FLINCH): Continuing seamlessly as his awkward forced smile from the overtime lie completely dies flat, his eyes snap open in a tight rapid double-blink as his girlfriend's question hits him. His Adam's apple bobs down in a dry nervous swallow while his right hand slides the water glass two centimeters closer to himself across the wood.
00:02.100-00:05.800 (DEFENSIVE GLASSES-PUSH & TANGLED EXCUSE): Caught scrambling for a cover story, his left hand briskly reaches up to push the bridge of his wire-rimmed glasses higher on his nose, then drops back to the table. His eyes dart nervously off-camera left and down toward the tabletop as he rushes out an overly fast, stammering, self-contradicting excuse in the exact same young Mandarin male voice, now dry and pitched slightly higher in flustered panic: "哦、哦那个！是部门聚餐顺路送同事……不对，是帮老张带他女朋友……" Mid-sentence his brows knit tightly as he realizes his own excuse makes no sense.
00:05.800-00:08.000 (ABRUPT COLLAPSE INTO GUILTY SILENCE): His voice cuts off abruptly mid-sentence as he runs completely out of lies. His lips part slightly to say another word, then clamp tightly shut into a defeated tense line. He lets out one short, hollow, defeated nasal exhale; his eyes drop completely down to stare motionless at the water glass while his right thumb freezes still against the glass rim. Raw lived-in restraint, zero cartoon panic, zero black bars, zero subtitles.

overall_soundscape:
Quiet midnight apartment refrigerator hum and subtle distant clock tick; a tiny dry glass slide on wood at 00:01.6 and quick dry swallow; at 00:02.2 the exact same young Mandarin male voice rushes out in flustered, stammering panic: "哦、哦那个！是部门聚餐顺路送同事……不对，是帮老张带他女朋友……" Cutting off abruptly at 00:05.9, followed by a quiet hollow defeated nasal exhale at 00:06.7 and dead heavy room silence.
non_diegetic_music:
N/A. Strictly NO background music.
~~~

## Prompt 2 — Skill 招式 1 · 警觉识破（闭嘴绷下巴 ➔ 眼先斜瞥 ➔ 单侧 2mm 冷笑） (MiniMax H3)

- **Source**: [@huangxiaofei9](https://x.com/huangxiaofei9)
- **Model**: MiniMax H3（作者注明 5 组单人对照 + 2 镜压轴对手戏均经过本地 H3 同 Seed 实测核验）
- **Original post URL**: https://x.com/huangxiaofei9/status/2130489081591116236 （作者回复，2026-12-09T02:25:54.000Z，链接 “微表情写词 Skill” → https://rentry.co/h3-micro-expression-skill）；主帖 https://x.com/huangxiaofei9/status/2130488843925393627
- **Posted**: 2026-12-09T02:25:54.000Z
- **Note**: 作者把 A 组翻车词写成 looks down at the note with a shocked and worried expression, her eyes widening in sudden realization...，说它会触发四白眼傻瞪 + 半张嘴均值面具；下面是 B 组实证词。中段的“生理换挡”是：头先不动，眼珠先向画右斜瞥，再慢眨一次、喉结轻咽。

~~~
integrated_multimodal_description:
A 4.750-second photorealistic 24fps theatrical suspense close-up shot, 16:9 full-bleed widescreen, 85mm prime lens at f/2.0 with subtle handheld breathing and fine 35mm film grain. <Picture 1> defines the single 25-year-old East Asian woman: shoulder-length slightly messy dark hair with stray wisps, bare unretouched matte skin with pores and tiny cheek moles, plain white cotton crew-neck T-shirt. Render one full-bleed live-action close-up with one woman only.

Scene baseline: Dusk classroom lit by 45-degree warm amber window side-key from frame-left, casting sculptural Rembrandt shadow across the right side of her face, brow ridge, tear trough, and nasolabial fold against a dark blurred doorway behind her.

00:00.000-00:01.500: Tight chest-up three-quarter close-up. She holds the crumpled white paper note near her collarbone; her lips are pressed firmly shut in a tense flat line with zero open-mouthed surprise, chin tucked slightly down. As her dark pupils scan across the note, her inner eyebrows draw subtly inward and her lower eyelids tighten upward into a sharp, focused squint.

00:01.500-00:02.300: Physiological acting pivot: a faint floorboard creak sounds off-screen to the right. Without moving her head at first, her eyeballs dart sharply sideways toward frame-right; she gives one slow, deliberate blink as her throat subtly swallows and her jaw masseter tightens.

00:02.300-00:04.750: Turning her head 12 degrees toward the shadowy right doorway, she keeps her upper eyelids half-lowered in cold, guarded composure while only the left corner of her mouth curls upward 2 millimeters into a faint, bitter asymmetrical half-smirk. With minimal controlled lip movement, she whispers in a low, steady, hushed Mandarin chest-voice: "果然……" — pausing half a beat with a slight nostril flare — "是你放的。" Her lips seal firmly shut again as her cold side-gaze stays locked on the doorway. Full-bleed widescreen with zero black letterbox bars, subtitles, text, or UI.

overall_soundscape:
Quiet dusk classroom room tone, a faint wooden floorboard creak off-screen right at 00:01.5, a subtle breath catch, and one hushed, low-pitched cold Mandarin whisper with a deliberate pause: "果然……是你放的。" No music.
non_diegetic_music:
N/A. No background music.
~~~

## Prompt 3 — Skill 招式 2 · 委屈硬撑 / 潜台词掩饰（欲言又止咽回 ➔ 皮笑肉不笑 ➔ 垮笑消退） (MiniMax H3)

- **Source**: [@huangxiaofei9](https://x.com/huangxiaofei9)
- **Model**: MiniMax H3（作者注明 5 组单人对照 + 2 镜压轴对手戏均经过本地 H3 同 Seed 实测核验）
- **Original post URL**: https://x.com/huangxiaofei9/status/2130489081591116236 （作者回复，2026-12-09T02:25:54.000Z，链接 “微表情写词 Skill” → https://rentry.co/h3-micro-expression-skill）；主帖 https://x.com/huangxiaofei9/status/2130488843925393627
- **Posted**: 2026-12-09T02:25:54.000Z
- **Note**: 作者的 A 组翻车词是 looks ahead with a sad and worried expression, speaks softly with an upset, troubled face...，说它会变成一寸证件照肉毒脸。B 组用上下半脸反差：嘴角挤出礼貌的半笑，上半脸内眉仍微蹙、眼睛含泪膜不笑。

~~~
integrated_multimodal_description:
A 4.750-second photorealistic 24fps theatrical dramatic close-up shot, 16:9 full-bleed widescreen, 85mm prime lens at f/2.0 with subtle organic handheld breathing and fine 35mm film grain. <Picture 1> defines the single 25-year-old East Asian woman: shoulder-length slightly messy dark hair with stray wisps, bare unretouched skin with pores and tiny cheek moles, plain white cotton crew-neck T-shirt. Render one full-bleed live-action close-up with one woman only.

Scene baseline: Quiet dusk corridor lit by directional cool slate-blue window side-light from frame-left and a faint warm hallway sconce rim on her hair, sculpting clear shadow across her right cheek, eyelids, and philtrum.

00:00.000-00:01.700: Tight chest-up three-quarter close-up facing slightly left toward an off-screen listener. Her inner eyebrows pull faintly upward in restrained vulnerability with a subtle, glistening tear-film sheen along her lower lash line without tears falling. She parts her lips slightly on a quick inhale as if about to confess the truth—then abruptly catches herself, presses her lips tightly shut, drops her gaze downward for half a beat, and visibly swallows the words back.

00:01.700-00:04.750: Subtext masking performance: lifting her eyes back up with a slight 6-degree head tilt, she forces the corners of her mouth upward into a polite, slightly lopsided reassuring half-smile while her upper face betrays her—her inner brows stay faintly knitted and her glistening eyes remain heavy and unsmiling. Speaking softly in natural Mandarin with feigned lightness that falters on a breathy pause: "没事……" — followed by a quiet nasal micro-sigh as her eyelids droop — "就是有点累。" Over the final 0.8 seconds, the forced smile slowly fades from her mouth corners as her gaze drifts down and aside in quiet exhaustion. Full-bleed widescreen with zero black letterbox bars, subtitles, text, or UI.

overall_soundscape:
Quiet corridor room tone, a tiny aborted inhale and subtle swallow at 00:01.1, then one quiet, fragile female Mandarin line with a gentle sighing pause: "没事……就是有点累。" Soft clothes rustle at the end. No music.
non_diegetic_music:
N/A. No background music.
~~~

## Prompt 4 — Skill 招式 3 · 暴怒极度克制（禁咆哮 ➔ 咬肌连跳 ➔ 牙缝低声威胁） (MiniMax H3)

- **Source**: [@huangxiaofei9](https://x.com/huangxiaofei9)
- **Model**: MiniMax H3（作者注明 5 组单人对照 + 2 镜压轴对手戏均经过本地 H3 同 Seed 实测核验）
- **Original post URL**: https://x.com/huangxiaofei9/status/2130489081591116236 （作者回复，2026-12-09T02:25:54.000Z，链接 “微表情写词 Skill” → https://rentry.co/h3-micro-expression-skill）；主帖 https://x.com/huangxiaofei9/status/2130488843925393627
- **Posted**: 2026-12-09T02:25:54.000Z
- **Note**: 作者的 A 组翻车词是 looking extremely furious and angry... shouts angrily: “你再说一遍！”，说它会变成龇牙咧嘴卡通鬼脸。B 组按 ONSET 冻结克制 → APEX 咬肌连跳两次 → OFFSET 牙缝低声“你再说一遍”三段写。

~~~
integrated_multimodal_description:
A 5.167-second photorealistic 24fps theatrical crime-thriller close-up inside a dim interrogation room, 16:9 full-bleed widescreen, 85mm anamorphic prime lens at f/2.0, cold top-down practical tungsten-greenish pool light with heavy black negative fill on his right cheek, fine Kodak 500T 35mm film grain. <Picture 1> defines the single 46-year-old East Asian male executive: sharp angular jawline, faint silver-streaked dark hair, natural unretouched pores, charcoal suit over dark-slate shirt. Render one full-bleed live-action scene with one man only.

Scene baseline: Seated rigidly across a scratched metal interrogation table in a quiet concrete room, single harsh overhead lamp carving deep shadows under his brow ridge.

00:00.000-00:01.800 (ONSET - Frozen Restraint): Dead-still tight close-up. He never opens his mouth or shouts. His head stays locked motionless staring straight into the off-camera interrogator's eyes with zero blinking; his inner eyebrows compress tightly downward (AU04), lower eyelids tense upward (AU07), and his lips press thin and bloodless into a sealed straight line (AU23).
00:01.800-00:03.400 (APEX - Involuntary Physical Evidence): Beneath his taut cheek skin near his ear, his jaw masseter muscle visibly clenches, bulges, and twitches twice in rapid succession as his nostrils flare slightly on a slow, sharp nasal inhale; a subtle vein tightens along his neck.
00:03.400-00:05.167 (OFFSET - Whispered Threat): Barely parting his clenched teeth by three millimeters, his gaze drops slightly heavier under hooded eyelids as he speaks in a dangerously quiet, gravelly low Mandarin whisper with razor-cold control: "你再说一遍。" Immediately after the final syllable, he seals his lips shut again and holds an unblinking dead stare. Zero shouting, zero cartoon grimace, zero black bars, zero subtitles.

overall_soundscape:
Quiet low fluorescent ceiling buzz in a concrete interrogation room, a faint sharp nasal inhale at 00:02.4, followed by a chillingly calm, low-volume gravelly Mandarin male voice saying: "你再说一遍。"
non_diegetic_music:
N/A. No background music.
~~~

## Prompt 5 — Skill 招式 5 · 绝望后突然释然（APEX 紧绷 ➔ 长呼气松眉垮肩 ➔ 闭唇微弯） (MiniMax H3)

- **Source**: [@huangxiaofei9](https://x.com/huangxiaofei9)
- **Model**: MiniMax H3（作者注明 5 组单人对照 + 2 镜压轴对手戏均经过本地 H3 同 Seed 实测核验）
- **Original post URL**: https://x.com/huangxiaofei9/status/2130489081591116236 （作者回复，2026-12-09T02:25:54.000Z，链接 “微表情写词 Skill” → https://rentry.co/h3-micro-expression-skill）；主帖 https://x.com/huangxiaofei9/status/2130488843925393627
- **Posted**: 2026-12-09T02:25:54.000Z
- **Note**: 作者的 A 组翻车词是 feeling relieved and happy after a hard time. He smiles happily: “算了，结束了。”。B 组用一次长呼气让眉结松开、双肩下沉 3cm，最后只让一侧嘴角出现最淡的闭唇笑。Skill 的招式 4（心虚说谎被抓包）与 Prompt 1 的第 2 镜几乎相同，只差分段标签（ONSET / APEX / OFFSET），此处不重复收录。

~~~
integrated_multimodal_description:
A 5.167-second photorealistic 24fps theatrical cinema close-up on an urban rooftop at blue-hour dusk, 16:9 full-bleed widescreen, 85mm anamorphic lens at f/2.0, cool twilight sky fill with warm distant city bokeh, gentle evening wind stirring stray hair wisps, authentic Kodak 500T 35mm film grain. <Picture 1> defines the single 38-year-old East Asian man: 3-day coarse stubble, faint right-eyebrow scar, tousled dark hair, dark charcoal trench coat over slate shirt. Render one full-bleed live-action scene with one man only.

Scene baseline: Standing against a weathered concrete rooftop parapet at twilight, wind rustling his trench coat collar, city lights twinkling far below.

00:00.000-00:01.600 (APEX OF EXHAUSTION): Medium close-up. His eyebrows are knitted tight downward (AU04), jaw set rigid, shoulders hunched tense under heavy burden as he stares blankly at the dark concrete edge.
00:01.600-00:03.300 (OFFSET - Physical Decompression): Slowly, on a long, heavy, audible exhale through his nose and parted lips, the tight knot between his brows physically unravels and drops soft; both hunched shoulders visibly slump downward by three centimeters as all tension drains out of his posture.
00:03.300-00:05.167 (QUIET ACCEPTANCE): He closes his eyes briefly, tilts his chin slightly up into the cool evening breeze, and lets only the faintest, bittersweet closed-mouth smile touch one corner of his lips—never grinning with teeth—murmuring softly in a tired, hushed Mandarin voice: "算了，结束了。" Full-bleed widescreen, zero black bars, zero subtitles.

overall_soundscape:
Soft high-altitude twilight wind rustling trench coat fabric and distant muted city traffic; a long, deep, weary exhale at 00:01.8, followed by a quiet, hoarse, deeply relieved Mandarin male murmur: "算了，结束了。"
non_diegetic_music:
N/A. No background music.
~~~

## Prompt 6 — Skill 压轴进阶 · 15.5 秒雨夜双人情绪对手戏（两镜 7.75s 正反打） (MiniMax H3)

- **Source**: [@huangxiaofei9](https://x.com/huangxiaofei9)
- **Model**: MiniMax H3（本地 H3 同 Seed 实测）
- **Original post URL**: https://x.com/huangxiaofei9/status/2130489081591116236 （作者回复链接的 https://rentry.co/h3-micro-expression-skill）；主帖 https://x.com/huangxiaofei9/status/2130488843925393627
- **Posted**: 2026-12-09T02:25:54.000Z
- **Note**: 正打是女主 4 拍破防：强撑 → 0.5s 吸气蓄泪离合器 → 语带微颤质问 → 抿唇转向雨窗；反打是男主同光位承接：无言垂眼吞咽 → 欲辩骤合抿唇 → 低哑认错 → 闭眼低头入暗。

**正打（女主 4 拍破防：强撑 ➔ 0.5s 吸气蓄泪离合器 ➔ 语带微颤质问 ➔ 抿唇转向雨窗）**

~~~
integrated_multimodal_description:
A 7.750-second photorealistic 24fps Oscar-caliber theatrical drama single-take close-up inside a dim rain-streaked apartment at night, 16:9 edge-to-edge full-bleed widescreen, 85mm cinema prime lens at f/1.8 with subtle 1% organic handheld camera breath, cool blue rain-window light on her left cheek and warm 2600K distant floor-lamp rim on her hair, authentic Kodak Vision3 500T 35mm film grain. <Picture 1> defines the single 34-year-old East Asian woman: deeply expressive dark eyes, natural unretouched skin pores, loose shoulder-length dark brown hair with stray wisps, dark olive knit cardigan over soft cream tee. Render one full-bleed live-action scene with one woman only.

Scene baseline: Standing near a rain-beaded apartment window at night facing someone just off-camera right; intimate, devastatingly quiet room.

00:00.000-00:02.100 (BEAT 1 - Holding the Wall Up): Tight chest-up close-up. She holds her chin steady and stares directly off-camera right, trying to stay composed, jaw faintly tight as she speaks the first line in a controlled, slightly taut Mandarin voice: "你每次都是这样，说完一句对不起，就觉得结束了。"
00:02.100-00:03.400 (BEAT 2 - The 0.5-Second Crack / Physiological Clutch): She stops speaking. For half a second her eyes dart downward away from him; her chest catches on a short, sharp, quiet inhale as her inner eyebrows rise slightly upward (AU01) and her chin skin dimples subtly upward (AU17) fighting back tears. A thin glossy sheen of moisture pools along her lower lash line—do NOT spill dramatic cartoon tears yet.
00:03.400-00:06.100 (BEAT 3 - Voice Crack & Quiet Surrender): She slowly lifts her wet, glistening eyes back to him—all anger is completely gone, replaced by hollowed exhaustion. Her voice drops much quieter, slower, with a delicate authentic tremble on the word "我呢": "那我呢……这三年，我就活该一直等吗？"
00:06.100-00:07.750 (BEAT 4 - Silent Aftermath / Offset): On the final word, she seals her trembling lips softly shut, takes one tiny quiet breath through her nose, and looks gently away toward the dark rain window as a single quiet tear barely catches the window light at her lower lid. Raw, restrained cinema mastery, zero melodrama, zero black bars, zero subtitles.

overall_soundscape:
Gentle night rain tapping softly on apartment window glass in a quiet intimate room; natural unretouched Mandarin female voice—steady and slightly taut on "你每次都是这样，说完一句对不起，就觉得结束了。", followed by a genuine quiet choked half-second inhale at 00:02.4, then dropping much softer and slightly fragile with a subtle real voice-break on "那我呢……这三年，我就活该一直等吗？", ending in quiet rain and a soft nasal breath.
non_diegetic_music:
N/A. No background music.
~~~

**反打（男主同光位承接：无言垂眼吞咽 ➔ 欲辩骤合抿唇 ➔ 低哑认错 ➔ 闭眼低头入暗）**

~~~
integrated_multimodal_description:
A 7.750-second photorealistic 24fps Oscar-caliber theatrical drama reverse-angle close-up inside the same dim rain-streaked apartment at night, 16:9 edge-to-edge full-bleed widescreen, 85mm cinema prime lens at f/1.8 with subtle 1% handheld camera breath, cool blue rain-window light across his right cheek and warm 2600K distant floor-lamp glow in the dark room behind, authentic Kodak Vision3 500T 35mm film grain. <Picture 1> defines the single 38-year-old East Asian man: 3-day coarse stubble, faint right-eyebrow scar, tousled dark hair, wearing an unbuttoned dark charcoal coat over a dark slate shirt. Render one full-bleed live-action scene with one man only.

Scene baseline: Facing off-camera left inside a quiet rain-lit midnight apartment immediately after hearing the woman's heartbroken accusation; devastating stillness.

00:00.000-00:02.400 (ONSET - Speechless Guilt & Physiological Clutch): Tight chest-up close-up. He stares off-camera left in stunned silence; his eyes cannot hold her gaze and slowly drop downward toward the floor, brows knitting faintly inward (AU01+AU04) while his Adam's apple visibly bobs in a heavy silent swallow.
00:02.400-00:04.200 (APEX - Aborted Defense): His lips part slightly as if trying to explain or defend himself, then abruptly press tightly shut (AU23+AU17) as he realizes no excuse is enough; his eyes grow faintly red and glistening in the cool window light on a quiet, heavy nasal exhale.
00:04.200-00:06.400 (WHISPERED CONFESSION): Keeping his eyes lowered in deep shame, his voice comes out low, dry, and fragile with a real slight catch in Mandarin Chinese: "对不起……是我耽误了你。"
00:06.400-00:07.750 (OFFSET - Quiet Devastation): After the final word, he closes his eyes slowly, lowers his head slightly into shadow, and stands motionless in the quiet rain. Raw, deeply restrained cinema acting, zero melodrama, zero black bars, zero subtitles.

overall_soundscape:
Soft night rain tapping on apartment window glass in a quiet intimate room; a heavy quiet sigh at 00:03.2, followed by a hushed, hoarse, deeply guilty Mandarin male voice saying: "对不起……是我耽误了你。", ending in quiet rain stillness.
non_diegetic_music:
N/A. No background music.
~~~


## Usage tips

- @huangxiaofei9 的核心做法是删掉抽象情绪词（shocked / angry / sad / nervous / happy 等），改写成具体的生理动作：眼神躲闪、1 秒连眨 3 下、喉结干咽、拇指摩挲水杯、推眼镜、抿嘴垂眼。Skill 的对照表把每类情绪都映射到 FACS 动作单元，例如心虚说谎 = 视线下偏左 + 1 秒连眨 3 下 + 喉结干咽 + 句中 0.5s 停顿。
- Skill 铁律 2：任何超过 2.5 秒的近景/特写，在中段放一个“生理离合器”（眼先动头后动、欲言又止吞咽、刺眼眨眼），把表演切成前后两拍；进阶为 ONSET → APEX → OFFSET。
- Skill 铁律 3：只动一侧肌肉（单侧 2mm 嘴角、单边挑眉），并用上下半脸反差（嘴在笑、眼不笑）演潜台词。铁律 5：重情绪特写配 45° 侧逆光 / 伦勃朗单侧硬主光 + 另一侧负补光，让细微肌肉起伏更可见。
- 声音轨：在 overall_soundscape 里标出吸气、吞咽、叹气的秒数，并写 No background music，给干咽、木桌碰声留空间。
- 餐桌四镜的连续性靠 22 帧热续写：从上一镜末尾截 22 帧（0.917s）视频 + 原声接入 MiniMaxH3AddGuide（frame_idx=0）。作者还建议剪辑时把 S03a 女方“女人的耳环？”尾音往后拖 0.36 秒铺在 S03b 男方画面上（L-Cut）。4K 超分链路：四镜按原生 1280×736 @ 24fps 先拼接，再 RTXVideoSuperResolution（scale=3.0, quality="ULTRA"）。

Last updated: 2026-12-10
