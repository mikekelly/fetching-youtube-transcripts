# fetching-youtube-transcripts

A Claude Code skill for fetching YouTube video transcripts using [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api).

## Features

- Fetch transcripts with language preference
- List available transcripts for a video
- Find manually created vs auto-generated transcripts
- Translate transcripts to other languages
- CLI usage with multiple output formats (JSON, text, SRT, VTT)
- Error handling for common failure cases

## Installation

### Using skill manager

```
/managing-skills install mikekelly/fetching-youtube-transcripts
```

### Manual installation

Clone to your Claude Code skills directory:

```bash
git clone https://github.com/mikekelly/fetching-youtube-transcripts.git ~/.claude/skills/fetching-youtube-transcripts
```

## Prerequisites

Install the Python library:

```bash
pip install youtube-transcript-api
```

## Usage

The skill is automatically invoked when you ask Claude Code to fetch YouTube transcripts, extract video captions, or process YouTube content.

Example prompts:
- "Fetch the transcript for this YouTube video: https://youtube.com/watch?v=..."
- "List available languages for this video's transcript"
- "Get the transcript and translate it to Spanish"
- "Extract the transcript text for summarization"

## License

MIT
