<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/aimansour-dark.svg">
  <img src="./assets/aimansour-light.svg" alt="AIMansour" width="100%">
</picture>
</p>

I cut the time it took to transcribe an hour of Egyptian Arabic from **[84.51 seconds to 62.14 seconds](https://github.com/CrispStrobe/CrispASR/pull/710)**, using the same model on the same CPU.

How many bytes differed between the two outputs? **Zero.**

In another project, I built a shared AI environment for a team of four, bringing daily operating costs down from **[$100 to under $8](https://portfolio.aimansour.com/work/ai-operations/)**. Along the way, I found myself contributing to the very software it ran on.

I'm Abdullah Mansour, an applied AI engineer and technical content creator working in Arabic.<br>
[contact@aimansour.com](mailto:contact@aimansour.com)

**How much of what we're waiting for from the next generation of AI can we already achieve with the tools we have today?**

I keep coming back to that question. I run experiments to find answers and share what I discover along the way.

[OpenCode](#user-content-opencode--a-promise-between-two-blind-developers) · [Speech recognition](#user-content-eight-days-two-speech-recognition-engines-four-merged-pull-requests) · [LocalAI](#user-content-localai--when-the-code-outgrew-the-documentation) · [More fixes](#user-content-more-fixes-across-six-open-source-projects) · [Compute](#user-content-what-would-i-do-with-more-computing-power) · [Behind the camera](#user-content-behind-the-camera) · [Contact](#user-content-what-have-you-put-off-building-until-the-next-generation-of-ai-arrives)

## <a name="opencode"></a>OpenCode — A Promise Between Two Blind Developers

> “I genuinely don't believe this issue will ever be properly resolved, and I've lost the motivation to keep fighting for it.”

Ashu wrote those words in October 2026, after four months of trying.

OpenCode allowed sighted developers to follow the AI's responses, reasoning, and tool calls as they unfolded. Screen reader users had to wait until the entire process was over to access any of it.

The root cause had been identified. Developers had proposed fixes. Their pull requests had been closed one after another. Then OpenCode 2.0 arrived, the old issues were closed, and the accessibility barrier survived the migration.

I knew exactly how Ashu felt. I'm blind, too.

On October 26, I made him a promise.

> “I haven’t given up on this—I’ll keep following up and working through review until the fix is merged upstream. You’re not the only one dealing with this, and you’re not fighting it alone.”

I had already reopened the issue for the new version. I kept updating the fix, testing it with my own screen reader, and extending the regression coverage. In my final update, all 108 automated tests in the affected suites passed.

Twenty-nine days after that promise, my pull request was closed, too.

**I had kept my promise fifteen minutes earlier.**

Luke Parker had merged the fix into OpenCode, crediting both of us as authors. We could finally read the first line while the AI was still writing the next.

[Ashu's message](https://github.com/anomalyco/opencode/issues/33137#issuecomment-6369430819) · [My promise](https://github.com/anomalyco/opencode/issues/33137#issuecomment-6411799868) · [The work](https://github.com/anomalyco/opencode/pull/51084) · [The merged commit](https://github.com/anomalyco/opencode/commit/58473c4511b0eae637c966543db5f2b6bbd47ca9)

## <a name="speech"></a>Eight Days, Two Speech Recognition Engines, Four Merged Pull Requests

While building an AI-powered production workflow for my Arabic content, I compared four speech recognition engines and tested word-level timestamps across 14 languages.

The work resulted in four merged contributions to two open-source projects.

- **[Recovering missing characters](https://github.com/Neywa-Labs/mlx-audio/pull/1301)** — Fixed an encoding issue that caused certain Japanese and Chinese characters to disappear from word-level timestamps despite appearing in the full transcript.
- **[Restoring control over CPU resources](https://github.com/CrispStrobe/CrispASR/pull/706)** — Discovered that the engine used four threads even when eight were requested. After the fix, processing time for an Arabic audio sample dropped from 5.365 to 3.000 seconds.
- **[Accelerating transcription](https://github.com/CrispStrobe/CrispASR/pull/710)** — Implemented parallel processing for long recordings, reducing execution time by up to 26.47% while preserving byte-for-byte identical output.
- **[Fixing timestamp alignment](https://github.com/CrispStrobe/CrispASR/pull/711)** — Recovered timestamps in all 16 previously failing test runs without altering the transcripts or disrupting neighboring segments.

<p>
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 920px)" srcset="./assets/crispasr-small-dark.png">
  <source media="(max-width: 920px)" srcset="./assets/crispasr-small-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/crispasr-dark.png">
  <img src="./assets/crispasr-light.png" width="100%" alt="CrispASR median time to transcribe one hour of Egyptian Arabic. One 32-thread worker versus two 16-thread workers. Zen 4 dropped from 84.51 to 62.14 seconds, saving 26.47%. Zen 3 dropped from 103.33 to 82.32 seconds, saving 20.33%.">
</picture>
</p>

Some of these issues would never have affected my own work. But whenever I encounter a problem I have the knowledge and resources to solve, I make an effort to get the fix upstream.

**If I fix a problem on my machine today and someone else has to solve it all over again on theirs tomorrow, I consider my work unfinished.**

## <a name="localai"></a>LocalAI — When the Code Outgrew the Documentation

According to LocalAI's official documentation, enabling vision support automatically disabled speculative decoding, a technique used to accelerate inference.

While reading the source code, I noticed that both configurations were passed independently to the underlying engine. I couldn't find anything enforcing that restriction.

I traced the change through the engine's commit history, then tested my hypothesis on an NVIDIA RTX PRO 2000 Blackwell across three different runtime configurations.

The inference logs told an interesting story.

| Test | Result |
|---|---|
| Vision projector loaded | Success |
| Speculative decoding initialized | Success |
| Image request completed | Success |
| Draft tokens proposed | 105 |
| Draft tokens accepted | 102 |
| Acceptance rate | **97.14%** |

The restriction had existed in earlier versions. It was eventually removed from the code but lived on in the documentation.

[My correction was merged into the official documentation](https://github.com/mudler/LocalAI/pull/11700), along with a working configuration, compatibility requirements, and instructions for verifying that both features are actually running.

**I still wonder how many people bought more powerful hardware, gave up a feature they needed, or ruled out a model entirely because a single line of documentation fell behind the code.**

## <a name="conversations"></a>[LocalAI — Restoring Conversation History and Isolating User Data](https://github.com/mudler/LocalAI/pull/11608)

While integrating Codex with the models I host for my team, I discovered that LocalAI stored our conversations in full but sent the model only the last question and answer when we resumed a conversation.

I fixed the bug and added support for Codex’s session warm-up requests. The tests passed, and [LocalAI’s automated reviewer recommended merging the changes](https://github.com/mudler/LocalAI/pull/11608#issuecomment-5396309794).

During my final review, I found a more serious problem.

One of the server’s streaming paths saved responses without recording who owned them. LocalAI’s access controls treated any response without an owner as public, even when authentication was enabled.

[I pushed another fix and requested a fresh review](https://github.com/mudler/LocalAI/pull/11608#issuecomment-5396784761). The server now saves each response and its owner in a single operation. When it reconstructs a conversation, it checks the ownership of every response in the chain.

## <a name="more"></a>More Fixes Across Six Open-Source Projects

- **[OpenClaw](https://github.com/openclaw/openclaw/pull/142581)** — In one of my browser tests, the same agent appeared as “Cedar” in the header and “Atlas” in the chat. I made the chat update the agent’s name and avatar without reloading the page or discarding the user’s draft.

- **[Navigation Sounds](https://github.com/ahmedthebest31/navsounds/pull/38)** — I restored the distinct sounds for headings, links, and buttons after an NVDA update silenced them in browse mode.

- **[FSRS](https://github.com/open-spaced-repetition/fsrs-rs-python/pull/73)** — The Python bindings exposed 19 default parameters for a spaced repetition algorithm that used 21. I made the bindings read the defaults directly from the underlying Rust library so they stay in sync across releases.

- **[n8n-skills](https://github.com/czlonkowski/n8n-skills/pull/33)** — The installer couldn’t detect two AI agent skills. I traced the problem to formatting errors in their descriptions and fixed both.

- **[WinUtil](https://github.com/ChrisTitusTech/winutil/pull/4972)** — A missing `d` could make WinUtil try to disable a service that was already disabled. I restored the letter and added a test that checks the startup settings for every service in WinUtil’s configuration.

- **CCXT** — I corrected trading fee data for [Bitfinex and Extended](https://github.com/ccxt/ccxt/commit/d991a6880372bef00b1f8076925b75f2c0cb5a80) and [Bitvavo](https://github.com/ccxt/ccxt/commit/2fbdfcf7095b6b034b5e08c5ea46cf321d6ef8e5). Both merged commits credit me as a co-author.

## <a name="compute"></a>What Would I Do with More Computing Power?

If you’d asked me to list my goals before I started testing speech recognition engines, I’d have written down just one.

*Find the right transcription engine for my Arabic content.*

None of the four fixes that two open-source projects later merged would have been on that list.

That’s what draws me to experimentation. In trying to answer one question, I often discover others worth investing my time and resources in.

**The best way to judge what I’d do with several times the computing power I have today is to look at what I’ve already done with modest resources.**

Now imagine that work on a much larger scale, with more experiments, more discoveries, more open-source contributions, and more knowledge to share with the Arabic-speaking tech community.

## <a name="video"></a>Behind the Camera

When you watch me talk about AI in Arabic, AI is the one filming me.

By the time I sit down in front of the camera, the system I built has already researched the topic, gathered the material, and written the script the way I trained it to.

Once I finish recording, it edits the video, schedules it, and publishes it.

It also monitors comments, manages collaborations, and looks out for new opportunities. I designed it to shield me from the abuse that can come with being in the public eye online and to make sure I hear about good news and milestones worth celebrating.

So if you ever leave a comment saying you built your first AI agent by following one of my tutorials, **the same system that filmed me showing you how will bring me the good news.**

And that’s just part of what I’ve built to create my content.

## <a name="contact"></a>What have *you* put off building until the next generation of AI arrives?

**Let’s try building it today.**

[contact@aimansour.com](mailto:contact@aimansour.com) · [LinkedIn](https://www.linkedin.com/in/aimansour/) · [YouTube](https://www.youtube.com/@theaimansour) · [My website](https://aimansour.com/)
