# claude-video-skills

Video-editing skills for Claude Code. Open this repo in a Claude Code session and the skills in `.claude/skills/` load automatically.

## Included skills

| Skill | What it does |
|---|---|
| ffmpeg-skill | Cut, join, reframe, speed, captions, loudness, exports (local FFmpeg) |
| rough-cut | Remove dead air and bad takes from talking-head video |
| b-roll | Find free stock B-roll and insert cutaways |
| motion-graphics | Plan and make motion graphics |
| storyboard | Review storyboard for motion graphics |
| hyperframes, hyperframes-cli, hyperframes-registry | Make videos from HTML |
| media-use, slideshow, style-sampling, figma | HyperFrames helpers |
| remotion-to-hyperframes, reverse-any-video | Convert or rebuild existing videos |
| agent-wrapped | Personal "Wrapped" video |

## Not included (too big)

`video-shotcraft` (~100 MB). Install it with:

```bash
git clone --depth 1 https://github.com/Vincentwei1021/video-shotcraft ~/.claude/skills/video-shotcraft
```

## Needs

Node 16+, Python 3.10+, FFmpeg 6.1+. Some skills may want free API keys (stock sites, transcription). GPU-only tools (matting, audio generation) won't run in a cloud session.

## Use it everywhere

Copy to your personal skills folder:

```bash
cp -r .claude/skills/* ~/.claude/skills/
```
