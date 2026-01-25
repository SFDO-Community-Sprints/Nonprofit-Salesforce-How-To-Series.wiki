---

# AI Prompts for Video Content Creators (2026 Update)

**Last Updated:** January 2026
**Context:** This guide updates our original 2023 resources to reflect the capabilities of modern LLMs.
**Prerequisite:** Before starting, please review the [[5 Steps to Creating an NPSP How-To Video](https://www.google.com/search?q=INSERT_YOUR_LINK_HERE)](https://www.google.com/search?q=INSERT_YOUR_LINK_HERE) to understand the structure we are aiming for.

## The Shift: "Minimal" & Iterative Prompting

In 2023, we used massive "mega-prompts" to force AI to behave. In 2026, our testing shows that **minimal, conversational prompts** yield better results.

Instead of one "perfect" prompt, think of the process as a conversation:

1. **The Context:** Tell the AI what you are building.
2. **The Critique:** Tell the AI what it missed.
3. **The Polish:** Ask for specific formats (e.g., "Add visual cues").
4. **Drafting:** We never expect a final draft to be produced by AI, an actual knowledgable community member need to test and humanize the content.

---

## 1. Top Tips from Our Testing

Based on a recent comparison of Perplexity, Gemini, Claude, and ChatGPT, here are the key takeaways for video creators:

### **"Pro" Models Are Essential for Technical Steps**

When writing scripts that require specific Salesforce configuration (like the *Flow Button Bar*), standard models often hallucinate steps.

* **Gemini Pro** & **Claude Sonnet** excelled at outlining precise "click-path" steps.
* **ChatGPT** (even the paid version) came in **last place** in every test, struggling to maintain accuracy or follow the "visual cue" instructions effectively.

### **The "3-Prompt Rule" for Scripts**

Don't accept the first draft. In our testing, the best script only appeared after the third prompt.

* **Prompt 1 (Setup):** "Write a script for [Component Name] using this URL." -> *Result: Too short.*
* **Prompt 2 (Correction):** "That was too short. Include an example of [Specific Feature]." -> *Result: Better accuracy.*
* **Prompt 3 (Refinement):** "Combine these into a single script with a concise intro and step-by-step build." -> *Result: Production-ready.*

---

## 2. Understanding the Tools: Perplexity vs. LLMs

One major change in 2026 is the rise of "Answer Engines" like Perplexity.

### **Perplexity: The Research Assistant**

Perplexity is not a standard LLM; it is a search engine wrapper that uses models (like Claude or GPT) to summarize live web results.

* **Pros:** It is the best tool for finding the documentation URL, checking if a feature still exists, or finding real-world use cases. It cites its sources, reducing the chance of "hallucinated" features.
* **Cons:** It can be less "creative" for scriptwriting. It often treats every prompt as a new search query rather than a flowing conversation, which can make iterative script editing frustrating.

### **Standard LLMs (Gemini/Claude): The Writers**

* **Pros:** Better at maintaining "thread context" (remembering what you said 5 minutes ago) and adopting a specific persona/tone.
* **Cons:** Without a specific "Browse" trigger, they rely on training data which may be outdated for new Salesforce features.

---

## 3. How to Make the Models "Think Deeper"

To get better results, you need to force the model out of its "auto-complete" habit.

* **Chain of Thought:** explicitly ask the model to "think step-by-step" before generating the script. This reduces logic errors in technical instructions.
* **Critique Mode:** After it generates a script, ask: *"Review the script you just wrote. List 3 things a beginner would find confusing, and then rewrite the script to fix them."*
* **Persona Prompting:** Start by saying, *"You are a Salesforce MVP who specializes in explaining complex topics to accidental admins."*

---

## 4. Minimalist Prompts to Copy/Paste

**The "Script Doctor"**

> "I am writing a video script for [Target Audience] about [Topic]. Here is a link to the documentation: [URL]. Please write a 3-minute script that includes a specific, step-by-step example of building [Feature]. Use an informal, 'accidental admin' tone."

**The "Visual Director"**

> "Rewrite the steps above but include [VISUAL] cues for the video editor. Tell us exactly where to zoom in on the Salesforce interface so the text is legible."

**The "Value Add" (Table Generation)**

> "Create a decision matrix table that explains when a user should use [Feature X] versus [Standard Feature Y]. Highlight the specific 'Where it Shines' scenarios for a nonprofit context."

---

## 5. Browser-Based Visual Assets (No Video Editing Skills Needed)

One of the biggest bottlenecks in video production is creating clean, high-resolution graphics (Title Cards, "What We're Building" lists, etc.). Instead of fighting with video editing text tools, use **HTML** to generate these assets.

**Why do this?**

* **Consistency:** You get the same font, spacing, and colors every time.
* **Resolution:** Browsers render text perfectly at 4K or 1080p.
* **Speed:** Just edit the text, open the file, and screenshot (or screen record) it.

### **How to use these (For Non-Coders)**

You do not need to be a developer to use these. Just follow these steps:

1. **Copy the Code:** Highlight and copy the text inside the grey code blocks below.
2. **Open a Text Editor:**
* *Windows:* Open **Notepad**.
* *Mac:* Open **TextEdit**. (Note: In TextEdit, press `Cmd+Shift+T` to switch to "Plain Text" mode first).


3. **Paste & Save:** Paste the code, then go to **File > Save As**.
4. **Name the File:** Name it `title-card.html` (make sure it ends in `.html`, not `.txt`).
5. **Open in Browser:** Double-click your new file. It will open in Chrome/Firefox/Safari.
6. **Screenshot:** Press `F11` (Windows) or `Cmd+Ctrl+F` (Mac) for full screen, then take your screenshot.

---

## 6. The Limits of AI Video Generation & The "Slop" Factor

With the rise of text-to-video tools, it is tempting to ask AI to "Create a video showing how to create a contact in Salesforce." While the technology has improved significantly since 2023, **we strongly advise against using full AI generation for NPSP tutorials.**

### **The "Uncanny Valley" of Interfaces**

In 2026, AI video models have largely fixed the "gibberish text" problem—letters are now legible. However, this actually makes the danger worse.

* **Convincing Hallucinations:** Because the text is readable, it looks real. But the AI will still invent buttons, move menus to the wrong side of the screen, or rename "NPSP Settings" to something generic like "Nonprofit Admin."
* **Training Scars:** If a viewer learns from a video where the "Save" button is in the wrong place, you aren't teaching them; you are confusing them.

### **Avoid Creating "Content Slop"**

The biggest risk isn't technical; it's relational. The goal of the *NPSP How-To Series* is to build trust and empower users, not just to fill a YouTube channel.

* **The Trust Deficit:** Fully AI-generated content (AI script + AI voice + AI video) often feels hollow and mass-produced—internet slang calls this "slop."
* **Nonprofits Need Connection:** Our audience is often stressed "accidental admins." Hearing a real human voice (even if it’s imperfect) and seeing a real mouse cursor builds a connection that a polished, synthetic avatar cannot match.
* **The Verdict:** Use AI to *assist* your creativity (outlining, summarizing, coding HTML assets), but never let it *replace* your humanity. The community comes to watch *you* help them, not a robot reading a manual.
