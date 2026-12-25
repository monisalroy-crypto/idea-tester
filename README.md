# Idea Tester

A free set of instructions that helps anyone answer one question with an AI: **should I pursue this idea?**

You need no business or technical background. It works for businesses, nonprofits, personal and creative projects, studies, community efforts and changes at work.

## What it does

1. Looks for safety and legal problems first.
2. Asks one short round of questions, only if something important is missing.
3. Argues for the idea and against it, then weighs the proof.
4. Gives a short answer: **Go**, **Test first**, **Change it** or **Stop**.
5. Suggests a small test, with the numbers for "keep going" and "stop" set in advance.

## How to use it

**Any AI chat:** copy everything in [idea-tester.md](idea-tester.md) into a new chat, then describe your idea.

**Claude:** add the [skills/idea-tester](skills/idea-tester) folder as a skill, then ask "Could this idea work?"

## What has been tested

[test-cases.md](test-cases.md) holds 38 example situations with pass rules. Cases 36 to 38 cover the newer business check. On 24 December 2026, eight cases (3, 11, 14, 16, 35, 36, 37 and 38) were run once each on that version: no failures, with small slips in up to four. After four wording fixes, only 11, 16 and 36 were rerun: no failures, with a small slip in each, mostly a detail left out of a cited source. The first 35 were run on Claude only, over several versions, and the results were judged by Claude, not by an independent reviewer. Not every case was rerun on the latest version. Answers sometimes run a little over the 400-word limit. It has not yet been tested in ChatGPT, Gemini or other AIs.

## Limits

The answer is a way of thinking, not proof that an idea will succeed or fail. It does not replace legal, medical, tax, financial or safety advice. Do not paste customer records, passwords or an employer's private information into an AI chat.

## License

MIT. You can use, change, share and sell it if you keep the copyright and license notice. See [LICENSE](LICENSE). Some steps are adapted from founder-skill by Jake Schincariol, also MIT. Its notice is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
