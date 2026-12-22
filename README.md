# AI Round Table

![AI Round Table: Claude, ChatGPT, Grok And Muse Spark Around One Table](assets/banner.png)

**[Open The Live Demo](https://ajaydaniel1991.github.io/ai-round-table/)** · Works On Laptop And Phone · One HTML File, No Server

Claude, ChatGPT, Grok And Muse Spark Sit At One Table And Take Turns On Your Topic. Each One Reads What The Others Said Before It Replies, So They Agree, Push Back And Build On Each Other. You Can Step In Anytime.

## Features

- **Four AI Seats:** Claude, ChatGPT, Grok And Muse Spark, With Replies Streaming In Live.
- **You Run The Table:** Step In With Your Own Message, Tap A Seat To Pick Who Speaks Next, Or Run Several Rounds Automatically.
- **Four Table Styles:** Friendly Discussion, Debate, Brainstorm Or Expert Panel.
- **Your Language:** Replies In English, Tamil Or Tanglish.
- **Cost Meter:** Shows What Each Chat Has Cost, In Dollars.
- **Any Model:** Swap Any Seat To Any Model On OpenRouter. If A Model Is Refused, The Page Tries A Backup From The Same Maker.
- **Phone Ready:** Add It To Your Home Screen And It Opens Like An App.

## Get Started In 3 Steps

1. **Get A Key:** Sign In At [OpenRouter](https://openrouter.ai), Open Keys And Create A Key. Setting A Credit Limit On It Is A Good Idea.
2. **Add Credit:** A Few Dollars Goes A Long Way. API Use Is Billed Separately From ChatGPT Plus, SuperGrok Or Other AI Subscriptions.
3. **Paste It In:** Open The [Live Demo](https://ajaydaniel1991.github.io/ai-round-table/), Tap **Settings And Key**, Paste Your Key And Tap **Save**. Type A Topic And Tap **Start The Discussion**.

## Your Key Stays With You

- Your Key Is Saved Only In Your Own Browser, On Your Own Device.
- It Is Sent Only To The Gateway Address In Settings (OpenRouter By Default), Never To This Repo Or Anyone Else.
- Everyone Who Opens The Demo Uses Their Own Key, So Nobody Can Spend Your Credit.

## Default Models

| Seat | Model On OpenRouter |
|---|---|
| Claude | `anthropic/claude-sonnet-5.6` |
| ChatGPT | `openai/gpt-6.2-sol` |
| Grok | `x-ai/grok-4.7` |
| Muse | `meta/muse-spark-1.3` |

Change Any Of Them In **Settings And Key**. The Model Box Fills In With Every Model OpenRouter Offers.

## Run Your Own Copy

- **Quickest:** Download `index.html` And Open It In Chrome. That's It.
- **Your Own Link:** Fork This Repo, Then Turn On **Settings → Pages → Deploy From Branch → main / (root)**.

## How It Works

The Page Is A Single HTML File With Plain JavaScript. For Each Turn It Sends The Whole Conversation To OpenRouter's Chat Completions API, With The Speaking Model's Own Past Replies As Its Turns And Everyone Else's Messages Labelled By Name. Replies Stream Back And Show As They Arrive. Your Settings, Key And Current Chat Are Kept In Your Browser's Local Storage.

## License

[MIT](LICENSE)
