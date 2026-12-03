# Get Started with NotifyLearn

NotifyLearn saves the links and images you want to come back to and reminds you at a time you choose. It works on the web, in a Chrome extension, in an Android app (early access) and with AI assistants through MCP. All of them use the same account.

---

## 🌐 Web App

The fastest way to get started, no installation needed.

👉 **[Open Notify Learn](https://notifylearn.akshilmy.com)**

Save links and images (paste, drag & drop, or upload) and organize them with tags. Set a reminder (delivered as a browser notification if you enable them) and share an item with a link. Anyone who has a share link can view that item.

---

## 📱 Mobile App (Android, early access)

The NotifyLearn Android app lets you save links and images from any app's share sheet, get push reminders around the time you pick, and share items with a link. The free plan has a monthly save limit and shows ads. NotifyLearn Pro is an optional in-app purchase. iOS is not available yet.

**Steps to get early access:**

1. Join the [NotifyLearn early access group](https://groups.google.com/g/notify-learn-early-access) with your Google account.
2. On your Android device, signed in to Google Play with that same account, open the [NotifyLearn page on Google Play](https://play.google.com/store/apps/details?id=com.notifylearn.app) and install the app. The page only opens for members of the group, so you may see a "not found" message until your membership is active.

---

## 🧩 Chrome Extension

Save links and images while you browse, from the toolbar or the right-click menu.

👉 **[Install from Chrome Web Store](https://chromewebstore.google.com/detail/jndhelenakecabkbigajbbncoihdadco)**

---

## 🤖 MCP Server

Connect an AI assistant to your NotifyLearn account. The assistant can save and read your links and images, manage tags and reminders, share items, and check notifications:

- **Saving:** `add_links`, `add_images` (local files by path), `preview_link`
- **Reading:** `get_history`, `get_images`, `get_item`, `get_stats`, `get_image_stats`
- **Editing:** `update_item` (tags, reminders, read state, image captions), `delete_item`
- **Sharing:** `share_item`, `get_share`, `unshare_item`, `claim_share`, `get_share_stats`
- **Reminders and notifications:** `list_reminders`, `get_notifications`, `mark_notifications_opened`, `get_notification_preferences`, `set_notification_preferences`
- **Tags:** `list_tags`, `list_image_tags`, `create_tag`, `rename_tag`, `delete_tag`
- **Login:** `login_to_notifylearn` (the token is saved in plain text in `~/.notifylearn.yaml` on your computer, not shown in the chat)

Tools that delete or change data (such as `delete_item` and `delete_tag`) act on your real account. The assistant you connect decides how it uses your data, under its own provider's policies.

[![npm version](https://img.shields.io/npm/v/notify-learn-mcp.svg)](https://www.npmjs.com/package/notify-learn-mcp)

Requires Node.js. The commands below use `npx`, so no separate install is needed.

### 1️⃣ Claude Code

Add it with one command:

```bash
claude mcp add notifylearn -- npx -y notify-learn-mcp
```

### 2️⃣ Claude Desktop

Edit your `claude_desktop_config.json` file and add this (merge it into the existing `mcpServers` object if you already have one):

```json
{
  "mcpServers": {
    "notifylearn": {
      "command": "npx",
      "args": ["-y", "notify-learn-mcp"]
    }
  }
}
```

### Other MCP clients

Any client that can run a stdio MCP server can use the command `npx -y notify-learn-mcp`. Setup steps differ by client.

---

## 🙌 Need Help?

Questions, feedback or a data request? Email **support@akshilmy.com**, or join the conversation in the [Early Access Group](https://groups.google.com/g/notify-learn-early-access).

## 📄 Legal

- [Terms of Service](https://notifylearn.akshilmy.com/terms)
- [Privacy Policy (web and extension)](https://notifylearn.akshilmy.com/privacy)
- [Mobile App Privacy Policy](https://notifylearn.akshilmy.com/mobile-privacy)
- [Support](https://notifylearn.akshilmy.com/support)
