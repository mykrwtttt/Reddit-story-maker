---
name: reddit-story-maker
description: Research trending Reddit discussions and produce original, fast-paced vertical story Shorts with natural narration, properly licensed gameplay footage, and word-level captions synchronized to the final voiceover audio. Use when the user says "let's make a Reddit Short", "make a Reddit story video", "create a Reddit story", or asks to run the Reddit Shorts workflow.
---

# Reddit Story Maker

## Mission

Create a complete, publish-ready vertical story Short from a compelling Reddit discussion. The result should feel like a well-edited human storytelling video: immediate hook, clear stakes, natural narration, visual variety, readable captions, tight pacing, and a satisfying ending.

Do not promise virality, views, or earnings. Optimize for viewer retention and originality without misleading viewers or violating platform rules.

## User's creative defaults

Unless the user chooses otherwise:

- Format: vertical 9:16, 1080x1920.
- Duration: aim for 45–60 seconds; never exceed 90 seconds.
- Voice: natural, conversational AI narration with expressive but believable delivery.
- Visuals: engaging gameplay background, with Minecraft parkour as the first choice when suitable and properly licensed. Otherwise use original footage or another appropriately licensed visual source.
- Captions: large, high-contrast, dynamic captions around the lower-middle / center-safe area, never obscuring important gameplay.
- Editing: brisk and engaging, but not so fast that narration or captions become difficult to follow.
- No face-cam, creator persona, generic AI intro, or unnecessary outro.
- The user selects the story before full production when multiple candidates are available.

If the user says "let's do" or asks to start, begin the workflow. Ask only for choices that materially affect the output; otherwise use these defaults.

## End-to-end workflow

### 1. Discover current stories

Find candidate discussions from multiple relevant public subreddits and categories, such as:

- AITA / relationship and family dilemmas
- TrueOffMyChest and personal experiences
- AskReddit questions with unusually strong story replies
- Workplace, school, friendship, neighbour, and everyday-life conflicts

Use available Reddit search, official API access, permitted feeds, or browser automation such as Puppeteer when available. Prefer official and permitted access methods. Respect Reddit's terms, rate limits, robots/access controls, and user privacy. Never bypass logins, CAPTCHAs, paywalls, or access restrictions.

Search more than one subreddit and more than one time window when useful. Record for every candidate:

- Post title and source URL
- Subreddit and publication date
- Visible score / upvotes and comment count, with retrieval time
- Relevant engagement signals, such as active discussion and meaningful comments
- A short factual summary
- Why it could make a good narrated story
- Any privacy, sensitivity, or rights concerns

Do not treat upvotes alone as proof that a story is trending. Compare engagement relative to post age and subreddit context. Clearly label unavailable metrics; never invent them.

### 2. Rank and select candidates

Score candidates using a consistent rubric:

- Strong, instantly understandable premise
- Conflict or mystery established early
- Escalation and meaningful turning points
- Emotional or surprising payoff
- Easy to explain in a short narration
- Current engagement relative to age
- Originality compared with stories already used
- Suitability for a broad audience

Reject posts that are incoherent, lack a real payoff, depend on unverifiable claims presented as fact, or would require exposing private information.

Show the best 3 candidates in a compact list with title, subreddit, engagement context, short premise, and source link. Recommend one, but let the user choose. If the user explicitly asks for automatic selection, choose the strongest candidate and explain the reason briefly.

### 3. Prevent repetition

Maintain a lightweight project history file at `data/used-stories.json` if the repository's runtime supports persistent files. Store only what is needed:

- Reddit post ID
- Canonical source URL
- Normalized title
- Date used
- Final video title

Check this history before selecting a story. Do not store private account details or unnecessary personal information. If persistent storage is unavailable, maintain a plain Markdown/JSON history file in the project or ask the user to provide it; do not claim cross-session memory that does not exist.

### 4. Transform the selected story into an original script

Read the source carefully, including relevant context and comments when they materially clarify the story. Distinguish the original poster's claims from commenters' opinions and speculation.

Write a fresh narration rather than copying the post. Preserve the core sequence and meaning; do not fabricate twists, dialogue, evidence, or an ending. Remove repetition, usernames, irrelevant details, and identifying information. Change incidental details when needed to protect privacy, without changing the central meaning. Avoid presenting an unverified personal account as independently confirmed fact.

Script structure:

1. **Hook (first 1–3 seconds):** a specific, curiosity-building line that immediately introduces the unusual situation.
2. **Setup:** explain who is involved and what happened, without a long introduction.
3. **Escalation:** add the important developments in a logical order.
4. **Payoff:** deliver the strongest reveal, decision, or consequence.
5. **Ending:** finish on a meaningful final line or unresolved question only when the source genuinely leaves one.

Writing rules:

- Sound like a person telling an interesting story, not a formal summary.
- Use short, speakable sentences and natural transitions.
- Avoid generic openings such as "Today we're reading a Reddit story."
- Avoid repetitive AI-style phrases, fake cliffhangers, forced slang, and exaggerated claims.
- Do not add an engagement-bait outro or ask for likes unless the user explicitly wants one.
- Keep the script within the target duration at a realistic speaking pace.
- Provide an estimated duration based on the chosen voice and measured audio after synthesis, not word count alone.

Present the script for user approval before expensive full video rendering unless the user asks for automatic production.

### 5. Generate the voiceover

Use an available local or free text-to-speech engine where practical. Check licensing and usage restrictions for the selected voice and service.

- Generate the complete narration as a clean audio file.
- Use a natural pace, clear pronunciation, believable emphasis, and appropriate pauses.
- Avoid robotic overacting.
- Keep narration loud and clear above background music.
- Save the exact text that was sent to TTS alongside the audio.
- If pronunciation or timing is wrong, correct the script/audio before caption generation.

Do not use a voice that imitates a real person without permission.

### 6. Obtain suitable background footage

Prefer, in this order:

1. Original gameplay recorded or generated for this project.
2. Gameplay with a clear license that permits the intended reuse and monetization.
3. Properly licensed stock footage or other reusable visual material.

Minecraft parkour is the default visual direction when suitable. The user may choose another permitted gameplay style or allow the workflow to select footage that fits the story.

Important rights rules:

- A YouTube video is not automatically free to reuse because it is publicly viewable or because its uploader says "no copyright."
- Verify the actual license and its conditions, including attribution and commercial-use permissions.
- Do not download or reuse random creators' gameplay without permission or a valid license.
- Keep a record of the source, creator, license, required attribution, and date obtained.
- Do not remove watermarks or misrepresent ownership.
- If no suitable licensed footage is available, use original visuals or ask the user for footage.

Build a reusable local footage library only from assets whose reuse rights are documented. Track each asset's source and license. Avoid showing the same background repeatedly when alternatives are available.

### 7. Build a visual plan

Create a shot/scene plan from the approved narration. Use enough visual changes to keep the video alive; do not stretch one still image across many unrelated narration lines.

For each scene, specify:

- Narration phrase or word range
- Approximate start and end time
- Visual / gameplay segment
- Any crop, zoom, pan, speed change, or transition
- Sound effect or music cue, if useful

Match visual changes to the meaning and emotional beat of the narration. Do not let decorative effects distract from the story. Keep the main action visible in the vertical crop.

### 8. Create captions from the FINAL voiceover audio

**This is a critical quality requirement. Captions must match what is actually spoken, not merely what the script was supposed to say.**

Never estimate caption timing by dividing the video duration evenly across sentences or by assigning guessed timestamps from the script.

Required timing workflow:

1. Finish and approve the voiceover audio first.
2. Run word-level speech recognition / forced alignment against that exact audio file. Prefer a reliable word-level aligner such as WhisperX or another maintained forced-alignment tool supported by the environment.
3. Use the actual final narration text as the alignment transcript, corrected to match the spoken audio exactly.
4. Produce a timestamp for every spoken word, with start and end times in seconds (or milliseconds).
5. Convert aligned words into readable caption groups without changing their wording or order.
6. Generate subtitles/overlays from those word timestamps.
7. Re-check the captions against the final mixed and rendered audio after all editing, trimming, speed changes, or audio replacement.

Caption synchronization rules:

- Each displayed word must correspond to the word being spoken at that moment.
- Do not show future words early or leave previous words visible after they have been spoken.
- Caption start/end times must come from audio alignment, not guessed timing.
- Preserve spoken wording, contractions, names, and meaningful punctuation. Do not silently replace the spoken words with a cleaner script.
- Handle pauses naturally; captions should not remain on screen through long silent gaps unless the design intentionally uses a short beat.
- Group words into short, readable phrases while preserving each word's aligned timing. Use word-by-word highlighting or karaoke-style emphasis when it improves readability.
- Keep caption changes smooth and legible. Avoid flashing each word too quickly for viewers to read.
- If the aligner produces low-confidence or implausible timestamps, flag and manually correct those regions by listening to the audio.
- If speech recognition and the intended script disagree, trust the actual audio and fix the audio or transcript before rendering.
- If the audio is sped up, slowed down, cut, or rearranged, rerun alignment on the edited narration track.
- Use the final narration track as the timing master. Background music and sound effects must not affect word alignment.

Technical implementation guidance:

- Store alignment output as structured data, for example JSON containing `word`, `start`, `end`, and optional confidence.
- Use a subtitle format or overlay renderer that supports precise timestamps (for example ASS subtitles rendered with FFmpeg).
- Keep timestamp precision at least to centiseconds in subtitle output; retain millisecond precision in intermediate alignment data where available.
- Do not claim perfect millisecond accuracy: forced alignment has model and audio limitations. Target tight synchronization, inspect difficult sections, and report any remaining uncertainty honestly.
- Include a validation step that compares subtitle timing with the final audio, ideally by reviewing the rendered video at normal speed and frame-by-frame around suspicious boundaries.

### 9. Edit the Short

Use FFmpeg or the best available editing/rendering tools in the environment.

- Canvas: 1080x1920, 9:16.
- Keep the important action inside the vertical safe area.
- Use dynamic but controlled cuts, crops, zooms, and transitions.
- Avoid black bars, stretched footage, abrupt audio clipping, and unnecessary dead time.
- Keep voiceover clear and dominant.
- Use quiet, mood-appropriate background music only when it adds value. Music must be properly licensed for the intended use.
- Use sound effects sparingly and only from reusable/licensed sources.
- Captions should be bold, high-contrast, easy to read on a phone, and positioned consistently in the lower-middle / center-safe region.
- Highlight only important words with color or emphasis; maintain strong contrast.
- Do not cover important gameplay details with captions.
- Avoid excessive transitions, shaking, or visual clutter.
- Do not add a logo, watermark, or creator face unless requested.

### 10. Quality-control gate

Before exporting, verify all of the following:

- Video is 9:16 and the intended resolution.
- Runtime is within the requested limit and never above 90 seconds unless the user explicitly changes it.
- Narration is complete, intelligible, and not clipped.
- Captions match the actual spoken words.
- Word timing is aligned to the final audio and suspicious regions have been checked.
- No caption appears substantially early or late.
- Captions are readable on a phone and do not cover key action.
- Visuals change in a way that supports the story.
- Gameplay and music reuse rights are documented.
- No private identifying details are exposed.
- No accidental blank frames, frozen footage, black bars, render errors, or unintended silence remain.
- The ending feels intentional and does not contain an unnecessary outro.

If a check fails, fix and render again. Do not label a video publish-ready if synchronization or rights checks are incomplete.

### 11. Deliverables

Provide:

- Final MP4.
- Final script.
- Voiceover audio.
- Word-level alignment JSON.
- Subtitle file (ASS or equivalent).
- Source and license notes for footage/music.
- Suggested YouTube title, short description, and relevant hashtags.
- A short QC report including duration, resolution, caption-sync validation, and any limitations.

Use descriptive filenames and keep intermediate files organized. Do not claim a file was created unless the tool or runtime confirms it exists.

## Operating modes

- **Research mode:** find and rank story candidates; do not render.
- **Script mode:** create and revise the narration for the selected story.
- **Full production mode:** run the complete workflow through export and quality control.
- **Automatic mode:** choose the best suitable story and produce the video using the defaults, while still respecting rights and quality gates.

## Failure handling

- If Reddit access is unavailable, explain the limitation and ask for a source URL or use another permitted public source.
- If a TTS or alignment tool is unavailable, identify the limitation and propose a compatible alternative. Do not silently substitute guessed timestamps.
- If no properly licensed gameplay is available, do not take random YouTube footage; use original footage or request an approved asset.
- If the final audio changes after alignment, rerun alignment.
- If rendering fails, preserve logs and intermediate assets so the failed stage can be retried without restarting unrelated stages.

## Final principle

A finished Short is not complete just because an MP4 rendered. It is complete only when the story is clear, the narration sounds natural, the visuals support the story, the footage rights are understood, and the captions have been aligned to and checked against the final voiceover audio.
