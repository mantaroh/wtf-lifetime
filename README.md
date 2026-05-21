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
```

🛠 Hardware Requirements

- ESP32 Cheap Yellow Display (CYD): 2.8-inch model with a touch screen.
- Mobile / Li-Po Battery: For portable use around the house (e.g., moving from the desk to the living room).
- Custom 3D Printed Case: To make it a durable, standalone gadget (STL files will be available in the hardware/ directory).

💻 Tech Stack

- Backend: Cloudflare Workers, Hono, TypeScript, Cloudflare KV
- Frontend (IoT): C++ (Arduino IDE), TFT_eSPI, MQTT Client, ArduinoJson, efont (Japanese font library)
- Infrastructure: HiveMQ Cloud, OpenAI API (gpt-4o-mini)

🚀 Setup Instructions
1. Backend (Cloudflare Workers)

```Bash
cd backend
npm install
# Configure your wrangler.toml with necessary environment variables
# (OPENAI_API_KEY, HIVEMQ_HOST, etc.)

# Create a KV namespace for task storage and bind it in wrangler.toml
npx wrangler kv:namespace create TASK_KV

# Deploy to Cloudflare
npm run deploy
```

2. Frontend (ESP32)

- Open frontend/cyd_dashboard.ino in the Arduino IDE.
  - Install the following libraries:
     - TFT_eSPI (Configure your CYD pins in User_Setup.h)
     - MQTT (by Joel Gaehwiler)
     - ArduinoJson

    - Create a credentials.h file to store your Wi-Fi SSID/Password and MQTT broker credentials.
    - Flash the code to your ESP32 CYD.

📝 Usage
Adding a Task (Webhook)

Send a POST request from an external system (e.g., an overnight Whisper batch script, iOS Shortcuts, or IFTTT) to register a new task.
Bash

```bash
curl -X POST https://<your-worker-url>/webhook/task \
  -H "Content-Type: application/json" \
  -d '{"id":"t1", "title":"Call Alice at 3 PM", "urgent":true}'
```

The task is saved to Cloudflare KV and instantly pushed to the ESP32 screen via MQTT.
Completing a Task

Simply tap the task card on the ESP32 screen. The display will show "JOB DONE!", clear the task from the backend, and resume the normal News/Task rotation.
⚠️ Security Warning

Never hardcode secrets (Wi-Fi passwords, MQTT credentials, OpenAI API keys) into public repositories.

    For the ESP32, keep secrets in a credentials.h file and add it to your .gitignore.

    For Cloudflare Workers, use the wrangler secret put command to securely inject API keys.
