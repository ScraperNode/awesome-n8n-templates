# Download Public Video Audio and Generate Timed SRT Subtitles

## Description

**Who's it for:** Content creators, video editors, podcast producers, and social media automation teams who need accurate timestamped SRT or VTT captions from public YouTube, TikTok, Instagram Reels, X, or Facebook videos without running local `yt-dlp` or `ffmpeg` workers.

**What it does:**
1. Takes any public video URL via a Set node (easy to swap for a Webhook, Airtable, or Google Sheets trigger).
2. Calls the `/v1/video/download` HTTP endpoint to extract a hosted MP3 audio file.
3. A long video answers `processing` first: the workflow waits and asks again until the file is ready.
4. Passes the returned audio URL to `/v1/subtitles/generate` to generate ready-to-publish timestamped SRT captions.

## Setup

1. Import `workflow.json` into n8n (**Workflows > Import from File**).
2. Create an n8n **Header Auth** credential (`Authorization: Bearer YOUR_API_KEY`) and attach it to both HTTP Request nodes (no hardcoded secrets are included in this template).
3. Click **Execute workflow** to test with the included public sample URL, then wire the SRT output to Notion, Google Drive, Slack, or your CMS.
