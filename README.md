# 📝 ComfyUI Prompt Edit Node (EN)

> Forked from [xuchenxu168/Comfyui_Prompt_Edit](https://github.com/xuchenxu168/Comfyui_Prompt_Edit) with full English localization and workflow reliability improvements.

**A ComfyUI custom node that pauses your workflow so you can review and edit a text prompt before execution continues.**

---

## 📖 Introduction

**Prompt Edit** pauses workflow execution at the node, lets you edit the incoming text, and then continues with your edited version. It is useful whenever a prompt needs a human check before the expensive part of a workflow runs, for example when an LLM writes the prompt for an image, video or music model.

## 🆕 What's different from the original

| Change                                    | Details                                                                                                                                                                                                                                                     |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🌐 **English UI**                         | Dialog title, buttons, alerts and the timeout message are translated to English, and so are the code comments.                                                                                                                                              |
| ⏹️ **Stop/Interrupt works while waiting** | The original wait loop never checked for an interrupt, so pressing Stop in ComfyUI had no effect until you clicked Continue or the 1 hour timeout hit. The node now aborts immediately when the run is interrupted.                                         |
| 🧹 **Session cleanup**                    | The pending session is now removed in a `finally` block, so it is cleaned up on confirm, interrupt, timeout and errors.                                                                                                                                     |
| 🔀 **"Autostart Large Editor" switch**    | New boolean input on the node. Off (default): edit the text directly in the node and click **Continue**. On: the large popup editor opens automatically when the workflow pauses, as in the original. The **Open Large Editor** button works in both modes. |

The new switch is the last widget on the node, so workflows saved with the original node still load and simply get the default value.

> **Note:** This fork registers the same node and API routes as the original. Do not install both side by side.

## ✨ Key Features

- 🔌 **Wired input**: receives the text from another node via a connection
- ⏸️ **Pause execution**: the workflow waits at this node until you confirm
- 📝 **Two ways to edit**
  - Multiline text box inside the node, for quick edits
  - Popup large editor, for longer texts
- ✅ **Simple controls**
  - **Continue** confirms the edit and the workflow continues
  - **Cancel** closes the popup (the workflow keeps waiting)
- ⏹️ **Stop-safe**: the interrupt button aborts a waiting node immediately
- 🛡️ **Robust design**: the dialog can always be closed, and sessions are always cleaned up

## 🚀 Installation

### Method 1: Git

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/VRAM-Hoarder/Comfyui_Prompt_Edit_EN.git
```

Restart ComfyUI afterwards.

### Method 2: Manual download

1. Download the ZIP of this repository.
2. Extract it into `ComfyUI/custom_nodes/`.
3. Restart ComfyUI and hard-reload the browser page (Ctrl+Shift+R).

## 📦 Directory structure

```
Comfyui_Prompt_Edit_EN/
├── __init__.py          # Node implementation (backend)
├── web/
│   └── prompt_edit.js   # Frontend UI
├── pyproject.toml
├── LICENSE
└── README.md
```

## 🎯 Usage

### 1. Add the node

```
Right-click → Add Node → Ken-Chen → Prompt Edit ✏️
```

### 2. Connect it

```
[Text source node] → [Prompt Edit] → [Target node]
```

Example: `[LLM prompt enhancer] → [Prompt Edit] → [text splitter / generator]`

### 3. Run the workflow

1. Click **Queue** / **Run**.
2. When execution reaches Prompt Edit, the workflow pauses. The node's text box is filled with the incoming text.

### 4. Edit the text

**Option A: edit in the node (default)**

1. Edit the text in the node's text box.
2. Click **✓ Continue** on the node.

**Option B: edit in the large editor**

- Click **📝 Open Large Editor** on the node, edit the text, and click **✓ Continue** in the dialog.
- Or switch on **Autostart Large Editor** and the dialog opens by itself whenever the workflow pauses.

**Option C: mixed**

- Edit part of the text in the node, open the large editor to continue, and confirm there.

Closing the popup with **✗ Cancel** does not stop the workflow. It keeps waiting, and you can continue in the node.

### 5. Continue or abort

- **✓ Continue** passes the edited text to the downstream nodes.
- **Stop / Interrupt** in ComfyUI aborts the run, even while the node is waiting.

## 🎨 Node interface

```
┌─────────────────────────────────────┐
│  Prompt Edit ✏️                     │
├─────────────────────────────────────┤
│ ● text (input)                      │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ multiline text box              │ │
│ └─────────────────────────────────┘ │
│                                     │
│ [ ] Autostart Large Editor          │
│ [📝 Open Large Editor]              │
│ [✓ Continue]                        │
│                                     │
│ ● edited_text (output)              │
└─────────────────────────────────────┘
```

<img width="1595" height="965" alt="Node" src="https://github.com/user-attachments/assets/0479b32c-1907-4e17-8cb8-eeedd9274c68" />

## ⚙️ Technical details

### Node parameters

| Parameter                | Type             | Description                                                                          |
| ------------------------ | ---------------- | ------------------------------------------------------------------------------------ |
| `text`                   | STRING (input)   | Text received from another node (forced connection input)                            |
| `edited_text_widget`     | STRING (widget)  | Multiline text box inside the node                                                   |
| `autostart_large_editor` | BOOLEAN (widget) | Open the large popup editor automatically when the workflow pauses. Default: `False` |
| `edited_text`            | STRING (output)  | The edited text                                                                      |

### How it works

1. **Receive text**: the node receives the text via the `text` input.
2. **Create session**: a unique `session_id` is generated.
3. **Send to frontend**: the text and the autostart flag are sent to the browser via WebSocket.
4. **Pause**: the backend polls every 100 ms for the confirmation and checks for an interrupt on every cycle.
5. **User edits**: the frontend shows the text in the node and, if enabled, in the popup.
6. **Confirm**: clicking **Continue** calls the confirm endpoint.
7. **Continue**: the backend returns the edited text.
8. **Cleanup**: the session is removed (also on interrupt, timeout and errors).

### API endpoints

| Endpoint               | Method | Description                                   |
| ---------------------- | ------ | --------------------------------------------- |
| `/prompt_edit/update`  | POST   | Update text (auto-save, 500 ms debounce)      |
| `/prompt_edit/confirm` | POST   | Confirm the edit and continue execution       |
| `/prompt_edit/cancel`  | POST   | Close the dialog (the workflow keeps waiting) |

### Timeout

- Default timeout: **1 hour**. After that, the node raises an exception and the workflow stops.
- To change it, edit `__init__.py`:

```python
timeout = 3600  # seconds
```

### Dialog size

The popup size can be changed in `web/prompt_edit.js` (the `min-width` of the dialog and the `min-height` / `max-height` of the textarea).

## 🐛 Troubleshooting

**The node has no input port or the new switch is missing**
Restart ComfyUI, then hard-reload the browser (Ctrl+Shift+R).

**The Autostart switch has no effect**
Your browser is probably still using a cached copy of the old JavaScript. Hard-reload the page and open the browser console (F12). On startup you should see `Prompt Edit extension loaded (autostart switch build)`. When the workflow pauses, the console prints a `Prompt Edit autostart: {…}` line showing the value the server sent.

**The popup does not close**
Check the browser console for errors, restart ComfyUI and reload the page.

**The text box in the node is a single line**
Make sure `multiline` is `True` for `edited_text_widget` in `__init__.py`, then restart ComfyUI and reload the page.

**"Confirmation failed" after pressing Stop**
If you press Stop while the popup is open, the popup stays on screen. The session no longer exists, so Continue shows this message. Just close the popup.

## ⚠️ Known limitations

- The pause message is sent to the most recently connected browser client. With several open tabs (or a second device), the popup may appear in a different tab than the one that queued the workflow.
- Only tested with a single browser tab, and not with subgraphs.

## 📚 Use cases

- ✅ **LLM prompt enhancers**: check and fix generated prompts before the expensive generation step
- ✅ **Image, video and music generation**: fine-tune prompts before running
- ✅ **Workflow debugging**: inspect and modify intermediate text
- ✅ **Quality control**: manually review auto-generated content
- ✅ **Creative iteration**: quickly try prompt variations

## 🤝 Contributing

Issues and pull requests are welcome. For problems with the original Chinese-language node, see the [upstream repository](https://github.com/xuchenxu168/Comfyui_Prompt_Edit).

## 🙏 Credits

All credit for the original node goes to [xuchenxu168](https://github.com/xuchenxu168). This fork only adds the English localization and the changes listed above.

## 📄 License

See the [LICENSE](LICENSE) file. The repository ships the Apache License 2.0 text. The original README stated "MIT License", so the upstream licensing is inconsistent. Please check the upstream repository for the author's intent.
