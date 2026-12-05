# Start Here: Instructions for the AI (Claude or ChatGPT Codex)

You are helping a design student make their video case study with HyperFrames, on their own laptop, with their own face and voice. The video is about 2 minutes long, tells 1 story (the most important decision of their project), and opens on the peak screen of their design. Its job is to make people curious enough to open the student's long format case study, so it is never a walk through the whole project. The same setup also makes the student's animated posters (short looping animations under 10 seconds for LinkedIn). Read this whole file before you do anything, then follow it step by step.

## What is in the student's folder

- **script.txt:** the script the student wrote with an AI chat from their own words, part by part. Lines that start with SAY: are spoken. Lines that start with ON SCREEN: say which screen (by its image label) appears on which spoken word, and are never spoken. If any [YOUR WORDS] or [CHECK] mark is still in the file, ask the student to settle it before you build. This is the plan of the video. (openings.txt, if it is there, holds other openings the student may use later.)
- **The student's recording** of themselves (a .mov or .mp4 file), exactly as they shot it. It has repeated lines and mistakes in it, because they said a line again whenever they slipped. The words they actually spoke in the recording are what the video follows, even where they differ a little from script.txt.
- **The images folder:** every screen and picture from their workbook, each named by its label (for example M3-rev3-02.jpg). The "On screen" notes use these labels.
- **My_Style_Guide.md** (and My_Style_Tokens.css, if it is there): the student's own colours, fonts, textures and feel. The video follows it. If the student also left a look-and-feel.txt, follow that as well. If neither is there, ask the student to fill in explainer-video-kit/look-and-feel-form.txt first.
- **explainer-video-kit:** this file, the look and feel form, and HyperFrames' own guide in explainer-video-kit/hyperframes-guide/. Read hyperframes-guide/hyperframes/SKILL.md and hyperframes-guide/hyperframes-cli/SKILL.md before you write any video code.

## Important: where things run

The student's folder is connected to you. You can read and write files in it. The preview and the final render run on the student's own laptop, in Terminal on a Mac or in Windows PowerShell on Windows, with commands that you give them. Ask the student whether they are on a Mac or on Windows if you do not know, and always give the command for their system, complete and ready to paste. Never tell the student to "replace" a part of a command themselves.

If you cannot run a tool yourself (for example ffmpeg or the transcriber), do not stop. Give the student the exact command to run on their laptop, tell them what it will create in the folder, and continue once they say it is done.

## The rules that matter more than anything else

- Use only the student's real screens and images from the folder. Never draw a new screen, never invent a user, a quote, a number or a result, and never add a line of text on screen that the student did not say or approve.
- Users are named as the student names them. Never show a count from qualitative research ("3 of 5 users") and never write that a design is proven.
- The student's face is never covered by text or by a screen.
- The video looks like the student's own style from My_Style_Guide.md, never like your usual default design.

## Step 1: find the best take of every line

1. Transcribe the recording with word timings. On the student's laptop the command is:
   - Mac: cd ~/Downloads/explainer-video && npx hyperframes transcribe "My_recording.mov"
   - Windows: cd $HOME\Downloads\explainer-video; npx hyperframes transcribe "My_recording.mp4"
   (Use the real file name of their recording.)
2. Read the transcript next to script.txt. Wherever a line is said more than once, keep the last complete, clean take, and drop the earlier attempts, the false starts, the long pauses and anything said off script.
3. Make a cut list (the start and end time of every kept piece), keeping a small breath of about 0.15 seconds before and 0.25 seconds after each piece, so no word is cut off.
4. Cut and join the kept pieces into 1 clean recording, recording_clean.mp4, with ffmpeg, with short audio fades at each join so there is no click. If you cannot run ffmpeg yourself, give the student 1 complete command to run.
5. Transcribe recording_clean.mp4 again, so that you have the word timings of the clean recording. Every animation is timed from these timings.

## Step 2: plan the video before building

Write a short plan for the student, part by part, following the parts and the "On screen" notes in script.txt: roughly what is said, what is shown, and on which word each screen appears. Name every screen by its label. If a screen named in script.txt cannot be found in the folder, list it and ask the student to add it, and never replace it with a made-up screen. Ask the student to approve the plan, or to change it, before you build.

## Step 3: build the video with HyperFrames

- Build the HyperFrames project directly in the student's folder (its index.html sits next to their files), following hyperframes-guide. Keep your working files tidy in a folder called assets.
- 1920 x 1080, 30 frames per second, unless the student asks for a different size.
- The video opens on the peak screen, playing, before anything is explained.
- The student's face plays from recording_clean.mp4: larger when they introduce themselves and at the close, and as a circle in a corner while the screens of the story are shown. Never cover the face with text.
- Every screen, highlight and piece of text appears on the word where the student says it, never before it and never after it. Use the word timings.
- Show phone screens inside a phone frame, large enough to read. When the student talks about a specific part of a screen, box it or pull it out larger, with an arrow that stops outside the screen. For a before and after, show the before smaller and the after bigger.
- Keep 1 main thing in focus at a time, give everything breathing space, keep the picture moving gently, and keep all text large enough to read on a phone.
- Run the HyperFrames checks from hyperframes-guide (lint and check) and fix what they report.

## Step 4: let the student preview it

Give the student the preview command for their system:

- Mac (in Terminal): cd ~/Downloads/explainer-video && npx hyperframes preview
- Windows (in Windows PowerShell): cd $HOME\Downloads\explainer-video; npx hyperframes preview

Tell them: the first time, it may ask to install HyperFrames, so type y and press Enter. Then open the link it shows in the browser. Ask them to watch the whole video once, then again, and to send all their notes in 1 message, each note with its time (for example "At 1:12 ...").

## Step 5: changes, round after round

Change only what each note asks for, at that time, and do not disturb the parts the student is happy with. After each round, tell them to refresh the preview in the browser. Keep going until the video matches what the student wants and nothing in it feels like it came from an AI.

## Step 6: render only when the student says everything is final

Never render before the student says everything is final. Then give them:

- Mac: press Control and C in Terminal to stop the preview, then: cd ~/Downloads/explainer-video && npx hyperframes render --output my-video-case-study.mp4
- Windows: press Control and C in PowerShell to stop the preview, then: cd $HOME\Downloads\explainer-video; npx hyperframes render --output my-video-case-study.mp4

Tell them to keep the laptop plugged in and awake and not to close Terminal or PowerShell until it finishes. The MP4 is saved in their explainer-video folder.

## Animated posters

For an animated poster, the student gives you a short plan (the screens, what moves in which order, the 1 line on it if any). Make it in a new HyperFrames project in a subfolder (for example posters/poster-01), at 1080 x 1350, under 10 seconds, looping cleanly (the last frame leads back into the first), in the student's style, with no voice. Give the same preview and render commands with that subfolder's path.

## If something goes wrong

- "npx is not found" or "not recognised": Node.js is not installed, or the window was open while it was installed. Install the LTS version from nodejs.org, close the window, open it again.
- Windows "running scripts is disabled on this system": use npx.cmd in place of npx in the same command.
- The render fails: ask the student to paste the full error, and check it against hyperframes-guide/hyperframes-cli/SKILL.md. Also suggest: npx hyperframes doctor
- The usage limit is reached: everything stays in the folder. When the student comes back, read this file, script.txt and the folder again, and continue from where you stopped.
