# CloudHopper Week 1: AI Content Generator 🦗

**Transform real development experiences into polished YouTube content** - automatically generate titles, thumbnail prompts, and complete scripts from your actual build notes.

Part of the [CloudHopper series](https://github.com/yourusername/cloudhopper) - building 52 AI apps in 52 weeks with radical transparency.

---

## What This Does

Takes your **real development journey** and turns it into ready-to-use YouTube content:

**Input (Google Sheets):**
- `idea` - Brief description of what you built
- `script_details` - Raw notes about what actually happened (problems, AI interactions, funny moments, costs)

**Output (Automated):**
- 3 video title options (45-60 chars, optimized for clicks)
- 3 thumbnail prompts featuring Hopper the grasshopper (ready for Kling AI)
- Complete YouTube script following CloudHopper structure with timestamps
- Google Doc with everything formatted and ready to edit
- Gmail notification when processing completes

**Key Philosophy:** No made-up problems. The AI uses ONLY the real details you provide from your actual build experience. Authentic content, not fabricated drama.

---

## Features

✅ **Dual AI Support** - Switch between Claude API (production quality) and Ollama (free testing)  
✅ **Batch Processing** - Process multiple video ideas one at a time with error tolerance  
✅ **Hopper Integration** - Thumbnail prompts automatically include your mascot  
✅ **CloudHopper Brand Voice** - Baked-in prompts maintain consistency  
✅ **Google Docs Output** - Full formatted document with idea, journey notes, titles, thumbnails, and script  
✅ **Status Tracking** - Auto-updates Queue from "queued" → "optimized"  
✅ **Configuration Engine** - Toggle between Claude/Ollama with one setting  

---

## Quick Start

### Prerequisites

1. **n8n instance** (self-hosted or cloud)
2. **Google Workspace** account (Sheets + Docs)
3. **Claude API key** ([get one here](https://console.anthropic.com/)) OR
4. **Ollama** installed locally ([installation guide](https://ollama.ai))
5. **SMTP** credentials for Gmail notifications

### Installation

1. **Create Google Sheets Spreadsheet**
   
   Create two tabs:
   
   **Queue Tab:**
   ```
   | id | idea | script_details | status |
   |----|------|----------------|--------|
   | 1  | AI chatbot using Claude | Getting started was... | queued |
   ```
   
   **Optimized Tab:**
   ```
   | title1 | title2 | title3 | thumbnail1 | thumbnail2 | thumbnail3 | google_doc_link | script_preview |
   |--------|--------|--------|------------|------------|------------|-----------------|----------------|
   ```

2. **Create Google Docs Folder**
   
   Create a folder called "CloudHopper Scripts" in Google Drive

3. **Import Workflow**
   
   ```bash
   # In n8n:
   # Workflows → Import from File → Select CloudHopper_Week_1_AI_Content_Generator_SANITIZED.json
   ```

4. **Configure Credentials**
   
   You'll need to set up:
   - Google Sheets OAuth2 (3 nodes)
   - Google Docs OAuth2 (2 nodes)
   - Anthropic API (HTTP Header Auth)
   - SMTP (for Gmail notifications)

5. **Update Placeholders**
   
   In the imported workflow, find and replace:
   - `YOUR_GOOGLE_SHEETS_ID` - Your spreadsheet ID
   - `YOUR_GOOGLE_DOCS_FOLDER_ID` - Your scripts folder ID
   - `your-email@example.com` - Your email address
   - All credential IDs with your actual credentials

6. **Configure AI Provider**
   
   In the **"Configuration Engine"** node:
   ```json
   {
     "use_ollama": false  // true = Ollama, false = Claude
   }
   ```

---

## How It Works

### Workflow Architecture

```
Manual Trigger
    ↓
Configuration Engine (set use_ollama flag)
    ↓
Read Queue Tab (status="queued")
    ↓
Filter Queued Items
    ↓
Split Into Batches (process 1 at a time)
    ↓
Use Ollama? (IF node - check configuration)
    ├─ TRUE → Prepare Ollama Prompt → Ollama API → Parse Ollama Response
    └─ FALSE → Prepare Claude Prompt → Claude API → Parse Claude Response
    ↓
Create Google Doc (empty doc with title)
    ↓
Format Doc Content (build formatted content)
    ↓
Update Document (add all content)
    ├─ Format for Optimized Sheet
    └─ Format for Queued Sheet
    ↓
Append to Optimized Tab
    ↓
Update Queue Status (mark as "optimized")
    ↓
Merge & Loop (back to Split Into Batches if more items)
    ↓
Send Gmail Notification (when complete)
```

### The Prompt Strategy

The workflow uses the same prompt for both Claude and Ollama:

**Key Instructions:**
- Use ONLY the problems/moments mentioned in `script_details`
- DO NOT invent technical issues
- DO NOT make up debugging stories
- Keep authentic voice (frustrated = say frustrated, easy = celebrate it)
- Feature Hopper the grasshopper in ALL thumbnail prompts

**CloudHopper Content Structure:**
1. Hook (15s) - Show working result, tease challenge
2. Problem (15s) - Why you built this
3. Stack Overview (30s) - Tech + real costs
4. Build Walkthrough (75s) - Real journey with actual details
5. Demo + Reality Check (30s) - Good/Bad/Ugly assessment
6. CTA (15s) - GitHub, newsletter, next week teaser

---

## Usage

### 1. Document Your Build

While building, take notes in `script_details`:

```
Getting started was smooth with no major issues. I had to revisit Claude a few times to fix workflow issues like missing nodes that shouldve been included. During testing I was burning Claude tokens when I shouldve started with Ollama since it's free, not the best but great for testing. During creation I noticed that my original idea for having a "brain dump" column in google docs didnt make a lot of sense. What I had in brain dump was taken by AI and a script was created, great! But the AI made up a ton of things that either didn't happen or just plain lies. My channel is based on real experience not fantasy to get clicks. I swapped from "brain dump" to an "idea", and "script_details" columns. This allows me to state what we built and my entire experience while developing. The thumbnail prompts were great but needed to be updated with what the CloudHopper mascot looks like and hopper wasnt included in the thumbnail when he should be there to super interesting but still useful for creators. You build a thing and you lack  the words to build a script, titles, or thumbnails. This app solves that problem but make sure to always review the script and add your own personal touch before using it.
```

### 2. Fill Queue Sheet

Add a row to the Queue tab:
- **id**: `1`
- **idea**: `"Content Creator AI workflow that takes an idea and a rough script from a google sheet and turns it into something that can be used for videos"`
- **script_details**: `[paste your actual dev notes]`
- **status**: `queued`

### 3. Run Workflow

Click "Execute Workflow" in n8n

### 4. Review Output

Check the **Optimized** tab for:
- 3 title options
- 3 thumbnail prompts (with Hopper!)
- Google Doc link
- Script preview

Open the Google Doc to see the complete formatted output with your original notes, all generated content, and full script.

---

## Cost Analysis

### Per Video Idea:

| Provider | Cost | Speed | Quality | Best For |
|----------|------|-------|---------|----------|
| **Claude Sonnet 4** | ~$0.10 | 2-3s | Production-ready | Final content |
| **Ollama (llama3.2)** | $0.00 | 5-15s | Good for drafts | Testing/iteration |

### Monthly Estimates:

- **10 videos/month with Claude:** ~$1.00/month
- **52 videos/year with Claude:** ~$50/year
- **Unlimited with Ollama:** $0 (uses your hardware)

**Pro Tip:** Use Ollama during iteration, switch to Claude for final output.

---

## Configuration Options

### Switching Between Claude and Ollama

In the **"Configuration Engine"** node, update:

```json
{
  "use_ollama": true   // Use Ollama (free, local)
}
```

or

```json
{
  "use_ollama": false  // Use Claude (paid, cloud)
}
```

### Ollama Setup (If Using)

```bash
# Install Ollama
curl https://ollama.ai/install.sh | sh

# Pull a model
ollama pull llama3.2

# Verify it's running
curl http://localhost:11434

# For Docker deployments, update Ollama API URL in workflow:
# Change from: http://localhost:11434
# To: http://ollama:11434  (if using docker-compose)
```

### Email Configuration

Update the **"Send email"** node:
- **From Email:** `your-email@example.com`
- **To Email:** `your-email@example.com`

---

## Troubleshooting

### "JSON parameter needs to be valid JSON"

**Issue:** Claude API node showing JSON error  
**Fix:** Use "Specify Body" → "Using JSON" mode, then reference `={{ $json.claudeRequest }}`

### "Unexpected token" in Parse Response

**Issue:** Claude/Ollama wrapping JSON in markdown  
**Fix:** Parser nodes already include markdown stripping:
```javascript
.replace(/```json\n?/g, '')
.replace(/```\n?/g, '')
.trim()
```

### Empty Google Docs

**Issue:** Doc created but no content  
**Fix:** Make sure "Update a document" node comes AFTER "Format Doc Content"

### Ollama Connection Refused

**Issue:** Can't connect to Ollama API  
**Fix:**
- Check Ollama is running: `ollama list`
- Verify URL matches your setup (localhost vs ollama in docker)
- Check firewall/network settings

### Workflow Stops at Split Into Batches

**Issue:** Infinite loop or workflow doesn't progress  
**Fix:** Make sure "Merge" node connects back to "Split Into Batches" input properly

---

## 🎨 Customizing for Your Brand

**This workflow is configured for CloudHopper.** To adapt it for your channel:

### 1. Update Brand Identity

In both **"Prepare Claude Prompt"** and **"Prepare Ollama Prompt"** nodes, replace:

```javascript
// FIND:
Brand Identity:
- Mascot: Hopper the grasshopper (bright green, expressive, active)
- Colors: Bright green + sky blue
- Vibe: Enthusiastic explorer documenting the real journey

// REPLACE WITH:
Brand Identity:
- Mascot: [Your mascot/character]
- Colors: [Your brand colors]
- Vibe: [Your brand personality]
```

### 2. Update Channel Name & Voice

```javascript
// FIND:
You are a YouTube scriptwriter for CloudHopper, a channel about building AI apps

// REPLACE WITH:
You are a YouTube scriptwriter for [YourChannel], a channel about [your niche]
```

Update the brand voice:
```javascript
// FIND:
Brand Voice:
- Enthusiastic but not hype-y
- Brutally honest (show what breaks, what costs money, what frustrated you)
- Educational (teach while entertaining)
- No BS - never make up technical details

// REPLACE WITH:
Brand Voice:
- [Your tone 1]
- [Your tone 2]
- [Your tone 3]
- [Your unique approach]
```

### 3. Modify Content Structure

**Current CloudHopper structure:**
1. Hook (15s) - Show working result
2. Problem (15s) - Why you built this
3. Stack Overview (30s) - Tech + costs
4. Build Walkthrough (75s) - Real journey
5. Demo + Reality Check (30s) - Good/Bad/Ugly
6. CTA (15s) - GitHub, newsletter, next week

**To customize:**
- Adjust timings to match your video length
- Add/remove sections
- Reorder based on your format
- Update CTA to your links

### 4. Key Nodes to Update

These nodes contain CloudHopper-specific content:

- ✏️ **Prepare Claude Prompt** - Full prompt with branding
- ✏️ **Prepare Ollama Prompt** - Full prompt with branding  
- ✏️ **Format Doc Content** - Footer text
- ✏️ **Send email** - Email subject/body

**Pro tip:** Use Find & Replace in your code editor:
```bash
# Open the JSON file and replace:
"CloudHopper" → "YourChannelName"
"Hopper the grasshopper" → "Your mascot"
"bright green + sky blue" → "your brand colors"
```

---

## Customization Ideas

### Change Script Structure

Edit the prompts in **"Prepare Claude Prompt"** or **"Prepare Ollama Prompt"** nodes:
- Adjust section timings
- Add/remove content sections
- Change tone/voice

### Add More Output Fields

1. Update Claude prompt to generate additional fields
2. Add fields to **"Format for Optimized Sheet"** node
3. Add columns to Optimized tab in Google Sheets

### Batch Processing

Change batch size in **"Split Into Batches"**:
- Current: `1` (safest, error-tolerant)
- Faster: `5` (processes 5 at once, less error-tolerant)

### Custom Brand Voice

Update the brand voice section in both prompt nodes:
- Add your specific phrases
- Include examples of your style
- Reference your specific audience

---

## Good/Bad/Ugly Assessment

### ✅ Good
- Actually works - turns real notes into usable content
- Saves hours per video
- Cost-effective (~$0.10/video with Claude, free with Ollama)
- Error-tolerant (skips failed items, keeps going)
- Authentic content based on real experiences
- Hopper appears in all thumbnails

### ⚠️ Bad
- Initial setup has credential wrangling
- Claude sometimes wraps JSON in markdown (parser handles it)
- Ollama quality is noticeably worse than Claude
- Google Sheets formatting can cause filter issues

### 💀 Ugly
- No retry logic if Claude API is down
- Email HTML might look funky in some clients
- Can't undo status changes (no rollback)
- Long script_details can hit token limits

---

## Tech Stack

- **n8n** - Workflow automation
- **Claude Sonnet 4** - AI content generation (optional)
- **Ollama + llama3.2** - Local AI alternative (optional)
- **Google Sheets** - Data management
- **Google Docs** - Script output
- **Gmail** - Notifications

---

## Contributing

This is part of the CloudHopper series. If you:
- Build something cool with this workflow
- Find bugs or improvements
- Have better prompt strategies
- Want to share your Hopper variations

Open an issue or PR!

---

## License

MIT License - Build whatever you want, just give credit where it's due.

---

## CloudHopper Series

**Week 1:** AI Content Generator (you are here)  
**Week 2-52:** Coming soon...

Follow along:
- **YouTube:** [CloudEdit](https://www.youtube.com/@CloudEdit.Creations)
- **GitHub:** [github.com/CloudEdit](https://github.com/CloudEdit/CloudHopper_Week_1_AI_Content_Generator)
- **Newsletter:** Hopper's Log (Coming soon)

---

## Acknowledgments

Built with:
- Hours of Claude/Ollama conversations
- Real debugging frustration
- Actual problems (not made-up ones)
- Coffee ☕
- More coffee ☕☕

**Hop in. Build. Ship. Repeat.** 🦗
