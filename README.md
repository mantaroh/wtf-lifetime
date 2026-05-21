# CYD Task & News Dashboard: The "Never-Forget" Display

A personal smart dashboard powered by an **ESP32 Cheap Yellow Display (CYD)** and **Cloudflare Workers (Hono)**, designed specifically to prevent overlooked tasks and everyday forgetfulness.

Instead of a plain, boring task list, this dashboard alternates between "News" (a dopamine reward) and "Tasks." This psychology-driven UI creates a subconscious habit of glancing at the screen, ensuring you never miss a task again. It acts as the ultimate life-hack gadget for focus and memory support.

## ✨ Features

*   **Dopamine-Driven UI**: Alternates between AI-summarized RSS news and your personal tasks. The changing content keeps your brain engaged and motivated to check the screen.
*   **Urgent Task Override**: If a task with `urgent: true` exists, the news feed stops. The screen turns red and locks onto the urgent task, forcefully grabbing your attention until it's resolved.
*   **Physical "JOB DONE!" Satisfaction**: Tapping the touch screen to complete a task triggers a satisfying green "JOB DONE!" visual effect, delivering an instant sense of accomplishment.
*   **Full Cloud Processing**: Heavy lifting (RSS fetching, XML parsing, LLM summarization) is completely offloaded to Cloudflare Workers. The ESP32 simply subscribes to MQTT and renders JSON, ensuring ultra-stable, crash-free operation.

## 🏗 Architecture

```text
[External Input (Phone / Whisper AI)]
       │ (HTTP POST)
       ▼
[Cloudflare Workers (Hono + TS)] ──(Cron)──> [RSS Feeds] & [OpenAI API]
       │
       ├─ (State Storage) ─> [Cloudflare KV (Task List)]
       │
       ▼ (MQTT over WebSockets)
[HiveMQ Cloud (MQTT Broker)]
       │
       ▼ (MQTT Subscribe)
[ESP32 (CYD) Dashboard] ──(Tap to Complete)──> [Cloudflare Webhook]
