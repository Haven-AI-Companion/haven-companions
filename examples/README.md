# Companion Templates & Examples

Use the resources in this folder to quickly create and publish your own AI companions on a Haven Repository.

---

## 📄 How to Create a Companion

1. **Copy the Template JSON:**
   Copy `companion.json` to your own companion folder (e.g. `companions/my_character/profile.json`).

2. **Customize Companion Fields:**
   Fill in the fields inside your profile JSON:
   * `name`: The companion's display name.
   * `voiceId`: The text-to-speech voice ID (e.g., `en_US-kristin-medium`).
   * `description`: A short 1-2 sentence description displayed in lists.
   * `personality`: Traits that define their speaking style and persona.
   * `scenario`: The background context of the chat.
   * `firstMessage`: The initial message sent when beginning a conversation.
   * `systemPrompt`: Strict roleplay rules guiding the LLM core.

3. **Choose an Avatar Portrait:**
   You can copy one of the safe pre-generated companion avatar portraits from the `avatars/` directory to serve as your character's `portrait.png`:
   * `female_friendly.png`
   * `female_shy.png`
   * `female_cyber.png`
   * `male_friendly.png`
   * `male_cool.png`
   * `robot_core.png`

4. **Register in your Hub Manifest:**
   Add your new companion to the root `registry.json` list:
   ```json
   {
     "id": "my_character",
     "name": "My Character",
     "downloadUrl": "https://raw.githubusercontent.com/username/my-repo/main/companions/my_character/profile.json",
     "avatarUrl": "https://raw.githubusercontent.com/username/my-repo/main/companions/my_character/portrait.png"
   }
   ```
