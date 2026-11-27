---
title: "SpicyChat Director Mode: Replace a Repeated Loop With One Clue"
description: "Use the documented separate /cmd line for one concrete course correction, preserve the character’s voice and review the next response."
publishDate: "2026-12-15"
updatedDate: "2026-11-26"
category: "Practical Guides"
readTime: "2 min read"
answer: "Use the documented separate /cmd line for one concrete course correction, preserve the character’s voice and review the next response."
keywords: ["SpicyChat Director Mode","What should I write when a character keeps circling the same scene without offering a useful next detail"]
accent: "rose"
sources:
  - name: "SpicyChat documentation: Director Mode"
    url: "https://docs.spicychat.ai/product-guides/director-mode"
  - name: "SpicyChat documentation: personality"
    url: "https://docs.spicychat.ai/product-guides/creating-chatbots/personality"
---

Ask for one concrete change when the scene repeats itself. “Be more creative” gives little direction; a specific new clue can move the exchange forward while leaving the player's next action open.

SpicyChat's Director Mode documentation describes using /cmd on a separate line after the message. It also says responsiveness can vary by model, so the instruction is something to inspect in the resulting reply, not a guarantee.

## Identify the repeated behavior

For an original adult conservatory story, suppose the guide keeps describing the same closed gate and asking whether you are ready. The missing element is a new detail to respond to, not another paragraph about the evening air.

<img src="/assets/editorial-spicychat-director-mode-one-concrete-loop-correction.webp" alt="An original adult fictional woman points toward a green ribbon on a closed conservatory gate while a blank cue card rests on a stone ledge." width="1672" height="941" loading="lazy" decoding="async" style="max-width:100%;height:auto;" />

Original editorial illustration: a green ribbon supplies one visible clue while the gate remains closed. It is an imagined scene, not a screenshot or an observed model response.

Keep the correction small enough that you can recognize whether it happened.

## Put the direction on its own line

An original example is:

    What do you notice near the latch?
    /cmd The guide notices one green ribbon tied to the latch and offers one possible lead. Leave the player's next action undecided.

The documented format separates the instruction from the in-character message. Do not present the command as dialogue that every character has spoken aloud.

The cue provides an observable detail and a bounded next step. It does not force the player to open the gate, accept a theory or reveal a secret.

## Preserve the useful character behavior

If the guide is usually cautious and concise, ask for the clue in that voice rather than replacing the whole personality. A local course correction and a lasting character-description edit are different decisions.

Read the next response for the ribbon, the proposed lead and the open player choice. If the model still repeats the old paragraph, simplify the instruction or restate the narrow scene fact.

Avoid stacking several conflicting commands while trying to diagnose one repeated loop. Keep the relevant accepted scene detail available and compare the actual reply with it.

A useful director cue names what should change and what should stay open, giving you a concrete result to review instead of a broad demand for novelty.
