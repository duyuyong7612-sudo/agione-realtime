# AGI One Realtime

**Now live worldwide.**

**New: Max.** Hybrid architecture with high reasoning: it reacts right away, then thinks before it answers. [See pricing](https://realtime.agioneos.com/pricing?ref=gh-max)

Real-time voice conversations for your app. It listens while the user talks, answers with an expressive voice, and stops the moment the user interrupts. Users can change the subject or switch languages mid-conversation, and it follows them. It also supports tool calls and image input.

**Talk to it free for 1 minute in your browser, no sign-up:** [realtime.agioneos.com/playground](https://realtime.agioneos.com/playground?ref=gh)

Compatible with the OpenAI Realtime API: use the official OpenAI SDK and change only the base URL and API key. AGI One is not affiliated with OpenAI.

![The AGI One Realtime playground: talk to it free for 1 minute, no sign-up](assets/playground.png)

## What it does

- **Interrupt any time.** Talk over a reply and it stops and listens.
- **Natural turn-taking.** It waits until the user has finished a thought, then answers.
- **Expressive voice.** 23 selectable voices on Pro and Core. It understands 39 languages, and replies follow the language the user speaks.
- **Tool calls and images.** Let it call your functions mid-conversation. Pro and Core also take images.
- **Browser and server.** Connect straight from the browser over WebRTC, or from your server over WebSocket.

## Models and pricing

One price per connected minute, billed per second. No separate token charges.

| Model | Good for | Voices and languages | Price per minute |
|---|---|---|---|
| **Max** `agione-realtime-1-max` | Flagship, on the TwinCortex architecture: one cortex reacts, the other reasons in depth. High reasoning on every answer, included in the price | One voice, tuned for English and Chinese | $0.065 |
| **Pro** `agione-realtime-1-pro` | Conversations that should feel human | 23 voices, speaks 39 languages | $0.02 until January 8, 2027, then $0.025 |
| **Core** `agione-realtime-1-core` | Quick back-and-forth | 23 voices, speaks 40 languages | $0.018 |
| **Go** `agione-realtime-1-go` | High volume, simple conversations | A male and a female voice, speaks 35 languages | $0.01 |

Same API and events for all four: change the model name to switch. Your first top-up comes with a $1 sign-up gift.

## Get started

1. Sign in to the [console](https://realtime.agioneos.com/console?ref=gh) with Google, Apple, GitHub or email. Signing up is free.
2. Add credit, then create an API key. Keep it on your server, never in an app or web page.
3. Point the official OpenAI SDK at AGI One Realtime by changing the base URL and API key. The [docs](https://realtime.agioneos.com/docs?ref=gh) have the details and ready-to-copy examples.

![The AGI One Realtime docs](assets/docs.png)

## Voices and languages

Hear every voice and see the full language list on the [voices page](https://realtime.agioneos.com/voices?ref=gh).

## Privacy

From our [privacy policy](https://realtime.agioneos.com/legal/privacy): we do not store recordings, conversation text or replies after a session ends, and we do not use them to train models. Service logs keep timing figures, sizes and error types, not what was said, and are deleted after 14 days.

## FAQ

**Do I need an account to try it?**
No. The [playground](https://realtime.agioneos.com/playground?ref=gh) gives everyone one free minute, no sign-up and no key.

**Can I keep using the OpenAI SDK?**
Yes. Change the base URL and API key; the [docs](https://realtime.agioneos.com/docs?ref=gh) show how.

**How is it billed?**
Per second of connected time, at the rate of the model you use, from your prepaid balance. There are no separate token charges.

**Is the code open source?**
No. This repository is an introduction only. The service itself is closed source.

## Links

- [Playground](https://realtime.agioneos.com/playground?ref=gh): try it in your browser
- [Docs](https://realtime.agioneos.com/docs?ref=gh): WebSocket and WebRTC, tools, events, limits
- [Console](https://realtime.agioneos.com/console?ref=gh): API keys, usage and billing
- [Hugging Face](https://huggingface.co/agioneos): AGI One on Hugging Face

## Also from AGI One

**AGI One: AI Computer Agent.** Give a goal by voice or text on your iPhone, and AGI One works through it on your own Mac: it opens websites, reads pages and fills in forms. Follow its progress and review the result on your phone.

[Get the iPhone app](https://apps.apple.com/us/app/agi-one-ai-computer-agent/id6756503753) · [Download the Mac connector](https://agioneos.com/download)
