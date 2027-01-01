**EN** | [RU](README.ru.md)

# AI video production workflow: from script to voiceover

[← Back to Helpers](../../README.md) · [AI Video Generation](../video-generation/README.md) · [AI Video Editing](../video-editing/README.md)

A multi-tool workflow for producing original short films, educational clips, Shorts, Reels and product explainers. Each stage has a distinct output; the tools can be used manually without an automated integration.

## Toolchain

| Stage | Tool | Purpose | Output |
| --- | --- | --- | --- |
| 1. Script | [Claude](https://claude.ai/) | Develop a story, narration, shot list and prompts | Script and storyboard |
| 2. Images | [Google Nano Banana](https://deepmind.google/models/nano-banana/prompt-guide/) | Generate visual references and storyboard frames | Consistent still images |
| 3. Motion | [Kling AI](https://kling.ai/explore/kling_ai_video_generator_from_image) | Animate each approved frame with subject and camera movement | Individual video clips |
| 4. Voice | [ElevenLabs](https://elevenlabs.io/text-to-speech) | Turn narration into speech | Voiceover audio |
| 5. Assembly | [FFmpeg / other editing tools](../video-editing/README.md) | Trim, synchronize, mix and add captions | Finished video |

## Character continuity

A common failure is visual drift between shots, even when each shot looks good on its own.

1. Create a reference sheet for the original character: face from multiple angles, clothing, accessories and full-body proportions.
2. Keep a short character description, palette, location and lighting notes in a shared style guide.
3. Attach the same approved reference image(s) to every relevant image prompt; explicitly identify which character they describe. Use additional angles when useful.
4. Approve still frames side by side before animating. Check face, hairstyle, costume, props, geography, light and shot direction.
5. Animate the approved frames in Kling; use reference or start/end-frame options when supported by the selected model. Keep motion simple initially and regenerate drifting shots.
6. Reuse an approved last frame when it makes sense for the next shot; avoid repeatedly using only generated frames as references, since errors can accumulate.

A reference improves continuity but does not guarantee identity preservation. Use images and voices you own or have permission to use.

## Example: 15-second educational Short

Topic: [educational topic].

Add readable code or interface overlays in the editor rather than relying on generated text. Adjust the script to the actual voiceover duration.

### Claude: script prompt

```text
Write a 15-second vertical educational video about [topic].
Create three shots of roughly five seconds each.
Return a timed shot list with narration, framing, character
action, image prompt, motion prompt and asset notes per shot.
Use one original character and a consistent location and outfit.
Keep the narration short and factually accurate.
```

### Nano Banana: still-frame prompt

Attach the approved character reference to the request.

```text
Use the attached reference as Alex's identity and wardrobe guide.
Create a 9:16 cinematic still of Alex at a laptop in a warm,
minimal office. Medium shot, soft natural side light.
Preserve facial features, hairstyle, navy shirt and desk layout.
Shot 1: [opening action].
No embedded captions; keep room for overlays.
```

For shots 2 and 3, change only framing and action as appropriate, while retaining the same reference and fixed visual descriptions.

### Kling: image-to-video prompt

```text
Animate the supplied approved frame. A gentle camera push-in;
Alex blinks and looks toward the laptop. Natural subtle motion,
stable face, consistent clothing and background, no scene change.
```

### ElevenLabs: narration

Use the narration from the shot list as text-to-speech input. Select a voice you are authorized to use, check pronunciation (especially technical terms), and export the audio. Generate a full read for consistent pacing or individual lines for more timing control.

### Final assembly checklist

- Keep a project folder with the script, reference sheets, prompts, frames, clips and voiceover.
- Align footage with narration; shorten pauses and cut on meaningful changes.
- Add captions and technical overlays in post-production.
- Check visual continuity, audio intelligibility, pacing, text legibility and export aspect ratio (9:16 for this example).
- Review the services' current limits, costs, privacy policies, commercial-use terms and platform disclosure requirements before publishing.

## AI content workflow dashboard (event announcement)

A public Threads post advertised a demonstration of an AI content workflow and a free live class titled **Your 2027 AI Business Dashboard** on Luma, scheduled for January 10, 2027 at 6 PM Eastern Time. The announcement attributes the session to `karima.digital`. The available screenshot did not include a complete registration URL; availability, agenda and event details were not independently verified.

The general concept is a dashboard that organizes content production and keeps the stages of a workflow visible, rather than a standalone AI model. The announcement does not establish specific features, integrations or implementation details. The registration link is omitted rather than guessed.

## Sources

- Inspiration: Threads post by [@kedvi.studio](https://www.threads.com/@kedvi.studio) and continuity tip by [@artem.ai_reels](https://www.threads.com/@artem.ai_reels), supplied as a screenshot; links lead to profiles, not the exact post.
- [Anthropic — Claude for Creative Work](https://www.anthropic.com/news/claude-for-creative-work).
- [Google DeepMind — Nano Banana prompt guide](https://deepmind.google/models/nano-banana/prompt-guide/), including consistent subjects and reference images.
- [Kling AI — image-to-video workflow](https://kling.ai/explore/kling_ai_video_generator_from_image).
- [ElevenLabs — text-to-speech](https://elevenlabs.io/text-to-speech).

The prompts, example and final editing stage are practical additions to the original idea; this exact pipeline has not been tested end to end.
