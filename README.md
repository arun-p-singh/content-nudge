# 🎬 Content Nudge

**An n8n automation that sends me one reel idea from my own backlog every evening, so I stay consistent even on days I have nothing new to make.**

## The problem

I get content ideas for my social pages at random times of the day and keep adding them to a list. Over time that list got long, and going back to read through it became hard. Most ideas were never used.

I wanted two things:
1. A way to **resurface my past ideas** without scrolling a huge list.
2. A **daily nudge** that keeps me making content, even on days I don't have a fresh idea.

## What it does

Every day at **7 PM**, I get a Telegram message:

> 🎬 Aaj ka reel idea: *[an idea from my backlog]*<br>
> 📍 *[which page it's for]*

The idea comes from my Notion database of 100+ ideas, chosen at random, while skipping anything I've already posted or seen recently.

## How it works

```mermaid
flowchart TD
    A["⏰ Schedule Trigger<br/>7 PM daily"] --> B["📒 Notion<br/>Get ideas where Used = ☐"]
    B --> C{"🔍 Filter<br/>Last Sent > 14 days ago<br/>or never sent?"}
    C -- "yes" --> D["🔀 Sort<br/>Random shuffle"]
    C -. "no: resting" .-> X(("skip"))
    D --> E["☝️ Limit<br/>Keep 1"]
    E --> F["📲 Telegram<br/>Send idea to me"]
    F --> G["📒 Notion<br/>Set Last Sent = today"]
    H(["👤 Me"]) -. "posted it → tick Used" .-> B
```

| # | Node | What it does |
|---|------|--------------|
| 1 | **Schedule Trigger** | Starts the workflow every day at 7 PM (Asia/Kolkata) |
| 2 | **Notion – Get many** | Fetches all ideas where **Used** is unticked |
| 3 | **Filter** | Removes ideas sent in the last 14 days (the cooldown) |
| 4 | **Sort (Random)** | Shuffles the remaining ideas |
| 5 | **Limit** | Keeps only the top one |
| 6 | **Telegram** | Sends the idea to me |
| 7 | **Notion – Update** | Stamps today's date in **Last Sent** for that idea |

Think of it like a bowl of chits: remove the ones you've seen recently, shake the bowl, pick one.

## The design decision: a 14-day cooldown

The first version would have marked an idea as "used" the moment it was sent. That was wrong: if I skipped an idea that day, it would be lost forever.

So the workflow separates **sent** from **posted**:

| What I do with the idea | What happens |
|---|---|
| **Post it** | I tick **Used** in Notion myself, and it retires permanently |
| **Skip it** | It rests for 14 days, then can come back |

The workflow only ever writes the **Last Sent** date. **Used** is always my manual decision. Skipped ideas aren't lost, and posted ones never repeat.

## Notion database setup

| Column | Type | Purpose |
|---|---|---|
| Idea | Title | The idea itself |
| Used | Checkbox | Ticked by me once posted |
| Page | Select | Which page it's for |
| Last Sent | Date | Written by the workflow |

## Run it yourself

1. Install n8n locally: `npx n8n`, then open `localhost:5678`
2. Import `content-nudge.json` (**⋯ → Import from file**)
3. Create a Notion database with the columns above, and connect it to an [internal integration](https://www.notion.so/my-integrations)
4. Create a Telegram bot with [@BotFather](https://t.me/BotFather) and get your chat ID from [@userinfobot](https://t.me/userinfobot)
5. Add your Notion and Telegram credentials in n8n
6. Replace `YOUR_NOTION_DATABASE_ID` and `YOUR_TELEGRAM_CHAT_ID` in the nodes
7. Test with **Execute**, then **Publish**

> No API keys or tokens are stored in this repo. n8n keeps credentials encrypted locally, and the workflow file only references them by name.

## What I learned

This was my first n8n project. I didn't want to build a generic tutorial workflow. I wanted something I'd **actually use every day**. Along the way I learned how data flows between nodes as items, how to write expressions, how to filter by dates, and how to retry failed steps.

## What's next

- **v2:** add an AI step that turns the idea into a hook and a short script outline, so the nudge arrives with a head start
- Self-hosting is on my laptop, so if it's asleep or offline at 7 PM, the run fails. A small always-on server would fix that

---

Built by **Arun Pratap Singh** · learning GTM engineering in public
