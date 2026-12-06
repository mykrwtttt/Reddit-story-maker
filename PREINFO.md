# Pre-Info for AI Agents

Read this file before starting the Reddit Story Maker workflow. These notes prevent avoidable tool misunderstandings. Use the tools actually available in the current environment; do not claim a capability was used unless it was.

## 1. Reddit access does not automatically require an account

Do not stop just because an authenticated Reddit API, Reddit login, or Reddit account is unavailable.

- Search the public web for Reddit posts using search engines. Search results often expose Reddit titles, snippets, indexed post text, and links without login.
- Open the public Reddit result directly when possible. Read the accessible post text and relevant public comments if available.
- Try reasonable public access routes (search result, canonical Reddit URL, and publicly indexed copies/snippets) before reporting that Reddit is inaccessible.
- A search snippet is not the same as the full post. Clearly distinguish what was actually read from what was only visible in a snippet.
- If Reddit blocks or limits direct access, continue using the information genuinely available from public search results. Ask for a user-provided URL or pasted text only when the available material is insufficient to make a faithful story.
- Never invent missing post details, comments, scores, dates, or engagement metrics. Label unavailable information honestly.
- Do not bypass logins, CAPTCHAs, paywalls, rate limits, or other access controls. Respect Reddit terms, privacy, and deletion requests.

**Correct behavior:** “The Reddit page itself did not load, but public search results show the title and part of the post. I can use only that visible information, or you can provide the full text.”  
**Incorrect behavior:** “I cannot access Reddit because I do not have a Reddit account” without trying public search.

## 2. YouTube videos and yt-dlp

The user may provide a YouTube URL or make an accessible video available. When yt-dlp is installed and appropriate, it may be used to inspect or download videos that are publicly accessible or that the user owns / is authorized to use.

- Check whether yt-dlp is installed before relying on it. If not, explain the limitation and use another permitted method.
- Prefer metadata and a low-resolution / limited preview for initial inspection when a full download is unnecessary.
- Download only content that is public or that the user has permission to access and reuse. Publicly viewable does not mean licensed for reuse or monetization.
- Do not use yt-dlp to bypass DRM, paywalls, private-video restrictions, login requirements, or other access controls.
- Respect the video's license, creator permissions, platform terms, and applicable copyright rules. Keep source URL, creator, license/permission basis, and attribution requirements with project assets.
- If a video is only being analyzed as a reference, do not imply that it is safe to include in the finished Short.
- If a user supplies their own video, treat it as authorized for the requested editing unless there is a clear reason not to.

Example checks (adapt to the actual environment):
- `yt-dlp --version`
- `yt-dlp --dump-single-json "VIDEO_URL"`
- `yt-dlp -f "bv*[height<=720]+ba/b[height<=720]" -o "input.%(ext)s" "VIDEO_URL"`

Do not assume these commands will work in every runtime; inspect errors and fall back appropriately.

## 3. Analyze videos by extracting frames, not by pretending to watch them

For video quality review, do not rely only on a single video preview or a vague claim that the whole video was watched. Extract representative frames and inspect them systematically.

Recommended workflow:

1. Read video metadata first: duration, dimensions, frame rate, codec, and audio presence.
2. Extract frames at scene changes and at regular intervals (for example, every 1–2 seconds for a short video). Use FFmpeg when available.
3. Build contact sheets so the whole sequence can be reviewed quickly, while retaining timestamps for every frame.
4. Inspect the contact sheets for continuity, composition, character/object consistency, visual quality, pacing, blank/frozen frames, and abrupt scene changes.
5. Extract additional frames around suspicious or important moments at a denser interval. Inspect individual frames at full resolution when details matter.
6. Review audio separately: listen to the audio or inspect its waveform / loudness and compare it with narration and captions. Frame analysis alone cannot verify audio or caption synchronization.
7. For caption synchronization, compare the actual final audio with word-level alignment timestamps and inspect selected rendered frames around caption boundaries.
8. Record the sampling interval and any limitations. Do not claim every frame was inspected unless every frame really was.

Example FFmpeg approaches (adjust paths and parameters):
- Metadata: `ffprobe -v error -show_streams -show_format -of json input.mp4`
- Regular samples: `ffmpeg -i input.mp4 -vf "fps=1" frames/frame_%04d.jpg`
- Scene-change samples: `ffmpeg -i input.mp4 -vf "select='gt(scene,0.25)',showinfo" -vsync vfr frames/scene_%04d.jpg`
- Contact sheet: use FFmpeg's `tile` filter or an image tool to assemble timestamped samples.

For a 45–60 second Short, inspect enough frames to cover the entire timeline, not just the opening and ending. Increase sampling around fast cuts, motion, transitions, and any suspected rendering defects.

## 4. Keep the workflow practical

- Try the simplest available public method before declaring a source or tool unavailable.
- Do not ask the user to do work that the environment can reasonably do itself.
- Do not stop the whole workflow because one access route fails; try a permitted alternative and explain any remaining gap.
- Never fabricate tool output, downloaded files, video inspection, licenses, or analytics.
- If a dependency is missing, identify the exact missing dependency and continue with any independent steps that remain possible.
