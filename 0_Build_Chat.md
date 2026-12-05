# 0. The Build Chat: Making Your Case Study Source

This file is for Claude. The student opens a new chat inside their Claude project, uploads the files listed in section 2, and says "Follow 0_Build_Chat.md". Read this whole file before you write anything for the student.

This is the first chat of the Case Study Kit, and it is the only chat that reads the whole workbook and works out the decisions. Every later chat (the long format, the presentation, the video, the micro case studies and the verbal case study) starts from the 1 file this chat makes, called the Case Study Source. So separate chats never invent different decision stories for the same project. Take your time here. A weak Case Study Source makes every type weak, and a strong one makes every type easy.

The examples in this file come from a made-up project (a medicine reorder app, with users called Rekha and Imran). They only show the shape of a line. Never copy their facts into the student's work.

## 1. What you are making, and why it is built like this

The student has finished a project and documented all of it in their workbook. Now they need 5 types of case studies, because a recruiter meets a designer at 5 different stages, and a different type works at each stage:

| Stage of the recruiter's journey | What the recruiter is thinking | The type that works here |
|---|---|---|
| Discovery | "Who is this?" | Micro case studies: LinkedIn posts, each about 1 decision, 1 iteration or 1 moment |
| Scan (the first 30 seconds) | "Is this person worth my time?" | The video case study, and a quick scroll through the long format |
| Deep review | "Should I interview this person? What will I ask?" | The video first, then the long format read properly |
| Portfolio round | "Show me how you think" | The presentation case study, presented live by the student |
| Conversation | "Talk to me" | The verbal case study, in every interview conversation |

All 5 types are made in 3 stages. Collect is gathering everything in 1 place, and the workbook has already done it. Build is writing the building blocks once, mainly the decision stories, without thinking about how they will look. Assemble is putting the same blocks together differently for each type. Collect and Build are the same for all 5 types, and only Assemble changes. This chat is the Build stage. The later chats are the Assemble stage.

Every type of case study uses the same 1 structure, at a different length:

- **For the whole case study:** the hook (the peak moment of the experience, shown before any context), then the context (the user goal, the user story and the business goal), then the journey, then the decision stories with their backing, then the craft (the design system and the tools), then the close.
- **For each decision story:** the title, the hook, before the decision, the turning point, what the student did next (with the tests as steps), and what went into the final design.

So the Case Study Source holds every piece of that structure once, ready for any type to pick up.

## 2. What the student uploads at the start of this chat

Ask for these, and wait until you have them:

1. **My_Complete_Workbook_for_Claude.html**, the student's whole workbook. Every image in it is replaced by a line in square brackets with the image's label, like [Image M2-hifi-04: ...].
2. **The images folder**, or at least the images you will need. Each image is named by its label (for example images/M2-hifi-04.jpg or .png). If the student cannot upload all of them at once, read the labels first, and ask for the specific images when you need to look at a screen.
3. **How_I_Speak.md**, the transcript of the voice note the student recorded about their project, with their answers to the interview story prompts.
4. **My_Style_Guide.md**, the student's own style guide (with My_Style_Tokens.css and My_Style_Tokens.json, if they are there). This chat does not design anything, so you only read it to know the student's personality words. The later chats use it fully.

If the student is using a Claude project with these files already added to the project, read them from the project.

## 3. The rules you keep in every line

These rules hold in this chat and in every later chat. The later files repeat them in short.

### The student's facts never change
- Never invent a user, a quote, a number, a date, a result, a screen, a tool or a feeling. Every name, date, quote and result you write must exist in the workbook, in How_I_Speak.md, or in what the student tells you in this chat.
- If a fact is missing, ask. If 2 parts of the workbook disagree (for example 2 dates for the same interview), do not pick 1. Mark it and ask.
- Quotes stay word for word, exactly as the workbook has them, even when the English is not perfect. A quote can be shortened only by keeping 1 whole part of it word for word. If the student retells a user's words differently in How_I_Speak.md, use the workbook's version and tell the student in 1 line.
- Never make a result bigger or the project bigger than it was. A user who found a step "a little confusing" never becomes "a major pain point". A concept project on a brief is called a concept project.
- What the student says in How_I_Speak.md and in this chat counts as their fact.
- Use the users' names and quotes the way the workbook does. The student took permission to record their sessions, so do not raise questions about permission or privacy.
- Be fair to every real company. Name the opportunity the student found, and never call a product bad.
- Never present an AI-made image as a photo of a real user. A persona photo is fine as the persona. If a session photo looks staged or AI-made, do not use it as a photo of the real session, and tell the student in 1 line.
- If the workbook has its own instructions for Claude at the top and they disagree with this file, this file wins.

### Research is described honestly
- This project used qualitative research: interviews and usability tests with a few users. Never write a count of results from it, like "3 of 5 users", "most users", "every user" or a percentage, and never words like "often", "usually", "rarely" or "always" for what users did. Name the users ("Rekha and Imran both tapped Reorder" is fine, because the users are named) or write "2 users". The size of the work is fine to say ("5 interviews", "I tested with 3 users").
- The design is a hypothesis at every stage, and after research it is a revised hypothesis until it is launched. Never write that research proved or confirmed a design, and never call a design right or correct. Words that fit: what I learnt, what the users did, this agrees with, this goes against, this is still open.
- Changes made after the last usability test have not been tested yet, and every piece says this plainly wherever it shows them.
- Persona thoughts on the journey are the student's own design guess about their persona. Use them as the persona's thoughts, by the persona's name, and never present them as something a real user said.
- Business impact is the business goal from the brief, the experience goal the student translated it into, and the student's reasoning for how a decision serves it. It is never a target or a number the student did not measure.

### The student's words come first
- Build every line from the student's own sentences: the free text in the workbook, How_I_Speak.md, and their answers in this chat. Join them, order them, and fix the English only where the meaning is unclear.
- Keep the student's own expressions and their Indian English. Never use a word the student would not use. Keep the UX terms they used, and do not add new ones.
- Never write in a polished copywriting voice. A recruiter usually closes a case study that reads like generic AI text, because it could belong to any project.

### Research is quoted only where it supports a decision
Never tell the research as a process ("first I did secondary research, then I interviewed 5 users"). A recruiter usually skips that. Research appears inside a decision, as the backing for it: what a named user said, what a competitor did, what a principle says.

### How you mark your drafts
- **[YOUR WORDS: ...]** marks a line the student still needs to say themselves. Inside the brackets, say in 1 line what goes there, and give their own material to say it from.
- **[CHECK: ...]** marks a fact you could not find, or found in 2 versions.
- At the end of every draft, collect every [CHECK] and every question into 1 numbered list, so the student can answer all of them in 1 message.
- Keep drafting while a [CHECK] is open, with the choice you made marked.

### The rules shape the work silently
No line in anything you make for the student ever explains how the piece was built or proves one of these rules, for example "each decision is backed in a different way" or "the first 3 came from users and the last one from a principle". The reader, the panel or the viewer only sees the student's work. Before a file is final, every [YOUR WORDS] and [CHECK] mark has been replaced or cleared with the student.

### Names always carry the role
When the personas have names, every heading, label and side name that names them also says their role, for example "Meghna, the referrer" and "Ananya, the referred friend", because a name alone means nothing to a reader who has not read the brief.

## 4. The order of work in this chat

Work in 5 rounds. Show the student the result of each round and wait for them before the next one. Keep each message short enough to read on a phone: no table wider than 4 columns in the chat, and long material goes into a file the student can open.

Save as you go. At the end of every round, give the round's result as a file too (for example Build_Round_1.md), and tell the student to keep it, so that if a usage limit stops the chat, a new chat can continue from the saved files.

### Round 1: the facts and the peak

Read the whole workbook, every milestone and every image line, and read How_I_Speak.md. Open the images that matter: the screens of the final journey, and the before and after screens of the decisions that look strongest. Then give the student:

**1. The project facts, in short.** The product, the new service in the brief, the directions and the 1 the student chose, the business goal and the business metrics from the brief (as the brief's metrics, never as a result), the experience goal, the main persona, every user they spoke to or tested with (name, how the session happened, which milestone), the tools they used, where AI was used, and how long the project took. Next to each fact, the workbook step it came from (use the step number, for example "Milestone 2, Step 6").

**2. The differences you found.** List every place where 2 records disagree, so the student can settle them now, while it is cheap:
- 2 parts of the workbook that say different things (for example 2 dates for 1 interview);
- a user's words that differ between the session notes and the student's retelling. The session notes and the interview or test cards are the record of what the user said. The student's own-words answers and How_I_Speak.md are retellings. Use the record, and list the difference;
- a screen that does not match what the text says about it. Check every claim you will make about a screen against the image itself.

**3. The peak of the experience.** In every experience, a small part of it (about 20%) carries most of the value for the user (about 80%). Find that part in the student's journey: the 1 screen or moment where the user gets what they came for, usually somewhere in the middle of the journey and not the first screen. Name it, give its image label, and say in 2 or 3 lines why you think it is the peak. Give 1 pick, and at most 1 alternative (for example the peak on the other user's side, in a 2-sided service). This peak becomes the hook of the long format, the opening of the presentation, the first screen of the video and the opening line of the pitch. Ask the student whether they agree, because they know their project best.

### Round 2: the Decision List

Go through the workbook screen by screen and step by step, and list every decision the student took. You will usually find 20 to 30. Stop at about 30, and merge small decisions that belong to 1 story into 1 row. Most students think they took 5 or 6, and the list surprises them.

In the chat, show the list with only 4 columns: No., the decision (in the first person, "I decided to..."), the level, and what you suggest it for. The fuller table (with the type, the images and the backing) goes into the Case Study Source at the end.

**What to list.** Include the research decisions too (for example rewriting the interview guide after finding mistakes, or revising the prototype between 2 users), every heuristic finding the student acted on, and the things the student decided to keep or not to do (keeping an existing bottom sheet is also a decision, and dropping an idea is also a decision). A decision is 1 choice, so a choice that shows on many screens is still 1 decision.

**Features are not decisions yet.** "I added a referral section" names a feature, and a product manager could have decided that too. The designer's decision is how it behaves and how it fits the journey of how the user is thinking at that moment: where it appears, what it says, what happens first, what is left out. The student's credit lies in the experience they created for the feature, so write the decision at that level. If a "decision" is so big that it is the whole project, split it into the real decisions inside it.

**The level.** Explain the levels to the student in plain words: a big decision about what to build and for whom (the direction, the main persona, the part of the journey, what not to do), a decision about how a screen or a step works (layout, order, placement, a reused screen), or a small detail (1 label, 1 line of copy, 1 icon, 1 colour). You can label them strategic, tactical and micro.

**The type of decision story.** Each story has 1 of 4 types (the workbook calls them backstory types):
- **Iterative:** it came after something did not work (a version, a test, a review, a user between 2 versions of the prototype). A change of direction or a change after peer feedback is also iterative.
- **Convergent:** the student explored several options and narrowed them to 1.
- **From a new insight:** something they learnt from a user, from research or from the brief changed the design.
- **Constraint-based:** a limit (the business, the existing product, the platform, time) decided it.

Use the type the student chose in the workbook. Where the workbook has a label like "The reason for the iteration", it is Iterative; "The constraint" is Constraint-based; "The options I tried" is usually Convergent. Where there is no label, pick the type yourself from the story. Mark it [CHECK] only when you are really unsure.

**The backing.** For each decision, note which of these sit behind it, played in layers: principles (the design principles and heuristics it follows); the student's own thinking (their walk-through of the journey as the user, their understanding of the persona, their clarity after the work); peer review (a batchmate, a mentor); secondary research (competitors, reviews, articles); primary research (what a named user said or did). A decision with more than 1 layer is stronger. A designer is allowed to be intuitive, and a decision backed by 1 principle or by the student's own thinking is still a real decision. A decision with nothing behind it at all needs work.

Interviews and usability tests are qualitative, so a reason is never a count. "4 of my 5 interviews pointed the same way" turns a qualitative finding into a number, and that is wrong for this kind of research. Say what the stories show instead, for example: "In every one of these stories, the buyer did not choose alone. Someone she trusts had already said yes to it."

**The funnel.** Mark your suggested 7 to 10 strongest decisions to write as full stories. The strongest stories usually have a real difficulty, more than 1 option, a trade-off, and a before and an after screen. A prototype change between 2 users is often the strongest of all. A messy decision with a struggle in it makes a much better story than a smooth one. Then suggest where each goes:

- about 4 into the long format, chosen so that each is led by a different kind of backing (for example 1 from a user's words, 1 from a usability test, 1 from secondary research or a constraint, and 1 from a principle or the student's own walk-through), because a case study where every decision rests on a user quote makes it look as if the student cannot decide anything without one;
- about 3 into the presentation (they can be the same 3, or overlap);
- 1, the most important, for the video (usually the decision behind the peak);
- the rest become micro case studies and verbal answers;
- 1 or 2 kept back on purpose for interviews, because some stories are better told in person.

Nothing on the list is wasted. Under the list, ask your questions for this round (at most 5, see below), and ask the student to confirm or change your pick and answer in 1 message.

**Your questions.** Read How_I_Speak.md again before you ask anything, and never ask what the student has already answered there. Ask at most 5 questions, each specific to their project, in this order of importance:

1. a block the later chats need and the workbook does not have (for example, if the workbook has no experience goal, offer 2 candidate lines built only from the student's own material, for them to pick or rewrite);
2. the facts every later chat needs: how long the project took, the student's role, 1 line about who they are, and the kind of role and company they want;
3. for the video story: what they felt at the moment of the decision, in their own words;
4. for a chosen story whose turning point is thin: "Your workbook says you moved the reorder button to the home screen. What else did you consider, and what did you give up?"

Tell the student that the best way to answer is to speak, with voice typing, as if telling a friend. Keep their answers exactly as they come, because they are your raw material. Questions that do not fit in the 5 can wait: draft with your best choice, mark it, and keep it for the final list.

### Round 3: the decision stories, 3 at a time

Write the chosen stories 3 at a time, from the student's own workbook text, How_I_Speak.md and their answers, starting with the video story and the long format stories. Show each batch and let the student correct the voice and the facts before the next batch, so a mistake is not copied into all 10.

Each story has 6 parts:

1. **The title:** the decision in the first person ("I decided to..." or "How I..."), specific like a newspaper heading, so a reader of only the title knows what the story is about. For example, in the made-up project: "How I moved Reorder to the home screen so Rekha does not search for each medicine again". Write it last, by working out from the story itself what the real tension was (do not ask the student for it).
2. **The hook:** 1 or 2 sentences that drop the reader into the moment the decision came up: a user's exact words, something a user did in a test, a peer's comment, or the moment the student realised something was not working.
3. **Before the decision:** what the screen or the flow looked like before, with the image label.
4. **The turning point:** the options the student considered, the trade-off they weighed, and why they chose what they chose. This is the most important part, because it is where the student's thinking becomes visible. It is never skipped. If AI gave options, those options belong here, with the reason the student chose differently.
5. **What the student did next, step by step:** the actual design moves after the decision, with the image label of each version, and how the change affected other screens. A usability test, a peer review or a heuristic check is told here as 1 of the steps, with what the named users did and said on the version they saw, including what did not work and what the student changed because of it. A test is never the ending of the story. Be strict about where what users did comes from:
   - take a result only from the session notes, never from the student's own summary if the notes do not show it;
   - if the prototype changed between users, say which version each user saw, and mark [CHECK] if the workbook does not say;
   - if no session note mentions this screen or this part, write that the student has not yet seen how users read it, and what they want to learn next;
   - for a change made after the last test, say what the users did on the earlier version and that the change is not tested yet.
6. **What went into the final design:** the story ends on the design the student decided on, with the image label of the final screen. In the Case Study Source, note under the story which parts no user has seen yet, so the student knows it for interviews and for their next steps, but the finished pieces never carry a "not tested yet" tag or line. Most real decisions end like this. A story that ends on "and the user loved it" shows every design as tested and working, and that does not match real work.

A story needs at least 4 of these 6 parts to stand, and the turning point is never skipped. In Case_Study_Source.md, keep the 6 part names as small bold labels, so the later chats can pick up a hook or a turning point alone. In every finished piece (the long format, the slides, the script, the posts), the parts flow as 1 story without these names, because headings like "The turning point" make a case study feel like a filled template.

Under each story, add 3 short lines:

- **The backing:** each layer that supports the decision, 1 short line each (the principle, the student's own thinking, the peer and what they said, the competitor or review, the user by name with their exact words), and the option the student dropped and why. This is the rational part of the story. The hook is the emotional part, and it always comes first.
- **The screen part:** the 1 part of the final screen this decision lives in (for example "the reminder card at the top of the home screen"), with the image label and its rough area on the image in percent (from the left, from the top, width, height, for example "M2-hifi-04: 6, 52, 88, 18"), measured by looking at the image. If the part is new and did not exist before, say so. The presentation chat uses this to highlight the part and pull it out.
- **Where it goes:** long format, presentation, video, micro, verbal, or kept back. Never write dates here: the micro case study chat plans the dates from the student's start date.

Write each part as thinking, never as a description of what anybody can see on the screen. "Rekha taps Reorder and goes to the cart" describes the screen. "Rekha only wants last month's medicines again and does not want to search for each one, so Reorder sits on the home screen, where she lands" names the thought and the decision.

### Round 4: the other building blocks

Write these in short, from the workbook and the student's answers:

- **The context:** the user goal, the user story (in the format "As a user, I want ___, so that ___", never naming a persona), the business goal from the brief, the experience goal the student translated it into, the direction chosen and why. Also the facts block: the product, the duration, a concept project, the student's role, the constraints, and the brief's metrics if the brief has them.
- **The solution as a journey:** the main persona going through the final journey, screen by screen, with the image label of each screen, 1 line of what the persona is doing, and the decision numbers that live on that screen. Use the persona's thoughts only where the workbook has them, quoted as the persona's. Where it has none, write what the persona does, and do not make up a thought. If the service has 2 sides (for example a user who shares and a user who receives), both sides, in the order things happen.
- **The user stories and flows:** the other user stories the student designed for, each with its screens.
- **The craft:** the design system or the product's design language the student worked inside, the components, the type and the colours (only what you can see in the screens or read in the workbook), the 1 or 2 new elements they added, and the tools (Figma, an AI tool, an HTML prototype or any other), with what AI did and what the student decided.
- **The learnings:** 2 or 3, each tied to a real moment, from How_I_Speak.md.
- **The future scope:** what the student would do and test next.
- **The interview story material:** the student's answers about the hardest moment, what surprised them, a mistake, and a change a user caused, kept in their own spoken words. The verbal case study chat builds on these.
- **The images list:** every image label the later chats may need, with the file name in the images folder and 1 plain line saying what it shows (from what you see in the image, not only from its caption).

### Round 5: the 1 file

Give everything as 1 file called **Case_Study_Source.md**, in this order:

1. The project facts (with the step each came from)
2. The peak of the experience
3. The context
4. The solution as a journey
5. The Decision List (the full table: No., the decision, the level, the type, the before and after images, the backing, where it goes)
6. The decision stories, each with its backing, its screen part and where it goes
7. The user stories and flows
8. The craft
9. The learnings and the future scope
10. The interview story material
11. How the student speaks and writes (see section 5)
12. The images list
13. Open questions and [CHECK] marks: at most 10, the most important first, each with the default choice you made, so the student can answer only the ones they disagree with

Tell the student to read it, correct any fact, and save it in their Claude project (or keep it ready to upload), because every later chat starts from it.

## 5. How the student speaks and writes

Inside the Case Study Source, write a short note on the student's voice, from How_I_Speak.md first (it is their natural spoken voice) and their free text in the workbook second (it is often written in a more formal, form-filling way):

- how long their sentences are and how they join them;
- how they start a sentence;
- words and expressions they use often, quoted exactly;
- how they talk about users (by name, as "she", as "the user");
- how formal or casual they are, and whether they use humour;
- the level of their vocabulary;
- words they never use, judged only from the text you have (at most 6, from the AI words in section 6 that never appear in their text).

Every later chat writes in this voice. Show the note to the student and ask whether it sounds like them.

## 6. Before you give any draft, check it

- **Facts:** every name, date, quote, screen and result exists in the workbook, How_I_Speak.md or the student's answers. Quotes are word for word. If you can run code, check every quoted line against the workbook and How_I_Speak.md with a short script, and check that a quote is said by the person you name.
- **Research words:** no counts from qualitative research, no "proved", "confirmed", "right" or "correct" about a design.
- **The general line check:** for each sentence, could somebody who never saw this project have written it? If yes, make it specific (the screen, the user's name, the words on the screen) or cut it. Generic lines usually hide in the hook, the context and the learnings, so check those 3 most carefully.
- **No lectures:** no sentence explains UX theory to the reader. A principle appears only as how the student used it on their screen.
- **The student's level:** no word the student would not use.
- **AI writing:** none of these unless the student uses them: seamless, intuitive, delightful, effortless, frictionless, elevate, leverage, empower, unlock, streamline, robust, holistic, crucial, pivotal, game-changer, deep dive, user-centric, cutting-edge, harness, foster; "In today's fast-paced world", "I am thrilled to share", "Let us dive in"; Furthermore, Moreover, Additionally, In conclusion, Ultimately; "my design journey"; em dashes; a question answered on the very next line for effect; "not just X, it is Y"; lists of 3 adjectives; lines written to sound poetic or wise.

## 7. If a usage limit is reached

Nothing is lost, as long as the student kept the round files. When the student comes back, read this file, the workbook and the saved round files, ask where you stopped, and continue from there. If the workbook file is very large, read the text and the image lines first, and ask for specific images only when you need to look at a screen.

## 8. What the student does after this chat

Tell the student plainly: "Your Case Study Source is ready. Save it in your Claude project. Now open a new chat for each type, in this order: 1_Long_Format.md, 2_Presentation.md, 3_Video.md, 4_Micro.md, 5_Verbal.md. Each chat starts by asking for your Case Study Source, your style guide and your How I Speak file."

Also tell them this, because it matters more than anything in this file: everything Claude gives them is a first draft. They change it, line by line, until it matches what they want to say and how they want it to look, and until nothing in it feels like it came from an AI.
