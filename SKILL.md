---
name: "islami-motion-video"
description: "Make a short vertical After Effects-style Islamic story video from a passionate preacher's talk (Samir Mustafa and nine others, rotated); start only when the user says 'videoyu oluştur' or asks for a video."
---

# Islamic motion-graphics short video

## When to start
Do nothing on your own. Start only when the user says "videoyu oluştur" (or plainly asks for a new video). Then pick the next preacher in the rotation below, choose a story talk, and go.

## Preachers to rotate (mix them, don't repeat the same one twice in a row)
All tell stories in a powerful, emotional voice. Take each one's voice only from his own or his family's official channel, and confirm which channel that is before using it.
1. Samir Mustafa (سمير مصطفى), Egypt, official channel UCch6Y4YgssEzMa4Q5zw4xjw
2. Abdul Hamid Kishk (عبد الحميد كشك), Egypt, deceased 1996
3. Hazem Shuman (حازم شومان), Egypt
4. Hani Helmy (هاني حلمي), Egypt
5. Khaled al-Rashed (خالد الراشد), Kuwait
6. Nabil al-Awadi (نبيل العوضي), Kuwait
7. Badr al-Mishari (بدر المشاري), Saudi Arabia
8. Mohamed Hussein Yacoub (محمد حسين يعقوب), Egypt
9. Mahmoud al-Masri (محمود المصري), Egypt
10. Omar Abdelkafy (عمر عبد الكافي), Egypt
Pick popular Shorts (1 to 3 minutes) that tell one complete story about a companion, a successor (tabi'i), a scholar or a Quran verse.

The user (Turkish, writes in Turkish) makes vertical Reels/Shorts in the style of an Instagram Reel where a creator made After Effects-level motion graphics with Claude + code. Write to the user in Turkish.

## Islamic rules (always)
- Never depict any prophet or companion (sahabi). Show NO human figures at all, not even faceless ones unless the user asks. Use symbols: crown = king, ring / half-gold map = offers, lamp = the believer, chains = prison, tear = weeping, Byzantine palace = architecture silhouette only.
- No music. Only non-musical sound design: whooshes on transitions, low booms on key words, mixed under the voice.
- Arabic text and Quran/hadith wording must match exactly what the speaker says.
- Check factual claims in the talk. If something is wrong or unverifiable (e.g. 'women's brains have three lobes', or a detail not found in the sources), leave it out and tell the user.

## Voice source
- Use only the speaker's OFFICIAL channel. For Sheikh Samir Mustafa (سمير مصطفى): YouTube channel 'قناة الشيخ سمير مصطفى الرسمية', id UCch6Y4YgssEzMa4Q5zw4xjw. Fake AI recordings attributed to him that praise violence are circulating; never use any other source for his voice.
- Get the audio (yt-dlp) and the transcript, then word-level timestamps (e.g. Whisper) to time the animation.

## Preferred look (the user's final choice)
An edit built from real-looking footage, not hand-drawn vector scenes: free stock footage with no people in it (Pexels; desert, sparks, embers, oil lamp, rain), plus a few AI-generated cinematic stills (palace gate, empty throne) animated with camera moves. Use AI only after telling the user the credit cost and getting their yes. On top go kinetic Arabic text, glow, particles and transitions. Subtitles in ARABIC ONLY (no Turkish). Keep a list of the stock photographers to credit in the caption.

## Look details (After Effects style, not a slideshow)
- 1080x1920, 30 fps, dark cinematic backgrounds (night / blood-red / gold tones), vignette, soft fog and drifting gold dust particles.
- Kinetic Arabic typography: key phrases appear word by word right-to-left, synced to the voice, with gold glow on the highlight word. Fonts: Amiri, Aref Ruqaa, Noto Kufi Arabic (bold/black).
- Vector symbols with easing (ease-out, back-ease pop-ins), glows, light rays, shock-rings, shards breaking (e.g. the crown cracking when an offer is refused), mind-map style nodes and links between ideas.
- Camera: slow zooms, small shake on impacts, smooth whoosh transitions between scenes.
- Arabic subtitles at the bottom (the speaker's exact words), bold white with shadow. No Turkish subtitles.
- One proven way to build it: Python with pycairo for vectors plus PIL with the raqm layout engine for correct Arabic shaping, rendered frame by frame in parallel and piped to ffmpeg. Remotion also works.

## Process
1. Pick the talk with the user. Give them the link and a short Turkish summary of the story first.
2. Make a quick short version first (20 to 40 s, the strongest part of the story) by cutting audio segments and joining them with short gaps. Show it to the user.
3. If they like it, make the full talk in the same style.
4. Deliver the original, highest-quality file (1080x1920). Keep a small copy (720p, about 10 MB or less) ready in case the big file won't open.
5. Also prepare an Arabic Instagram caption (story in bullets, the line "بصوت الشيخ ...", a comment prompt, stock credits, hashtags), a pinned comment, and a 1080x1920 cover image with a short Arabic title.
6. Never post or upload anything to Instagram, YouTube or elsewhere without the user's explicit yes after they have seen the full caption and the account.

## Earlier example
Abdullah bin Huzafe es-Sehmi, Short id 444vBDpf09g. The 37 s first cut used: intro, the king's two offers and refusals (crown, ring, half-gold realm), the death order, the weeping (tear, lamp), and the closing words. The woman and pork scenes were left out for length, and the 'brother who was martyred first' detail was left out as unverified.