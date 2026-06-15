# YouTube SEO for Claude Code

Free AI-powered YouTube SEO toolkit by [getseo.pro](https://getseo.pro). Audit videos with real YouTube data, optimize titles and descriptions, generate tags, and build content strategy — all without leaving your editor.

## Install

```
/plugin marketplace add getseohq/youtube-seo-plugin
/plugin install youtube-seo
```

## Skills

### `/youtube-seo:youtube-audit <url>`
Full YouTube SEO audit with real data — title, description, tags, and engagement scored with actionable fixes.

```
/youtube-seo:youtube-audit https://youtube.com/watch?v=dQw4w9WgXcQ
```

### `/youtube-seo:youtube-optimize <url or topic>`
Get optimized title options, a ready-to-paste description, and a full tag list.

```
/youtube-seo:youtube-optimize https://youtube.com/watch?v=dQw4w9WgXcQ
/youtube-seo:youtube-optimize how to do keyword research for beginners
```

### `/youtube-seo:youtube-tags <url or topic>`
Generate an optimized 12–15 tag list ready to paste into YouTube Studio.

```
/youtube-seo:youtube-tags how to make coffee at home
/youtube-seo:youtube-tags https://youtube.com/watch?v=dQw4w9WgXcQ
```

## Agent

### `youtube-strategist`
Full channel audit and content strategy agent. Audits multiple videos, identifies patterns, and builds a 30-day action plan. Invoke from `/agents` or ask naturally:

> "Audit my YouTube channel and tell me what to fix"
> "Build a YouTube content strategy for my cooking channel"

## Natural language

Skills activate automatically:

- "Audit this YouTube video for SEO: youtube.com/watch?v=..."
- "What tags should I use for a video about keyword research?"
- "Rewrite the title and description for this YouTube video"
- "Generate YouTube tags for: how to lose weight fast"

## Powered by real data

Unlike generic AI tools, this plugin calls the [getseo.pro](https://getseo.pro) API to fetch real YouTube data — actual view counts, like ratios, subscriber counts — and scores your video against real benchmarks.

- Website: [getseo.pro](https://getseo.pro)
- Issues: [github.com/getseohq/youtube-seo-plugin/issues](https://github.com/getseohq/youtube-seo-plugin/issues)
