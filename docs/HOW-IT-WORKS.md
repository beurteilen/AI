# How BUA Dive works

Notes from reading the source of `beurteilen/AI` (fork of `AliSharjeell/BUADive`) at commit `748624f`, version 4.0.0.

## How much of the code these notes cover

The project has about 69,000 lines of Rust in 7 packages ("crates"). Nobody can hold all of that at once, so the reading was done in three depths:

| Depth | What |
|---|---|
| Read closely | updater, voice pack download, system prompt, approval rules, the list of consequential labels, file tools, how Google's CLI is launched, where files are stored |
| Read by function list and key sections | the main task loop (`harness.rs`, 6,430 lines), the tool executor (`executor.rs`, 4,235 lines), the local shortcut engine |
| Read by file header only | UI rendering, cursor animation, drawing helpers, chess and game helpers, macOS code, tests |

Statements below come from the first two groups. Where something is a conclusion and not a direct reading, it says so.

### Line-by-line reading ledger

The goal is to read every line. That is done in batches, and this table is the honest record. A file only gets "done" when every line of it was read.

| File | Lines | Status |
|---|---|---|
| `buadive-agent/src/executor.rs` | 4,235 | done |
| `buadive-agent/src/gate.rs` | 446 | done |
| `buadive-agent/src/consent.rs` | 290 | done |
| `buadive-providers/src/stream_parser.rs` | 880 | done |
| `buadive-agent/src/plan_guard.rs` | 641 | done |
| `buadive-cursor/src/apps.rs` | 349 | done |
| `buadive-cursor/src/apps/windows.rs` | 230 | done |
| `buadive-app/src/install.rs` | 217 | done |
| `buadive-app/build.rs` | 22 | done |
| `buadive-agent/src/prompt.rs` | 230 | system prompt done, rest open |
| `buadive-app/src/updates.rs` | 662 | first 480 lines done |
| `buadive-agent/src/harness.rs` | 6,430 | done |
| everything else | about 55,500 | open |



Fully read so far: about 13,700 of 69,000 lines.

Suggested order for the next batches: `local.rs`, `controller.rs`, `agenda.rs`, `verify.rs`, `task_record.rs`, `buadive-cursor/src/input/windows.rs`, `acp.rs`, `discovery.rs`, `mcp.rs`, `confirm.rs`, then the rest.

## The big picture

BUA Dive is the hands and eyes. The thinking happens in an AI model on someone else's servers. For you that is Gemini, reached through Google's Antigravity CLI (`agy`).

One task goes through this loop:

1. **You give a goal**, typed or spoken.
2. **Shortcut check.** Simple commands such as "open X" are handled on your PC with no model call. This is why opening a folder took about 3 seconds.
3. **Read the screen.** The app asks Windows for the list of controls in the active window (buttons, text fields, links). This is called UI Automation (UIA). It is text, so it is small and fast. A screenshot is only taken when the control list is not enough, for example in drawing apps.
4. **Ask the model.** The app sends the system prompt, your goal, the control list and sometimes a small screenshot.
5. **Model answers with a plan** as JSON: one action, or a batch of steps.
6. **Each step passes a gate**, then the approval check, then it is executed as real mouse and keyboard input or a direct Windows call.
7. **Result goes back to the model**, with the refreshed control list. Repeat from 4 until the model says `done`.

## The seven crates

| Crate | Lines | Job |
|---|---|---|
| `buadive-agent` | 24,800 | The brain stem: task loop, tool execution, safety gates, local shortcuts |
| `buadive-app` | 11,900 | The window you see, the notch, settings, confirmation popup, updater, installer |
| `buadive-providers` | 8,500 | Talking to AI models: Antigravity, Codex, Claude, direct API keys |
| `buadive-cursor` | 8,400 | Mouse and keyboard input, screenshots, on-screen overlays, launching apps and files |
| `buadive-core` | 5,600 | Settings, memory files, logs, network health check |
| `buadive-uia` | 5,100 | Reading the controls on screen through Windows UI Automation |
| `buadive-voice` | 5,000 | Microphone capture, speech detection, local speech to text |

## How it uses your Google subscription

File: `buadive-providers/src/acp.rs`

- The app starts `agy acp` as a background process and keeps it running ("warm") so later requests are fast. ACP is a protocol for talking to coding agents over standard input and output.
- It runs in an empty temp folder, `%TEMP%\buadive-acp-cwd`, not in your user folder.
- **Google's CLI is an agent of its own and can ask to run commands or edit files. BUA Dive answers every such request with "reject".** So `agy` is used only as a pipe to the model. It never acts on its own.
- API key variables are removed from the environment before `agy` starts, and its auto-update is switched off.
- Your login is the one you made with `agy login`. The app never sees your password.

## What the model is allowed to do

File: `buadive-agent/src/prompt.rs` and `executor.rs`

About 35 tools. Grouped:

- **Open things:** `open_url`, `open_app`, `open_path`, `switch_tab`, `list_apps`
- **Files:** `list_files`, `read_file`
- **Windows:** `list_windows`, `window_control` (focus, minimize, maximize, close)
- **Input:** `click`, `type_text`, `toggle`, `select`, `expand`, `hotkey`, `scroll`, `drag`, `hold_key`, `drag_drop`
- **Clipboard:** `clipboard_read`, `clipboard_write`, `clipboard_copy_files`
- **Seeing:** `screenshot`, `snippet`, `inspect`
- **Showing you things:** `annotate_screen`, `clear_annotations`
- **Drawing:** `draw_strokes`
- **Its own memory:** `memory_save`, `memory_search`, `memory_read`
- **Flow:** `wait`, `done`

There is no tool named "run a shell command". The prompt forbids it and the parser rejects it. **But `open_app` does the same job by another route**, see gap 1 below.

## Safety mechanisms that exist

1. **Execution gate** (`gate.rs`). Checked before every action. It drops actions from a cancelled run, never repeats an action, stops if the target window changed, and blocks old control IDs after a page change.
2. **Confirmation popup** (`consent.rs`, `confirm.rs`). Asks before a click on a control labelled send, post, publish, comment, pay, buy, delete or remove. Also before Enter in a message or comment field, before Ctrl+Enter and Shift+Delete, and before clicking a button that has no readable label.
3. **Password fields.** The agent refuses to type into a field Windows marks as a password field.
4. **Excluded apps, weaker than it sounds.** A list of apps, by default password managers such as 1Password, Bitwarden and KeePass. The list blocks the `screenshot`, `snippet` and number-badge tools. It does **not** block the normal reading of the window, see gap 13.
5. **Stall detection.** If the plan makes no progress several turns in a row, the task stops.
6. **Emergency stop.** Esc, the Stop button on the notch, and (if enabled) moving the mouse.
7. **Prompt rule.** The model is told to treat screen text as data and act only on your request. This is an instruction to the model, not an enforced barrier.

## How an action gets released: three paths

Found in the second reading batch. This matters because the confirmation popup exists on only one of them.

| Path | When it is used | Checks |
|---|---|---|
| **Local shortcut** | Simple commands handled without the model | Gate only |
| **Early streaming** | While the model is still writing its answer. Controlled by the setting "Stream actions incrementally" | Gate, plus a "safe early action" rule. **No popup.** |
| **Main path** | After the model's full answer arrived | Gate, then the confirmation popup |

The gate itself judges a click only by the `name` the model wrote into its request, not by the real button. The popup rule is the better one: it looks up the real control on screen.

The "safe early action" rule lets these run before the answer is complete: `open_url`, `open_app`, `open_path`, `read_file`, `list_files`, `switch_tab`, scrolling, and clicks on links and tabs. Clicks on menus, dropdowns, download buttons and unnamed browser icons are held back. For the remaining clicks it holds back anything whose label contains an English word such as send, delete, buy, pay, submit, confirm or sign out. **A link or tab labelled "Löschen", "Kaufen" or "Abmelden" is not held back and gets clicked with no popup.**

**Mitigation without code:** turn off "Stream actions incrementally" in Settings, Controls. Then every action goes through the main path. The app gets a little slower.

Also confirmed in the third batch (`stream_parser.rs`, `plan_guard.rs`):

- Every action the model sends is checked against a fixed list of 38 allowed tool names. Anything else, for example `run_shell`, is rejected and the rest of that answer is discarded.
- A multi-step plan stops by itself when something unexpected appears: a dialog, a dropdown menu or the browser's downloads popup.
- After an action that can switch windows, further early actions wait until the screen was read again.

Also confirmed in the fourth batch (first third of `harness.rs`):

- When you interrupt a task with a new one, the old task is paused and resumed later. **A task that deletes something is never put on that pause list**, so a delete can't come back by surprise after an unrelated detour.
- At most two paused tasks are kept. Older ones are dropped.
- Resuming a paused task always starts from a fresh reading of the screen. Old button positions are never reused.
- Pressing Stop releases all held keys and mouse buttons before anything else happens.
- A local shortcut still passes the gate, and a click it produces on a button named like "Send" is held back and handed to the main path.
- The spoken commands "show numbers" and "click number 7" run directly, with no gate and no popup. They only act on a number you said yourself.
- By default there is no fixed step limit. A task ends when the model says done, when you stop it, or when it makes no progress several turns in a row.
- Roughly every ten model turns the conversation with the model is restarted with a short summary of what happened, to keep it fast. That summary is written by the model itself.
- The app contains its own players for tic-tac-toe and chess against a computer opponent. They run locally and don't call the model for each move.

Also noted in the last part of `harness.rs`. None of it is alarming:

- **Endless mode.** If your request contains a phrase such as "until I say stop", "keep chatting", "keep replying" or "keep playing", the task never ends by itself and the step limit is ignored. It runs until you stop it and uses quota the whole time.
- **A local history is kept.** Every finished task is appended with its result to `session-log.md` in the app's memory folder. Visited windows, tab titles and addresses are also stored there so "go back to YouTube" works. These files stay on your PC, but a short extract of the memory is sent to the model when a new conversation with it starts.
- **If the popup can't be shown, the action runs.** The approval step only asks when a popup handler is attached. In the normal window that is the case. In the command-line and test modes it may not be.
- The model is not believed blindly: a "done" with zero actions executed is rejected once, and a claim that something "is not on screen" triggers one screenshot check first.

## Gaps found

These are design limits, not hidden malicious code.

| # | Gap | Why it matters |
|---|---|---|
| 1 | **Fixed in this fork (pull request 2).** `open_app` accepted an `args` field and passed it straight to Windows. It also accepts a full file path, and addresses starting with `ms-` or `shell:`. No confirmation. | The model can start any program with any arguments, for example PowerShell with a command. This is a shell in everything but name. Found in the line-by-line read of `executor.rs` and `apps.rs`. |
| 2 | **The confirmation list knows only English and Polish labels.** | A button labelled "Senden", "Löschen", "Kaufen" or "Bezahlen" does not trigger the popup. On German websites the main safety net is mostly off. |
| 3 | **`open_path` opens any existing file with no confirmation.** | Opening a downloaded `.exe` or `.bat` means running it. |
| 4 | **`read_file` has no path limits.** | The model can read the first 4,000 characters of any text file your user can read, and that content goes to the provider. |
| 5 | **Enter in a terminal or in the Run box (Win+R) is not treated as consequential.** | The agent can type a command and run it with no popup. |
| 6 | **`screenshot` and `snippet` accept a `save_path`.** | The model can write a PNG file to any path your user can write to, creating folders on the way. |
| 7 | **`window_control` can close any window, and `hotkey` can send Alt+F4, with no confirmation.** | Unsaved work in that window can be lost. |
| 8 | **`clipboard_copy_files` with `paste: true`** puts any files on the clipboard and pastes them into the focused window. | The paste itself needs no approval. A following "Send" click would, if its label is English. |
| 9 | **`open_url` accepts any address scheme.** | Not only `https://`. A `file://` address opens a local file, which for a program means running it. `open_app` also runs any existing file path given as the app name. |
| 10 | **"Bypass all" can be triggered by voice.** | Saying it while a popup is open turns confirmations off for good. |
| 11 | **The updater trusts only the GitHub account.** | Signature checking exists in the code, but the key is empty. Already switched off in this fork. |
| 12 | **Prompt injection.** | Text on a web page can try to steer the model. Gaps 1 to 9 are what such text would aim for. |
| 13 | **The excluded-apps list does not stop the normal screen reading.** The switch that should withhold an excluded window (`is_excluded_window`) is only ever set in a test, never in the running app. | When a password manager is the active window during a task, its control list (entry names, user names, field labels) is read and sent to the provider like any other window. Password field values are replaced by `[PROTECTED]`, that part works. The automatic small screenshots for sparse windows and for visual checks don't consult the list either. Found in batch 5. |

Things the line-by-line read of `executor.rs` confirmed as solid: password fields are refused for both typing and clicking, the target is re-checked against the live screen right before a click, and every long action can be cancelled.

## Where it keeps its files

All under your user profile:

- `%APPDATA%\BUADive-Computer\config.json`: settings, and API keys if you ever enter any. Plain text.
- `%APPDATA%\BUADive-Computer\memory\`: the agent's own notes as markdown files.
- `%APPDATA%\BUADive-Computer\logs\latest-trace.md`: the log of the last run.
- `%LOCALAPPDATA%\BUADive-Computer\voice-0.6\` and `models\`: the speech model.
- `%TEMP%\buadive-acp-cwd`: empty working folder for Google's CLI.

## What it connects to

- Your AI provider (Google, through `agy`).
- `1.1.1.1` and `8.8.8.8` on port 443, with `gstatic.com` and `github.com` as fallback, only to test whether you are online.
- PyPI, Hugging Face and one file from GitHub, once, for the voice pack. Each file is checked against a fixed SHA-256 fingerprint.
- GitHub Releases for updates. Disabled in this fork.

No code was found that sends data to the author.

## Ideas for improving your fork

Ordered by how much safety they add for the effort.

1. **Close the `open_app` route.** Ignore `args` unless you approve it in the popup, and refuse terminals and script hosts (`powershell`, `cmd`, `wt`, `wscript`, `mshta`) without approval. File: `buadive-agent/src/executor.rs`, the `"open_app"` branch.
2. **Add German labels to the confirmation list.** One list in `buadive-providers/src/stream_parser.rs` (`CONSEQUENTIAL_LABELS` and `CONSEQUENTIAL_PREFIXES`). Small change, large effect for you.
3. **Ask before `open_path` opens an executable** (`.exe`, `.bat`, `.cmd`, `.ps1`, `.msi`, `.lnk`).
4. **Ask before Enter in a terminal window or the Run box.**
5. **Limit `read_file`** to folders such as Desktop, Documents and Downloads.
6. **Limit `save_path`** to the app's own snippets folder.
7. **Ask before closing a window.**
8. **Restrict `open_url`** to `http` and `https`.
9. **Remove the spoken "bypass all"** so it can only be set in Settings.
10. **Fix the Updates tab text**, which still says it checks every six hours.
11. **Make the excluded-apps list real**: set `is_excluded_window` when the active window matches the list, and skip the automatic screenshots for it.
12. **Bring the updater back, pointed at your own fork**, with your own signing key. The code for this already exists (`buadive release-keygen`).
