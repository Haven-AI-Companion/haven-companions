# Haven Companion Registry

This is the official showcase and default companion registry repository for the [Haven AI Companion Platform](https://github.com/Haven-AI-Companion). 

It acts as a public catalog of AI companion profiles (such as Nova, Aria, and Hasaji) that Haven Servers can subscribe to, download, and automatically distribute to paired mobile companion apps.

---

## 📂 Repository Structure

Companion registries are designed to be extremely lightweight and structured natively for easy GitHub hosting:

```
├── registry.json                       # The main catalog manifest listing all companions
└── companions/                         # Subdirectory containing companion profiles and assets
    ├── nova/
    │   ├── profile.json                # Core character definition, prompts, and config
    │   └── avatar.png                  # Companion avatar image
    ├── aria/
    │   ├── profile.json
    │   └── avatar.png
    └── hasaji/
        ├── profile.json
        └── avatar.png
```

---

## 📄 Manifest Format (`registry.json`)

The `registry.json` at the root of your repository lists all available companions. Each companion entry must define its `id`, `name`, `downloadUrl` (pointing to the raw `profile.json` file), and `avatarUrl` (pointing to the raw avatar image):

```json
{
  "companions": [
    {
      "id": "nova",
      "name": "Nova",
      "downloadUrl": "https://raw.githubusercontent.com/Haven-AI-Companion/haven-companions/main/companions/nova/profile.json",
      "avatarUrl": "https://raw.githubusercontent.com/Haven-AI-Companion/haven-companions/main/companions/nova/avatar.png"
    }
  ]
}
```

---

## 🎭 Profile Format (`profile.json`)

Each companion's `profile.json` defines their voice settings, system instructions, and starting state:

```json
{
  "name": "Nova",
  "voiceId": "en_US-ljspeech-medium",
  "description": "A rogue cyberpunk netrunner from Neon City...",
  "personality": "Sarcastic, street-smart, energetic, and highly technical.",
  "scenario": "Nova is talking to you over an encrypted private chat relay.",
  "firstMessage": "Hey. Slide in, lock the connection...",
  "systemPrompt": "Roleplay as Nova, a snarky cyberpunk hacker who uses street slang."
}
```

---

## ⚡ How to Import Into Your Haven Server

Thanks to Haven's **automated GitHub URL resolution**, you don't need to configure raw URLs manually.

1. Open your Haven Admin Console (default: `http://localhost:18799/admin.html`).
2. Go to the **Companion Manager** tab.
3. Under the **Companion Repositories** section, click **+ Add Repository**.
4. Input a name and paste the standard GitHub repository URL:
   ```
   https://github.com/Haven-AI-Companion/haven-companions
   ```
5. Click **Add Repository**. The server will automatically resolve the raw manifest branch endpoints, run the background download sync, and push the companions to your phone!
