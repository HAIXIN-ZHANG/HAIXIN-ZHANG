<picture>
  <source media="(max-width: 600px)" srcset="./assets/perth-mobile.png">
  <img src="./assets/perth-swan-river.png" width="100%" alt="AI Product Engineering — Jason (Haixin) Zhang, Perth, WA. The Perth skyline and two black swans on the Swan River.">
</picture>

I’m a software engineer in Perth, WA. I build AI products and test what happens after an agent gives someone an answer. Can they act on it? What happens if a step fails?

## Selected work

**[Now That AI Is Here](https://haixin-zhang.github.io/now-that-ai-is-here/books/)** · A website says you’re enrolled. Will the teacher see your name tomorrow? I wrote a free 49-chapter book that follows that click from the browser to the database. Then the school adds an AI assistant, and someone has to decide whether its answers are good enough for students. I used AI to help draft and revise it, and I built the site you read it on.

[Start reading](https://haixin-zhang.github.io/now-that-ai-is-here/read/) · [中文目录](https://haixin-zhang.github.io/now-that-ai-is-here/zh/read/) · [How do you test an AI assistant?](https://haixin-zhang.github.io/now-that-ai-is-here/read/p8-good-answer/) · [Source](https://github.com/HAIXIN-ZHANG/now-that-ai-is-here)

**[SkillDock](https://github.com/HAIXIN-ZHANG/codex-extensions-lab)** · I build skills for Codex and Claude Code. In a simulated switch between devices, the agent missed a step. I revised the instructions to tell learners to sync on the original device before refreshing on the new one. [See the case](https://github.com/HAIXIN-ZHANG/codex-extensions-lab/blob/667ca6cc95b7628531664778e2b036a45d823962/evals/rewrite-maps/learning.md?plain=1#L59-L69).

<details>
<summary>How I tested agent replies and protected local data</summary>

**Agent replies.** For SkillDock 0.9.0, I ran each of 39 synthetic cases twice per instruction set. An AI evaluator scored the whole suite and marked 58 of 78 replies as fully passing before the changes and 66 of 78 afterwards. The same cases guided the revision, so this isn’t a held-out result. Tools were disabled. In each set, 12 replies were only partly testable. [Evaluation method and results](https://github.com/HAIXIN-ZHANG/codex-extensions-lab/blob/667ca6cc95b7628531664778e2b036a45d823962/docs/validation.md#f7-source-guided-comparison).

**Local data.** A separate [automated test](https://github.com/HAIXIN-ZHANG/codex-extensions-lab/blob/667ca6cc95b7628531664778e2b036a45d823962/tests/learning-progress.test.ts#L105-L124) checks that a conflicting import leaves the existing learning records intact.

</details>

**[DraftWise](https://haixin-zhang.github.io/DraftWise/)** · An edit can turn “I should be able to investigate tomorrow” into “I will resolve the issue tomorrow.” Your teammate might stop looking for cover. DraftWise compares the two versions in your browser and gives you a prompt for checking changed promises. The prompt caught 35 of 36 changes planted in fictional messages. Some of its examples match those messages, so I still need to test it on new ones. [Method and limits](https://github.com/HAIXIN-ZHANG/DraftWise/blob/033c99f68c8c3aff7b0decafc5e0407e68e23478/evaluation/README.md)

**[AreaScope](https://github.com/HAIXIN-ZHANG/areascope)** · My prototype mistook a corrected quote for a price drop. I changed the review step so Perth home buyers can check the original message and decide what changed. [Try the demo with fictional data](https://haixin-zhang.github.io/areascope/) · [Case study](https://github.com/HAIXIN-ZHANG/areascope/blob/ba2435ded89dc0d2db65ab6680f1c50c150c012b/docs/CASE_STUDY.md)

**[DocHome](https://github.com/HAIXIN-ZHANG/Doc-home)** · I extended a take-home assessment into a file review tool for web studios. A lost database reply can make a successful upload look like a failure. The worker checks for an existing record before retrying. [Recovery test](https://github.com/HAIXIN-ZHANG/Doc-home/blob/8686ab05ae2b2eb7b5d92732cab65766351acaea/apps/api/src/videos/videos.integration.spec.ts#L424-L446)

## Get in touch

Adding AI search to an existing product or deciding how to test an AI agent? [Let’s talk on LinkedIn](https://www.linkedin.com/in/haixin-zhang/).
