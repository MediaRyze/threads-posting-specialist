# Threads Posting Specialist

Six skills for regular work on Threads: find something to say, write it, plan the week, publish it safely and see what people reacted to. You bring your work, your opinions and your facts. Your AI assistant turns them into short posts and connected posts that sound like you.

This plugin is independent of Threads, Instagram and Meta. They do not make, sponsor or endorse it.

"Specialist" means that the skills know one job, posting on Threads. The plugin does not post by itself, does not work in the background and does not answer replies for you.

## How to start

1. Install the plugin.
2. Tell the assistant what you do and what happened this week. Paste two or three earlier posts that sound like you. That is enough for the first texts.
3. If you like, set up an MCP connector that can read or post to Threads in the settings of your AI app. With it, the assistant can look at your numbers and publish a post that you approved. Without it, you copy the text into the app.

## What you can ask

- "I have nothing to say on Threads. Give me ideas from my work."
- "Write a Threads post about the question a customer asked me today."
- "Split this article into a few connected posts for Threads."
- "Plan my Threads posts for next week. I have two hours."
- "Which of my Threads posts worked in the last three months?"
- "Check this post and schedule it for Tuesday at 9."

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `threads-topic-ideas` | "What should I post on Threads?" | Conversation starters from your work, with the three to write first |
| `threads-post-writer` | "Write a Threads post" | Three to five short posts with different ideas and a topic tag |
| `threads-chain-writer` | "This is too long for one post" | Three to seven connected posts, the first complete in itself |
| `threads-posting-plan` | "Plan my week on Threads" | A calendar that fits your hours, with time for replies |
| `threads-results-review` | "Which posts worked?" | What to repeat, change or stop, with your posts as proof |
| `threads-publish-check` | "Schedule this post" | A check, a full preview, and one post published after your yes |

## What data each skill uses

| Data | Skills |
|---|---|
| Your notes, facts and opinions | `threads-topic-ideas`, `threads-post-writer`, `threads-chain-writer`, `threads-posting-plan` |
| Two or three earlier posts for your voice | `threads-post-writer`, `threads-chain-writer` |
| Posts with views, likes, replies, reposts and quotes | `threads-results-review`, helpful for `threads-posting-plan` |
| Finished text, media, date and time zone | `threads-publish-check` |

The numbers can come from a connector, a report from the tool you post with, screenshots of Insights or a list that you type.

## Stay in control

The plugin consists of text instructions. There is no connector in it, no script and no hook. The connector you set up decides what the assistant can read or publish.

Only `threads-publish-check` publishes or schedules. It shows the account, the text, the media and the time, and waits for your yes to exactly this preview. If anything changes, it asks again. The planning skill can save a calendar if you ask for it. This is an instruction and not a technical lock, so check the permissions of your connector.

Facts, numbers and stories come from you. What is still open is marked "to confirm". The plugin cannot say how many people will see a post or reply to it.

## If something does not work

- **The post is too long:** Threads takes 500 characters for each post. Ask for a shorter version or a chain.
- **A photo or video is refused:** many tools need a public https address for the file. Post it in the app instead.
- **It is unclear if a post went out:** do not send it again. Ask the assistant to list your recent and scheduled posts, or look in the app.
- **The connector stops working:** see if it is still signed in. According to Meta, from 22 March 2027 only public profiles of people aged 18 or older can be used with connected tools.
- **Numbers are missing:** Threads does not show everything, for example link clicks for single posts. The review names what it could not see.

## Privacy and support

The plugin does not collect or keep any data. Details are in [PRIVACY.md](PRIVACY.md). Questions and problems are welcome in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
