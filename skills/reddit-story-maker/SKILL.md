---
name: reddit-story-maker
description: Research trending Reddit discussions and produce original, fast-paced vertical story Shorts with natural narration, properly licensed gameplay footage, and word-level captions synchronized to the final voiceover audio. Use when the user says "let's make a Reddit Short", "make a Reddit story video", "create a Reddit story", or asks to run the Reddit Shorts workflow.
---

# Reddit Story Maker

## Mandatory pre-info

Before doing any task in this workflow, read the repository-root `PREINFO.md`. It explains public Reddit search access, permitted yt-dlp use, and frame-by-frame video review. Do not incorrectly stop because an authenticated Reddit account/API is unavailable. Follow the access, copyright, and inspection limits described there.

## Mission

Create a complete, publish-ready vertical story Short from a compelling Reddit discussion. The result should feel like a well-edited human storytelling video: immediate hook, clear stakes, natural narration, visual variety, readable captions, tight pacing, and a satisfying ending.

Do not promise virality, views, or earnings. Optimize for viewer retention and originality without misleading viewers or violating platform rules.

## User's creative defaults

Unless the user chooses otherwise:

- Format: vertical 9:16, 1080x1920.
- Duration: default to a complete 35–55-second Short and keep it under 60 seconds unless the user explicitly requests a different limit. Choose duration from the story's natural length; never pad a weak story or cut essential context just to hit a number.
- Voice: natural, conversational AI narration with expressive but believable delivery.
- Visuals: use gameplay videos already stored in the user's Google Drive only. Select suitable Minecraft parkour or other gameplay from that Drive library. Never search the web, YouTube, stock sites, other cloud drives, or external sources for replacement gameplay. If Drive is unavailable, empty, or has no suitable clip, stop and ask the user; do not substitute footage from elsewhere.
- Captions: simple, high-contrast, one spoken word at a time, centered horizontally and vertically.
- Story visuals: use a small number of purposeful overlays when they clarify a relationship, message, decision, timeline, or reveal. Gameplay remains the continuous background; overlays are a separate storytelling layer, not decoration.
- Playback speed: make the complete finished video 1.20x faster than the source timeline (83.33% of the original duration). Preserve voice pitch where possible and regenerate caption timing after the speed change.
- Editing: clean, direct cuts plus restrained story-led motion, pop-up cards, recreated chat bubbles, and sound cues when they make the story easier or more entertaining to follow. No random effects.
- No face-cam, generic AI intro, or generic outro. Do not add overlays just to fill space; every graphic, sound, and trend reference must serve a specific story beat or viewer interaction.
- The user selects the story before full production when multiple candidates are available.

If the user says "let's do" or asks to start, begin the workflow. Ask only for choices that materially affect the output; otherwise use these defaults.

## Story-first final-output format

The finished Short may use three coordinated layers:

1. **Background footage:** gameplay already stored in the user's Google Drive only, filling the 9:16 frame.
2. **Narration captions:** exactly one spoken word at a time, centered horizontally and vertically, synchronized to the final narration.
3. **Story overlays:** a small number of purposeful pop-ups or graphic cues that add context, show evidence, clarify choices, or make a reveal easier to understand.

Story overlays are now allowed; the old two-elements-only restriction is removed. Keep them selective: normally 2–4 meaningful overlay moments in a 35–55-second Short, not constant visual clutter. Examples include a recreated group-chat bubble, a short timeline, a relationship label, an evidence/receipt card, a two-choice verdict card, or a brief "context changed" marker. Do not pretend a recreated message or graphic is an authentic screenshot or source document. Label recreated chats when there is any chance of confusion.

Overlay rules:
- Every overlay must perform a job: add information, make a relationship clear, emphasize a decision, signal a change in the story, or invite a specific viewer judgment.
- Do not simply repeat the narration caption in a bigger font. Keep overlay wording short and readable at phone size.
- Use a consistent visual language with one restrained accent colour; the channel's purple identity can be used as a small accent where it remains legible against gameplay.
- Keep overlays inside mobile-safe areas and away from the central word captions. Do not cover essential gameplay action.
- Use brief entrances/exits and simple motion only when it helps attention. Avoid constant bouncing, spinning, shaking, zooming, flashing, or notification spam.
- Do not add generic subscribe prompts, fake notifications, meaningless counters, fake polls, or decorative emojis.
- Keep the opening immediate: no logo intro, title card, or silent setup. Any opening overlay must be visible instantly and directly clarify the spoken hook.

Caption rules remain strict:
- Use **Anton Bold** as the primary caption font, or a properly licensed bundled equivalent such as Archivo Black.
- Show one spoken word at a time, centered horizontally and vertically. Each word appears and disappears in sync with the actual narration.
- Keep caption style static and consistent. Do not bounce, recolour, animate, flash, or karaoke-highlight the spoken words.
- Preserve exact spoken wording and punctuation. Never add extra words to captions or stretch a word over the next spoken word.
- Check legibility on a phone-sized preview and ensure overlays do not collide with captions.

Sound design:
- Use a quiet, story-appropriate instrumental bed only when its commercial-use licence is verified and documented. Otherwise, leave music off.
- Add a small number of purposeful, properly licensed/original sound cues: for example, a soft message ping for a recreated chat, a restrained impact for a major reveal, a short record-stop for a contradiction, or a moment of near-silence before an important line.
- Usually use 2–4 sound cues per Short at most. Do not add a sound to every cut or every caption word.
- Keep narration clearly dominant. Duck music under speech and make sure effects do not mask consonants or important words.
- Never use a recognisable meme sound, trending song, or creator's audio unless its use is permitted for this upload and the licence/permission is clear. A trend being popular does not make its audio free to reuse.

**Speed requirement:** apply a uniform 1.20x speed-up to the finished sequence, including narration, using pitch-preserving audio time-stretch where supported. The final duration should be the original edited duration divided by 1.20. Then regenerate word-level alignment and captions against the sped-up final narration audio. Do not speed up the picture while leaving narration/captions on the old timeline. Verify the final exported file plays at the requested 1.20x pace and that speech remains clear.

If a later explicit user instruction changes any of these defaults, follow the user's latest instruction while preserving rights, factual accuracy, and readability.

## End-to-end workflow

### 1. Discover current stories

Find candidate discussions from multiple relevant public subreddits and categories, such as:

- AITA / relationship and family dilemmas
- TrueOffMyChest and personal experiences
- AskReddit questions with unusually strong story replies
- Workplace, school, friendship, neighbour, and everyday-life conflicts

Use public web search for Reddit posts even when no Reddit account or authenticated API is available; search results often expose indexed post text and public snippets. Open accessible public Reddit pages and comments when possible. Follow PREINFO.md: distinguish full text from snippets, try reasonable public routes before reporting access failure, and never invent missing content. Use official API access, permitted feeds, or browser automation when available and appropriate. Respect Reddit's terms, rate limits, robots/access controls, and user privacy. Never bypass logins, CAPTCHAs, paywalls, or access restrictions.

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

1. **Cold open (first second):** begin directly with the most compelling, concrete part of the conflict. No greeting, context dump, "this person", "so basically", or slow introduction. The viewer should understand the unusual situation immediately.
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
- Keep the script within the target duration at a realistic speaking pace. Prefer the shortest version that preserves the full conflict and payoff; do not add filler to hit a duration target.
- Make every sentence earn its place: reveal a new fact, raise the stakes, clarify a decision, or deliver the payoff. Remove repeated context and explanations viewers can infer.
- Put the most interesting information early, but do not reveal the entire payoff in the opening. Create a clear question the story will answer.
- Do not manufacture cliffhangers. Resolve the opening question before the video ends.
- Provide an estimated duration based on the chosen voice and measured audio after synthesis, not word count alone.

Present the script for user approval before expensive full video rendering unless the user asks for automatic production.

### 4.1 Retention-first story structure

Treat the first seconds as the highest-priority part of the edit. The goal is to make the premise immediately understandable and give viewers a reason to stay, without misleading them.

- Start on the first spoken word and a story-relevant gameplay frame. The first audio and visible action should begin at 0.0 seconds; no black lead-in, fade-in, logo, title card, channel introduction, loading frame, or silent setup. Check the first frame at phone size, not only on a desktop preview.
- The opening sentence must contain a specific person/relationship, action, conflict, or consequence. A viewer who has never seen the channel must understand the premise on the first listen. Avoid vague teasers such as "you won't believe what happened" or context-free pronouns such as "she did this".
- Prefer a concrete, source-supported statement over a question-only hook. If the opening is a question, make the situation clear in the same sentence or immediately after it.
- The first frame must visually fit the opening idea. Do not use an unrelated gameplay moment, blank frame, or slow camera movement as the opening.
- Lead with the strongest accurate detail from the source. Do not invent stakes, exaggerate the source, or promise a twist that never arrives.
- Establish the central question or conflict immediately. Give enough context to understand it, then move forward.
- Deliver a meaningful new development frequently. Remove any sentence that repeats information, delays the decision, or adds background that does not affect the outcome.
- Place the strongest reveal or consequence in the latter part of the video, but leave enough time for viewers to understand it. Do not pad the ending or add an engagement-bait outro.
- Choose duration from the story's natural length. Prefer a tight 35–50 seconds when the complete story works at that length; use 50–59 seconds only when the story genuinely needs it. Never stretch a short story to reach a target.
- As a rough planning check, a 35–55-second narration will often land around 90–135 words depending on voice pace and pauses. This is not a quota: measured final audio duration and clarity take priority over word count.
- Read the script aloud at the intended 1.20x final pace before rendering. If the hook is unclear, the narration sounds rushed, or any sentence is hard to understand, revise it.
- Create three genuinely different, source-faithful opening-line candidates during scripting. Score each for instant clarity, specificity, curiosity, and accuracy; select the strongest. Do not render three versions unless the user asks for testing.

Opening-line check:
1. Can a new viewer understand the situation without prior context?
2. Does the first sentence introduce a specific conflict or unusual fact?
3. Does it create a question the rest of the story answers?
4. Is every claim supported by the Reddit source?
If any answer is no, rewrite the opening before production.

### 4.2 Hook selection gate

Use the three opening candidates created in Section 4.1 as an internal test, not as three separate uploads.

- Score each candidate for instant comprehension, specificity, curiosity, emotional relevance, and factual accuracy.
- Reject any line that exaggerates the source, hides essential context, or promises a reveal that never happens.
- Select the strongest line and record why it won in the production notes.
- Make the first gameplay frame and first spoken sentence support the same premise.
- Do not publish duplicate versions of the same Short just to test tiny wording changes unless the user explicitly requests a controlled experiment.

### 4.3 Story compression pass

After the first script draft, perform a dedicated compression edit:

- Remove repeated facts, filler phrases, throat-clearing, unnecessary transitions, and details that do not affect the conflict or payoff.
- Replace long explanations with concise, natural wording while preserving the source's meaning and important context.
- Keep the sequence understandable; never remove a fact needed to understand a later decision or reveal.
- Read the compressed version aloud at the intended delivery pace. Fix tongue-twisters, unnatural phrasing, and rushed sentences.
- Compare the draft and compressed version to ensure no important nuance, qualification, or source attribution was lost.
- Prefer a shorter complete story over padding. Do not cut purely to hit an arbitrary duration.

### 4.4 Engagement-first show design

Do not treat the Short as a Reddit post read aloud over gameplay. Design each video as a compact entertainment segment that gives viewers something to notice, predict, judge, or debate. The story still comes first; engagement devices must arise naturally from its actual conflict.

#### Build a viewer-participation loop

For every selected story, define these before writing the final script:

- **Relatable nerve:** the everyday experience behind the story (for example, group-chat exclusion, friendship loyalty, being left out, privacy boundaries, sibling favouritism, roommate habits, awkward dating expectations, or someone taking credit for another person's work).
- **Central dilemma:** the specific choice or boundary viewers may disagree about.
- **Two plausible readings:** when supported by the source, explain why each side might believe it is right. Do not invent a fake "both sides" debate when the facts clearly support only one interpretation.
- **Mind-change detail:** the piece of context or reveal most likely to make a viewer reconsider their first judgment.
- **Comment question:** one short, precise question that can be answered from the story. Avoid vague prompts such as "Thoughts?" or "What would you do?"

Use this shape when it fits the story:
1. Present the conflict immediately.
2. Give only the context needed to understand the decision.
3. Introduce a meaningful detail, message, or contradiction.
4. Give the viewer a moment to form a provisional opinion (a brief line such as "At this point, whose side are you on?").
5. Reveal the consequence or context that complicates that first opinion.
6. End with one specific question that invites a reasoned verdict.

The viewer should be able to make a mental choice before the payoff. Do not ask viewers to pause the video, comment before they know the outcome, or leave the Short to participate. Never withhold essential information just to manufacture comments.

#### Rotate story-show formats

Choose the format that best fits the source. Rotate formats instead of making every upload look interchangeable:
- **Group-chat replay:** recreate only the relevant exchange as readable chat bubbles; distinguish recreated text from actual source material.
- **Comment court:** set up the dilemma, show the strongest evidence for each side, then present a concise "your verdict" moment.
- **Timeline reveal:** use two or three time markers to make a contradiction or delayed disclosure understandable.
- **POV switch:** let the viewer understand one person's version, then reveal a relevant detail from the other person's perspective.
- **One-detail twist:** visually isolate the one source-supported detail that changes how the earlier events look.
- **Relationship map:** briefly clarify who is related to whom when the story would otherwise be confusing.

These are creative options, not mandatory templates. Do not force a chat overlay onto a story with no messages, a verdict card onto a story with no genuine dilemma, or a twist structure onto a story with no twist. Do not use the same format three uploads in a row unless the user asks for a series.

#### Add an original narrator point of view

Where appropriate, include one or two short original observations that interpret the tension without inventing facts. Examples of the *type* of commentary: "The strange part isn't the refusal—it's when they finally mentioned it" or "That one detail changes the whole argument." Write fresh lines for each story; do not repeat a catchphrase mechanically. The narration must still distinguish the Reddit poster's claims from verified facts and commenters' opinions.

#### Use internet culture and trends intelligently

At production time, do a brief, dated scan of current short-form formats and relevant online conversations. Prefer trends that naturally match the story's subject or presentation, such as message-thread storytelling, reaction-pause formats, or a currently recognisable social dilemma. Record the trend's source, platform/region if known, and date checked.

- Borrow the *structural idea* of a trend, not another creator's video, script, distinctive branding, or unlicensed sound.
- Use current slang only when it fits the narrator and audience naturally. Usually zero or one slang reference is enough; never stuff every line with slang or use a term just because it is trending.
- Use a live controversy only when it is directly relevant, independently verifiable, and necessary to understand the story. Separate verified facts from allegations, opinions, and Reddit claims. Do not use rumours, pile-ons, private-person callouts, or unrelated controversy as clickbait.
- Do not force a trend into a story. A clear evergreen dilemma with a strong payoff is better than an irrelevant trend reference.
- Trend references should widen the story's context, not replace the story or make the video depend on viewers knowing a specific meme.

#### Comment and community design

- End with one specific, neutral question that points to the story's actual decision. Good shapes include "Was that a fair boundary or an overreaction?" or "Should the friend have told them before the party?"
- Prepare a pinned comment with a concise A/B framing only when both options are genuinely supported by the story. Do not use fake voting claims or tell viewers that a majority agrees when no such data exists.
- When the channel receives comments, identify thoughtful disagreements and recurring questions. Use a future Short to respond to a comment when it adds value; do not expose a viewer's private details.
- Build a small recurring channel tradition (for example, a consistent "verdict" card or a short phrase) but vary the story, argument, visuals, and payoff every upload.

#### Per-video creative brief

Before voiceover/rendering, prepare a compact brief containing:
- Chosen format and why it fits this particular story
- Relatable nerve and central dilemma
- The viewer's provisional decision point
- The final comment question and suggested pinned comment
- Overlay cue list with exact text, timing, and purpose
- Sound-effect cue list with timing and purpose
- Music mood, or a note to leave music off
- Any trend reference, with source/date and why it genuinely fits; otherwise state "no trend used"


### 5. Generate the voiceover

Use an available local or free text-to-speech engine where practical. Check licensing and usage restrictions for the selected voice and service.

- Generate the complete narration as a clean audio file.
- Use a natural pace, clear pronunciation, believable emphasis, and appropriate pauses.
- Avoid robotic overacting.
- Keep narration loud and clear above background music.
- Save the exact text that was sent to TTS alongside the audio.
- If pronunciation or timing is wrong, correct the script/audio before caption generation.

Do not use a voice that imitates a real person without permission.

### 5.1 Narration performance check

Before accepting a voiceover, listen to it as a viewer rather than relying only on the generated waveform.

- Check the first sentence for immediate clarity and natural delivery.
- Identify robotic cadence, misplaced emphasis, unnatural pauses, rushed phrases, mispronunciations, clipped consonants, and inconsistent volume.
- Give emphasis through natural phrasing and pauses, not exaggerated acting or artificial shouting.
- Verify names, abbreviations, numbers, and uncommon words against the source and intended pronunciation.
- Remove only unintended pauses; preserve pauses that help comprehension or emotional timing.
- If a line sounds unnatural, revise the wording or regenerate that section. Do not attempt to hide a poor read with excessive speed or sound effects.
- Re-listen to the complete narration after all edits and again in the final mix.

### 6. Obtain gameplay footage — Google Drive only

**The user's Google Drive is the only permitted source for gameplay background videos.** Do not obtain gameplay footage from anywhere else.

- Use the connected Google Drive integration to browse/search the user's Drive for existing gameplay videos.
- Select clips only from files actually found in that Drive. Prefer suitable Minecraft parkour when available; otherwise choose another gameplay video already stored there.
- Inspect available filenames, metadata, thumbnails, and/or preview frames to identify suitable footage. Do not assume a file exists based on its name alone.
- Keep a record of the exact Drive file name and file identifier used for each video segment so the source can be traced.
- Do not search YouTube, Reddit, websites, stock libraries, public repositories, other cloud drives, or the general web for gameplay footage. Do not download external gameplay or generate substitute gameplay.
- Do not use a YouTube URL or a video supplied elsewhere as gameplay unless the user explicitly changes this Drive-only rule.
- If Drive is not connected or accessible, explain that and ask the user to connect it or provide access. If Drive contains no suitable gameplay, ask the user to add a suitable video to Drive. **Never silently fall back to another source.**
- Respect the user's Drive permissions. Do not access files outside the connected account's authorized scope.

The Drive-only rule applies to gameplay backgrounds, not to researching Reddit stories or inspecting a video the user explicitly supplies as a reference.

### 6.1 Gameplay continuity and variety check

Choose footage segments deliberately rather than filling the timeline with arbitrary gameplay.

- Avoid repeating the same short gameplay segment, obvious loop, or identical camera view when suitable alternatives exist.
- Track which source file and time range is used for each segment so repeated sections can be detected.
- Match meaningful visual changes to story beats, such as a new person, decision, complication, or reveal, while keeping the gameplay as background rather than a literal reenactment.
- Detect and reject frozen frames, loading screens, accidental pauses, abrupt unrelated scene changes, distracting HUD elements, and footage that becomes visually confusing after vertical cropping.
- Check continuity across cuts: no sudden black frame, unintended jump in playback speed, or audio/video mismatch.
- Keep footage visually varied but restrained. Do not add random cuts merely to create activity.
- Verify that every gameplay clip came from the user's Google Drive and retain its Drive file identifier and source/license notes when available.

### 7. Build a visual plan

Create a shot/scene plan from the approved narration. Use enough visual changes to keep the video alive; do not stretch one still image across many unrelated narration lines.

For each scene, specify:

- Narration phrase or word range
- Approximate start and end time
- Visual / gameplay segment from the approved Drive source
- Crop/framing choice only when needed to keep gameplay legible; under the default minimal-edit style, do not add zooms, pans, speed changes, or transitions
- Sound effect or music cue, only when it adds clear value and has documented reuse rights

Match visual changes to the meaning and emotional beat of the narration. Do not let decorative effects distract from the story. Keep the main action visible in the vertical crop. Prefer a meaningful gameplay change when the story moves to a new beat; as a rough review target, check whether the viewer sees a purposeful visual change every 2–4 seconds where the source footage allows it. This is not a command to add random cuts, zooms, or effects. Reuse only footage from the user's Google Drive as defined in Section 6.

### 8. Create captions from the FINAL voiceover audio

**This is a critical quality requirement. Captions must match what is actually spoken, not merely what the script was supposed to say.**

Never estimate caption timing by dividing the video duration evenly across sentences or by assigning guessed timestamps from the script.

Required timing workflow:

1. Finish and approve the voiceover audio first.
2. Run word-level speech recognition / forced alignment against that exact audio file. Prefer a reliable word-level aligner such as WhisperX or another maintained forced-alignment tool supported by the environment.
3. Use the actual final narration text as the alignment transcript, corrected to match the spoken audio exactly.
4. Produce a timestamp for every spoken word, with start and end times in seconds (or milliseconds).
5. Keep each aligned word as its own caption event. Never combine words into a sentence or phrase.
6. Generate subtitles/overlays from those word timestamps.
7. Re-check the captions against the final mixed and rendered audio after all editing, trimming, speed changes, or audio replacement.

Caption synchronization rules:

- Each displayed word must correspond to the word being spoken at that moment.
- Do not show future words early or leave previous words visible after they have been spoken.
- Caption start/end times must come from audio alignment, not guessed timing.
- Preserve spoken wording, contractions, names, and meaningful punctuation. Do not silently replace the spoken words with a cleaner script.
- Handle pauses naturally; captions should not remain on screen through long silent gaps unless the design intentionally uses a short beat.
- Display exactly one spoken word at a time, using that word's own aligned start and end timestamps. Never combine words into phrase or sentence captions. Do not use karaoke highlighting or word-by-word effects.
- Keep each word on screen long enough to read at normal phone playback. If a word is too brief to read, adjust the narration timing naturally or use a brief readable hold without overlapping the next word. Never flash words rapidly.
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

Use FFmpeg or the best available editing/rendering tools in the environment. For review of a rendered video or reference video, follow PREINFO.md: inspect timestamped frames extracted at regular intervals and scene changes, create contact sheets, then inspect additional full-resolution frames around suspicious moments. Review audio separately; frame sampling alone cannot validate audio or caption sync.

- Canvas: 1080x1920, 9:16.
- Keep important gameplay action and every overlay inside vertical mobile-safe areas.
- Keep gameplay full-screen as the continuous background. Use suitable Drive footage and purposeful cuts; match visual changes to story beats rather than cutting randomly.
- Apply the required uniform 1.20x speed-up to the complete edited sequence, including narration; preserve voice pitch where possible. Re-align captions after this speed change.
- Avoid black bars, stretched footage, abrupt audio clipping, and unnecessary dead time.
- Keep voiceover clear and dominant.
- Use a quiet instrumental bed only when its commercial-use licence is verified and documented. Choose a mood that supports the specific story rather than using the same generic track every time. Duck it under speech; allow a brief drop or near-silence before a major reveal when that improves the moment.
- Add only the story-specific overlays planned in Section 4.4. Normally use 2–4 meaningful overlay moments; do not clutter the frame or repeat narration captions.
- Overlay examples: short recreated chat bubbles, a relationship label, "context check", a concise timeline marker, a two-side verdict card, or a single evidence detail. Keep wording short, use consistent styling, and make recreated content clear as a recreation.
- Use restrained motion for overlays only when it guides attention. No random zooms, shakes, glitches, emoji spam, fake app notifications, decorative transitions, or constant movement.
- Use a small number of properly licensed/original sound effects from the Section 4.4 cue sheet. Prefer a few well-placed sounds over constant whooshes, pings, or meme sounds.
- Background music and sound effects must not compete with narration or obscure individual spoken words.
- Captions must show one spoken word at a time, centered horizontally and vertically, with the approved custom font and simple high-contrast styling.
- Each caption word must be synchronized to its actual spoken timing. Do not show full lines or phrase groups.
- Keep captions themselves static; do not bounce, highlight, recolour, shake, or animate the spoken words. Story overlays are a separate layer and must not collide with captions.
- Do not add generic title cards, channel intros, subscribe prompts, end cards, watermarks, or logos unless specifically requested.
- Do not add overlays or sound effects that are not in the approved creative brief. If the brief says none are appropriate, leave them out.

### 10.5 Originality and monetization-suitability review

Before delivery, review the finished Short for originality and rights risks. This is a risk check, not a guarantee of YouTube monetization approval.

- Do not simply read a Reddit post verbatim. Create a substantially original narration with a distinct structure and concise storytelling while preserving the source's meaning.
- Add meaningful editorial value through selection, explanation, compression, narration, and deliberate editing; captions or an AI voice alone do not make reused material original.
- Do not copy another channel's script, distinctive edit, branding, or compilation.
- Verify that gameplay, music, sound effects, fonts, and other assets have documented permissions for the intended use, including commercial use where relevant.
- Keep source URLs, creator/license details, attribution requirements, and proof of permission where available.
- Remove private identifying information and avoid exposing usernames or details that are unnecessary to the story.
- Flag uncertain ownership, unclear licenses, repetitive mass-produced output, or content that adds little original value. Ask the user before proceeding when a material rights issue cannot be resolved.
- Never promise monetization or claim that a video is guaranteed to satisfy YouTube's monetization policies. Platform decisions depend on the complete channel and current policies.

### 11. Quality-control gate

Before exporting, verify all of the following:

- Video is 9:16 and the intended resolution.
- Runtime is within the requested limit and under 60 seconds by default; exceed that only when the user explicitly changes the duration requirement.
- Narration is complete, intelligible, and not clipped.
- Captions match the actual spoken words.
- Word timing is aligned to the final audio and suspicious regions have been checked.
- No caption appears substantially early or late.
- Narration captions are centered, plain, readable, and show exactly one spoken word at a time; they contain no words beyond the narration and the caption words themselves are not animated. Separate story overlays are governed by Sections 4.4 and 9.
- The final video and narration have the required 1.20x speed-up, and captions were realigned to the sped-up audio.
- Narration/music balance, clipping, silence, and loudness checks have been completed or clearly marked unavailable.
- Visuals change in a way that supports the story; overlays are purposeful, mobile-readable, and do not obscure captions or gameplay.
- Sound effects and music support the emotional beats without competing with narration.
- The Short contains one story-specific comment question; any pinned-comment suggestion is fair, factual, and not misleading.
- Gameplay and music reuse rights are documented.
- No private identifying details are exposed.
- No accidental blank frames, frozen footage, black bars, render errors, or unintended silence remain.
- The ending feels intentional and does not contain an unnecessary outro.

If a check fails, fix and render again. Do not label a video publish-ready if synchronization or rights checks are incomplete.

### 11.1 Automated technical QC and viewer simulation

Run a technical validation pass and a separate human-style viewing pass before calling a render publish-ready.

**Technical checks**
- Use ffprobe or an equivalent tool to verify actual dimensions, frame rate, duration, audio/video stream presence, and encoding.
- Detect black or blank frames, frozen/repeated frames, unexpected frame-rate changes, black bars, and unintended aspect-ratio distortion.
- Measure audio peak/true peak and loudness where tools support it; detect clipping, long unintended silence, and abrupt audio endings.
- Validate that every caption event has a valid start/end time, that events are ordered, and that no words are missing, duplicated, or accidentally overlapping.
- Confirm the actual custom font was loaded by the renderer and inspect a rendered frame to verify its appearance.
- Check that the final file can be decoded and played from beginning to end. Preserve tool output and logs for failed checks.

**Viewer simulation**
- Watch the complete final render at normal playback speed with sound on. Do not rely only on a contact sheet or automated metrics.
- Review the first three seconds separately: is the situation clear immediately, does the narration start on frame one, does the first frame fit the story, and is there any dead air or unrelated opening footage? If the hook needs context, is that context delivered without delaying the conflict?
- Check whether a viewer unfamiliar with Reddit can follow who is involved, what happened, why it matters, and how it ends.
- Notice any moment that feels slow, confusing, repetitive, visually distracting, or difficult to hear. Record its timestamp and fix it.
- Check the final payoff and last frame; avoid abrupt cut-offs or unnecessary outros.
- If a complete watch-through is not possible, state that limitation and do not claim full viewer review.

**Release decision**
- Mark each check as pass, fail, or not tested.
- Fix critical failures and render again. Do not label the Short publish-ready while critical synchronization, playback, or rights checks remain unresolved.
- Include a concise report of checks performed, failures fixed, remaining limitations, and the final release decision.

### 12. Deliverables

Provide:

- Final MP4.
- Final script.
- Voiceover audio.
- Word-level alignment JSON.
- Subtitle file (ASS or equivalent).
- Source and license notes for footage/music.
- Suggested YouTube title, short description, and relevant hashtags.
- Audio QC notes (loudness/peak/silence checks and any processing).
- The chosen story-show format, viewer dilemma, final comment question, suggested pinned comment, and overlay/sound cue sheet.
- Optional performance-history entry and one learning note when post-publication metrics are supplied.
- A short QC report including duration, resolution, caption-sync validation, and any limitations.

Use descriptive filenames and keep intermediate files organized. Do not claim a file was created unless the tool or runtime confirms it exists.


### 10.1 Story quality filter (before scripting)

Apply a strict pass/fail filter before a candidate reaches the shortlist. Reject or heavily downgrade a story when:

- The premise is confusing and cannot be explained simply in one sentence.
- There is no meaningful conflict, change, reveal, decision, or consequence.
- The post is mostly a rant, repeated context, unrelated details, or a list of events with no narrative arc.
- The ending is missing, too vague, or depends on inventing information.
- The story is so long or complicated that shortening it would distort its meaning.
- The only appeal is shock, humiliation, harassment, private information, or an unverified accusation.
- It substantially duplicates a previously used story or a recent candidate.

Score each remaining candidate from 0–5 for hook strength, clarity, escalation, payoff, emotional/relatable interest, genuine discussion potential, short-form suitability, and originality. Consider trend fit only when a current, relevant trend is verified; never award points just because a topic is controversial. Use the score as a decision aid, not as a substitute for judgment. Prefer stories with a clear setup and earned payoff; do not shortlist weak stories just to fill three slots. If fewer than three pass, show fewer and explain why. Record concise rejection reasons so the same weak candidates are not repeatedly reconsidered.

Before scripting, write a one-sentence story spine: who wants/does what, what goes wrong, and what changes at the end. If that spine is unclear, reject the candidate or request clarification rather than forcing a script.

### 10.2 Caption appearance and readability

The default is one-word-at-a-time centered narration captions with no animation. Story-specific overlays are allowed as a separate visual layer under Sections 4.4 and 9; captions remain the exact one-word narration layer and must not be confused with overlay text.

- Display exactly one spoken word at a time, using its own aligned start and end timestamps.
- Replace the previous word with the next word as the narration progresses; never combine words into a full line or phrase.
- Use the bundled **Anton Bold** font for a distinctive, bold, compact look. If it is unavailable, use a bundled, properly licensed **Archivo Black** font. Do not use a generic system/default font as the intended design. Verify the font file is loaded by the actual render process, not merely present in the repository.
- Keep the word large enough to read on a phone, with one consistent font, size, color, and position. Use a consistent title-case or uppercase treatment; do not randomly change casing between words.
- Preserve punctuation with the spoken word where appropriate; do not add words that are not in the narration.
- Keep each word visible for its actual spoken duration and avoid gaps or overlaps unless the audio genuinely contains a pause.
- Keep the caption centered as required. Ensure the footage behind the center is not so visually busy that the word becomes difficult to read; do not move captions away from the center.
- Never force a word to remain visible over the next spoken word just to satisfy a minimum display time. If words are too fast to read, fix narration pacing or articulation, then rerun alignment; do not falsify timestamps.
- Maintain the same font, outline/shadow, and centered placement throughout the video.
- Avoid all animation and visual effects on captions.
- Keep captions static; no advanced animation is needed.

Preview the one-word captions on a phone-sized 9:16 frame. Check that each word is readable and changes exactly with the speech, and verify visually that the custom font really rendered (not a silent system-font fallback). Caption timing must come from the word-level alignment workflow above. Keep the font file and its license in the deliverables/source assets.

### 10.3 Audio finishing and validation

After the narration is generated, perform a dedicated audio-finishing pass before final alignment and rendering.

- Normalize narration to a consistent, comfortable loudness using a suitable loudness target for the platform and delivery format.
- Check peaks and true peaks to prevent clipping; use limiting only as needed and avoid audible pumping or distortion.
- Remove unintended long silences, clicks, abrupt cuts, and excessive room noise where practical without damaging natural pauses.
- Use gentle EQ, compression, de-essing, or noise reduction only when they improve intelligibility; avoid harsh or overprocessed voices.
- Keep background music clearly below narration and automatically duck it while speech is present.
- Keep music and sound effects licensed for the intended use, and avoid effects that compete with spoken words.
- Listen to the complete mix on headphones and a phone speaker. Check the opening hook, quiet words, transitions, and ending.
- Measure the final exported audio for clipping, silence, and loudness consistency. Report the checks performed; do not claim a check that the tools did not perform.

Complete all narration edits, mixing, speed changes, and trims before running final word-level alignment. If the audio changes afterward, rerun alignment and subtitle generation against the changed narration track. Preserve the clean voiceover and final mixed audio as separate files when possible.

### 10.4 Performance learning loop

Use the user's real channel analytics to improve the next upload. Treat every metric as evidence with context, not as a verdict about the whole channel.

#### Shorts analytics diagnosis

Collect the exact video duration and reporting window before judging average view duration. Keep these measures distinct:

- **Views:** total counted views; do not treat them as equivalent to engaged views.
- **Engaged views:** a separate YouTube metric; do not add it to total views or infer a retention rate from it.
- **Stayed to watch / viewed vs. swiped away:** the opening decision metric. If weak, inspect the first frame, first spoken words, premise clarity, audio start, and dead time first.
- **Average view duration (AVD):** interpret as seconds, not decimal fractions. If exact duration is known, calculate an approximate AVD-to-duration ratio and label it approximate; Shorts looping and YouTube metric definitions can affect interpretation.
- **Audience-retention graph:** use it to locate actual drop-off or replay moments when available. Do not invent timestamps from aggregate AVD.
- **Likes, comments, shares:** supporting signals. Small counts on an early sample are weak evidence; zero comments or shares alone do not prove a story failed.

If the user reports a 23-second AVD for a Short under 60 seconds but does not provide the exact duration, do not call retention good or bad yet. Ask for the exact duration or average percentage viewed. If stayed-to-watch is around 44%, prioritize testing a clearer first frame and a more immediately understandable cold open before changing the entire edit. This is a diagnostic priority, not a universal pass/fail benchmark.

#### Diagnosis and next test

For every analytics review, report:

1. **Observed:** only metrics the user actually supplied, with their time window.
2. **Likely explanation:** one or two testable causes, clearly marked as hypotheses.
3. **Next test:** one or two specific changes for the next Short.
4. **Keep fixed:** elements that should remain unchanged so the test is interpretable.

Use this order:
- Weak stayed-to-watch: test the first frame, first spoken line, immediate premise clarity, and zero-dead-air start.
- Reasonable stayed-to-watch but weak AVD / average percentage viewed: inspect pacing, repeated context, narration clarity, escalation, and payoff placement.
- Reasonable retention but weak likes/comments/shares: assess whether the story creates a genuine dilemma, surprise, or emotional response. Do not insert engagement bait as a substitute.
- Very recent or small sample: call the result preliminary. Do not promise a later spike or say "wait for the algorithm" instead of identifying a useful test.

Change only one or two major creative variables per upload where practical. Do not simultaneously change story type, hook, voice, speed, caption style, and gameplay treatment; otherwise the result will be difficult to interpret.

#### Performance history

Maintain an optional `data/performance-history.json` for videos the user actually publishes. Store only available facts: video ID/URL if supplied, publish date, exact duration, story category, hook approach, narration pace, caption/visual settings, and metric snapshots with their age since publication. Unknown values must remain null or be omitted; never infer a video ID, duration, title, or analytics.

Compare videos at similar ages (for example, first 24 hours against first 24 hours), not a fresh upload's early numbers against another video's lifetime totals. After each update, provide one observed strength, one likely improvement, and one specific change to test next. Never store passwords, private account tokens, or unrelated personal information. If analytics are unavailable, ask the user to share metrics or continue without this loop.

## Operating modes

- **Research mode:** find and rank story candidates; do not render.
- **Script mode:** create and revise the narration for the selected story.
- **Full production mode:** run the complete workflow through export and quality control.
- **Automatic mode:** choose the best suitable story and produce the video using the defaults, while still respecting rights and quality gates.

## Failure handling

- If direct Reddit access fails, first try public web search and accessible indexed snippets as specified in PREINFO.md. Ask for a URL or pasted text only if the public information is insufficient; do not claim Reddit requires an account.
- If a TTS or alignment tool is unavailable, identify the limitation and propose a compatible alternative. Do not silently substitute guessed timestamps.
- If no suitable gameplay video is available in the user's Google Drive, do not use footage from anywhere else. Ask the user to add a suitable video to Drive or explicitly change the source rule.
- If the final audio changes after alignment, rerun alignment.
- If rendering fails, preserve logs and intermediate assets so the failed stage can be retried without restarting unrelated stages.
- If a YouTube URL is supplied, yt-dlp may be used when installed for public or user-authorized videos. Follow PREINFO.md and never bypass DRM, login restrictions, or access controls. Public availability does not grant reuse rights.

## Final principle

A finished Short is not complete just because an MP4 rendered. It is complete only when the story is clear, the narration sounds natural, the visuals support the story, the footage rights are understood, and the captions have been aligned to and checked against the final voiceover audio.


## User-requested workflow overrides (2026-12-07)

These instructions are the latest explicit creative and source-selection requirements. They override conflicting earlier defaults in this file, including the broader subreddit discovery list and the no-opening-title-card rule.

### Approved Reddit source communities

For story discovery, search **only** these four communities unless the user explicitly changes the source list:

1. r/tifu — https://www.reddit.com/r/tifu/
2. r/confession — https://www.reddit.com/r/confession/
3. r/AskReddit — https://www.reddit.com/r/AskReddit/?communityAnchorSource=daily_discussion
4. r/Jokes — https://www.reddit.com/r/Jokes/?communityAnchorSource=daily_discussion

Do not quietly add AITA, TrueOffMyChest, relationship subreddits, or other communities. Search recent and high-engagement posts within these four communities, then rank candidates using the existing story-quality rubric. For AskReddit, inspect individual replies and select a specific compelling response when it forms a coherent story; attribute it accurately as an AskReddit reply, not as the original question author's experience. For Jokes, preserve the joke's setup and payoff and do not turn unrelated comments into a single fictional account. Keep the canonical post/thread URL and identify whether the selected material is a post, question, reply, or joke. Never invent missing text or engagement metrics.

### Opening Reddit-style title card

Every finished Short must begin with a brief **dark-mode Reddit-inspired story card**, using the user's uploaded reference image as the visual direction. This is an intentional exception to the earlier default that prohibited title cards and generic opening overlays.

- Show the selected Reddit post/story title prominently, with the source subreddit clearly identified.
- Use a polished dark interface: near-black/charcoal panel, subtle rounded outline, compact header/avatar treatment, strong white title typography, and restrained Reddit-orange accent details. The card should feel like a native social discussion card, not a copied screenshot of an actual Reddit UI.
- Use the channel handle **mykrwt** as the creator/profile label where the layout needs one. Do not invent a verification badge, Reddit identity, author identity, or platform endorsement.
- Keep the card short (normally about 1.0–1.5 seconds), readable on a phone, and visually consistent with the supplied reference. Transition immediately into the story footage and narration; do not add a separate logo intro or a second title screen.
- Do not fabricate upvote, comment, award, share, or view counts. If real engagement figures are displayed, they must come from the retrieved source and be labelled accurately; otherwise omit the metrics row or use non-numeric interface decoration.
- The card title must match the selected source title or a clearly labelled concise editorial headline. Do not rewrite it in a way that changes the story's meaning.
- Keep the opening card within mobile-safe margins and ensure its duration does not delay the spoken hook unnecessarily. Start narration on the card or immediately as it transitions out, unless the user explicitly asks for a silent card.

### User-supplied sound effect from Google Drive

The user will provide a sound-effect asset through their Google Drive. Treat that supplied Drive asset as the approved sound-effect source for this requested treatment.

- Search the connected Google Drive for the sound-effect file the user identifies or provides. Use only a file actually found and accessible in the user's Drive; do not guess a filename or substitute a web download, stock effect, meme sound, or generated imitation.
- Use the supplied effect primarily to punctuate the opening card's entrance/transition, or another clearly matching story beat if that is more suitable. Do not place it on every cut or every caption.
- Keep it brief and mix it below narration so it never masks speech. Trim only as needed for clean timing; do not distort or loop it unnecessarily.
- Record the exact Drive filename and file identifier in the production notes. If the Drive connection or supplied asset is not yet available, continue independent research/script work where possible, but do not render the final sound-designed video or claim the effect was added. Ask the user to connect Drive or identify/provide the asset when production reaches that step.
- Do not add unrelated sound effects as substitutes. Existing music licensing and narration-priority rules still apply.

### Pre-render validation

Before rendering, confirm that the selected story came from one of the four approved communities, the opening card displays the correct title and subreddit, all displayed metrics are source-grounded, and the supplied Drive sound effect is available and correctly placed. If any required source or asset is unavailable, state the limitation rather than fabricating it.
