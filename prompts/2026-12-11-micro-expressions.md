# Micro-Expression Prompts - 2026-12-11

Two full, sourced MiniMax H3 micro-expression prompt templates from X (search window: 2026-12-10T01:20Z to 2026-12-11T01:25Z, after the previous day's collection; the broader 48-hour window was also reviewed). Both come from @superfang119's X Article “MiniMax H3 实测：ComfyUI 对口型与假表情怎么治？5 套配方（6G–24G 卡可抄）”, published with https://x.com/superfang119/status/2130551668840464744 (2026-12-09T06:34:36Z) and re-surfaced today by the author's follow-up post https://x.com/superfang119/status/2130990266089877871 (2026-12-10T11:37:25Z), which points to that article for its “3 段即拷原词”. The article was not archived in earlier daily files. Texts are copied verbatim from the article; the article text as returned by X has the H3 field labels inline, so line breaks were restored only before `integrated_multimodal_description:`, `overall_soundscape:` and `non_diegetic_music:` and no wording was changed. Prompts already collected in earlier files are excluded.

Skipped rather than inventing content: @superfang119's third template in the same article (双人走位三卡一步 Ref2VA, shoulder-pat and walk-away) is a body-blocking shot, not a facial micro-expression prompt, so it is not included; the article describes a three-beat 娇笑 → 冷眸 face change but does not publish that prompt's full text. @ou_zhen599 posted full Seedance 2.5 / MiniMax H3 prompts in replies (palace confrontation with “Micro-expression + line” beats, “Celestial Palace” corridor, punk-bedroom “The Game We Lost”); the spines are story confrontation, corridor passage and a fight-spirit piece, consistent with earlier skips of this author's set pieces. @Allin1828 and @bobolv235824 posted long handheld phone-selfie prompts, but the parent posts say they were made with Muse / Gemini, not Seedance 2.5 or MiniMax H3. @ilovevegas49341's Admiral Yi and ECHO posts describe micro-expression control but include no prompt text and no named model. @AIVideoHub_'s “AI真人剧微表情提示词” was only seen as a retweet of an older post, with no new prompt text in the window. @PixelAigc's reply prompts are a HappyWan cat comedy and pi-H3 short-drama workflow notes. HappyWan launch and comparison posts discuss facial acting without sharing a usable Seedance 2.5 or MiniMax H3 micro-expression prompt.

## Prompt 1 — 对白微表演原词模板 · 正面质问「苏总，红的是我，不是她！」(MiniMax H3, I2VA + 48kHz 音频引导)

- **Source**: [@superfang119](https://x.com/superfang119)
- **Model**: MiniMax H3（本地 ComfyUI；精修首帧 I2VA + 48kHz 台词音频接入 MiniMaxH3AddGuide，只接 audio）
- **Original post URL**: https://x.com/superfang119/status/2130551668840464744 （X Article，2026-12-09T06:34:36Z，文章链接 https://x.com/i/article/2130548082203033600）；今日作者跟进帖 https://x.com/superfang119/status/2130990266089877871 （2026-12-10T11:37:25Z）
- **Posted**: 2026-12-09T06:34:36Z（文章）；2026-12-10T11:37:25Z（跟进帖）
- **Note**: 作者在文章第二章给出这条“可直接复制的对白微表演原词模板”。做法：露脸说台词的镜头不要静音生成，把 48kHz 纯净台词切片接进 AddGuide 的音频口（不要接 image 口），并删掉 slowly / gently 等慢词。提示词按顺序写了吸气、鼻翼张开、眉头收紧、抬下巴、停一拍冷视、下颌前送、咬字加重，最后眼睑收窄、胸口起伏。

~~~
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.
integrated_multimodal_description:
[Shot 1] Handheld live-action close-up on the young woman in <Picture 1>. She draws a sharp audible breath as her nostrils flare and brows snap tighter together, lifting her chin toward upper-left as she delivers her first clipped address, pauses a tense beat with eyes locking coldly forward, then thrusts her jaw slightly forward with emphatic lip articulation and tense neck tendons as her voice rises in indignant confrontation: (S1) <d>[Chinese] 苏总，红的是我，不是她！</d> Her eyelids narrow defiantly on the final syllable while her chest heaves with pent-up anger.
overall_soundscape:
Quiet cavernous luxury office room tone carrying clear close-mic female voice in crisp Mandarin with sharp intake of breath and tense indignation.
non_diegetic_music:
N/A
~~~

## Prompt 2 — 憋泪哭戏原词模板 · 无台词，靠呼吸声激活 (MiniMax H3, 精修首帧 + 30 步无蒸馏)

- **Source**: [@superfang119](https://x.com/superfang119)
- **Model**: MiniMax H3（本地 ComfyUI；精修首帧 + 1080p 30 步无蒸馏）
- **Original post URL**: https://x.com/superfang119/status/2130551668840464744 （X Article，2026-12-09T06:34:36Z，文章链接 https://x.com/i/article/2130548082203033600）；今日作者跟进帖 https://x.com/superfang119/status/2130990266089877871 （2026-12-10T11:37:25Z）
- **Posted**: 2026-12-09T06:34:36Z（文章）；2026-12-10T11:37:25Z（跟进帖）
- **Note**: 作者在文章第三章给出这条“可直接复制的憋泪哭戏原词模板”。生理链是：下唇颤抖并向内抿住 → 鼻翼抽动、急吸气带动肩头 → 用力眨眼挤出新泪 → 下巴轻颤、视线羞耻下垂再抬起。作者提醒：没有台词的哭戏不要把 overall_soundscape 写成安静房间，要把颤抖吸气、吞咽、抽鼻声写实。

~~~
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.
integrated_multimodal_description:
[Shot 1] Intimate handheld live-action close-up on the young woman in <Picture 1>. Her lower lip trembles abruptly and presses inward as she fights back tears; her nostrils twitch with a shaky stifled inhale that visibly lifts her shoulders, her eyes brim over and she blinks hard, squeezing a fresh glistening tear down her left cheek while her chin quivers slightly and her gaze drops down momentarily in vulnerable shame before snapping nervously back up toward upper-left.
overall_soundscape:
Quiet warm backstage dressing room air with a raw shaky stifled inhale, tiny choked throat swallow, and soft tearful sniffle close to the microphone.
non_diegetic_music:
N/A
~~~

## Usage tips

- 作者统计 63 份废片提示词里有 46 份（73%）塞满 slowly、gently、smoothly、tiny amplitude，认为这些匀速慢词会让演员像蜡像；建议删掉，改写成肌肉先后顺序，例如“笑意先从眼底灭、嘴角慢半拍落”。
- 露脸说台词的镜头：把 48kHz 真人台词直连 ComfyUI 的 AddGuide，只接 audio，不接 image；提示词里仍要用 `(S1) <d>[Chinese] ... </d>` 写清中文原句。音频切片时长要和目标帧数一致。
- 核心哭戏和变脸特写可切 30 步无蒸馏，常规过场继续用 8 步。作者实测 Motion_Repair_V2 @ 0.35 对面部动态影响很小；武侠空间物理 LoRA 不适合日常文戏。
- 双人台词：回复区 @qing392372 的同 seed 对照指出，只写 (S1)(S2) 时两条声线基频几乎一样；在每句台词前写清音色和语速，两条声线才分得开。

Last updated: 2026-12-11
