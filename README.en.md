# GitHub CLI One-Click Kit — macOS edition

[한국어](README.md) | **English**

A classroom tool for practising GitHub CLI (`gh`) on a Mac by **clicking a button or picking a number**. You do not need to memorise commands, and most jobs run only after you **type a confirmation word in the Terminal window**.

> **What is GitHub CLI?** The official program that does GitHub website tasks (creating repositories, writing issues and so on) with typed commands. The command is `gh`.

## Table of contents

- [What is this kit](#what-is-this-kit)
- [Read this first](#read-this-first)
- [Key features](#key-features)
- [Screen preview](#screen-preview)
- [Requirements](#requirements)
- [How to get it](#how-to-get-it)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Running the kit](#running-the-kit)
- [Settings](#settings)
- [How to use](#how-to-use)
- [Full command list](#full-command-list)
- [How it works](#how-it-works)
- [Workflow](#workflow)
- [Architecture](#architecture)
- [Files and documents](#files-and-documents)
- [Security and data flow](#security-and-data-flow)
- [Testing build and distribution](#testing-build-and-distribution)
- [Uninstall and cleanup](#uninstall-and-cleanup)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Change summary](#change-summary)
- [License and copyright](#license-and-copyright)
- [Legal notes and disclaimer](#legal-notes-and-disclaimer)

## What is this kit

| Item | Details |
| --- | --- |
| For | Students and instructors who are new to GitHub CLI on a Mac |
| Interface | A page in your default browser (`시작.command`, "Start") or a numbered menu in Terminal (`터미널.command`, "Terminal") |
| Buttons | 110 ([full list](#full-command-list)) |
| Built with | 2 zsh scripts and 1 Python program. No extra Python libraries to install |
| Interface language | Korean only |
| Origin | macOS code written anew, based on SoDam AI Studio's [Windows kit](https://github.com/sodam-ai/GitHub-CLI_One-Click_Kit) |
| Version | Mac edition v3 (2026-12-28) |
| License | Apache License 2.0 |

This is **not an official tool** of GitHub or Apple.

## Read this first

> **Important — this Mac edition has never been run on a real Mac.** The code was reviewed by reading it, and its behaviour was simulated on a Windows PC with external commands replaced by fakes. Try it from start to finish **on a spare Mac before class**. See [verification status](#testing-build-and-distribution) for what was and was not checked.

- **Buttons on the browser page have no numbers.** The numbers (1–110) are used by the Terminal menu and the tables here. On the page, find a button by **group › button name**.
- Use a **practice GitHub account and practice repositories**. Avoid work accounts and real customer data.
- **When creating a repository, the default visibility is `Public` (anyone can see it).** For practice, choose `Private`.
- Deleting, publishing and merging are **hard to undo**. Read the target shown in Terminal before you type.
- Some buttons that change GitHub, such as creating a repository, forking or creating a Codespace, **ask only `진행`**. A Codespace can cost money.
- `Gist › 새 코드 조각` (new snippet) creates a secret Gist, but **[anyone who knows its address can see it](https://docs.github.com/en/get-started/writing-on-github/editing-and-sharing-content-with-gists/creating-gists).** Do not put secrets in it.
- **Never paste passwords, tokens or private keys into the kit's prompts.** Sign in only on the official screens opened by `gh`.

## Key features

| Feature | Description |
| --- | --- |
| Check and install | Checks for required programs; installs, updates and removes `gh` with Homebrew |
| Sign-in and accounts | Browser sign-in, check, switch and sign out, GitHub Enterprise sign-in |
| Repositories | Create, clone, list, view, fork, sync, rename, archive, delete |
| Collaboration | Issues, pull requests (requests to merge changes), Gists (code snippets), releases, Actions (automated jobs) |
| Search | Repositories, issues, pull requests, code, commits |
| Advanced | SSH and GPG public keys, extensions, aliases, Codespaces (GitHub's online dev environment), API requests, direct commands |
| Safeguards | Typed confirmations, one job at a time, restricted practice folder, settings backup, cleanup to Trash |
| Help | 4-step picture guide, Korean guidance per error, light and dark screen |

The kit has **no commit (save changes) or push (upload) button.** To create a pull request, first make the changes outside the kit, for example on the GitHub website.

## Screen preview

These pictures were taken on a **Windows PC** by serving the kit's real page code (first-run state, `gh` not installed yet). Fonts and shapes may differ slightly on a Mac.

**Light screen** — the current state (installation, work folder, result) is on top, and the buttons are grouped below.

![Light dashboard. Title GitHub practice, a status box saying gh is not installed and no folder is selected, then the Start, Install and check, and Repositories button groups](docs/images/dashboard-light.png)

<details>
<summary>Show the dark screen and the 4-step picture guide</summary>

![Dark dashboard with the same layout as the light one](docs/images/dashboard-dark.png)

![Picture guide in four steps: 1 install and check, 2 sign in, 3 repository, 4 look up](docs/images/dashboard-guide.png)

</details>

## Requirements

### Computer

| Item | Details |
| --- | --- |
| Operating system | macOS. Homebrew officially requires **macOS Sequoia (15) or later** |
| Chip | **Apple Silicon (M1 or later) recommended.** See the note below for Intel Macs |
| Internet | Needed to install, sign in and work with GitHub |
| Disk and memory | The kit is under 1 MB. The tools installed with it (Command Line Tools, Homebrew, `gh`) need their own space |

> **Intel Mac note:** according to [Homebrew's support tiers](https://docs.brew.sh/Support-Tiers), Intel (x86_64) Macs are Tier 3, no new prebuilt packages (bottles) are being built for them, and Homebrew plans to remove the ability to run on Intel in or after September 2027. The `설치` (Install) button may fail or take a long time building from source. Alternatives are in [Troubleshooting](#troubleshooting).

### Required programs

| Program | Why | Check | Get it | Cost |
| --- | --- | --- | --- | --- |
| Terminal | Typing confirmations | Built into macOS | — | Free |
| Web browser | Kit page, sign-in | Built into macOS | — | Free |
| Python 3.9 or later | Runs the kit | `python3 --version` | [python.org (macOS)](https://www.python.org/downloads/macos/) | Free |
| Homebrew | Installs, updates, removes `gh` | `brew --version` | [brew.sh](https://brew.sh/) | Free |
| Git | Clone and checkout | `git --version` | Part of the Command Line Tools that Homebrew requires | Free |
| GitHub CLI (`gh`) | What you practise | `gh --version` | The kit's `설치` button or [cli.github.com](https://cli.github.com) | Free |
| GitHub account | Sign-in | — | [github.com](https://github.com/) | Free plan available |

### Optional

| Item | When you need it | If you skip it |
| --- | --- | --- |
| SSH or GPG public key | To use the key buttons | Everything else still works |
| Extra permissions (scopes) | For SSH and GPG keys, Codespaces, deleting a repository ([how](#buttons-that-need-extra-permissions)) | Only those buttons fail |
| Paid GitHub plan | Codespaces or Actions beyond the free allowance and so on ([pricing](https://github.com/pricing)) | Not needed for the class flow |

The `설치 경로 점검` (path check) button is shared by all the Mac kits, so it also reports `node`, `npm` and `docker`. **For the GitHub kit it is fine if those three say `없음` (missing).**

## How to get it

Choose one of two ways. Either way, keep the folder **whole**. A single file moved elsewhere will not run.

### Way 1 From GitHub

1. Open the [latest release](https://github.com/sodam-ai/GitHub-CLI_One-Click_Kit_MacOS/releases/latest).
2. Under **Assets** at the bottom, click **`GitHub-CLI_One-Click_Kit_MacOS.zip`** (not `Source code`).
3. Double-click the downloaded ZIP in Finder to unzip it (some browsers unzip it for you).
4. The whole **`GitHub-CLI_One-Click_Kit_MacOS` folder** is the kit.

For newer content that is not in a release yet, use the green **`Code`** → **`Download ZIP`** on the [repository front page](https://github.com/sodam-ai/GitHub-CLI_One-Click_Kit_MacOS) (the folder name then ends in `-main`). If Git is already installed, you can also get it in Terminal:

```bash
git clone https://github.com/sodam-ai/GitHub-CLI_One-Click_Kit_MacOS.git
```

### Way 2 A ZIP from your distributor

1. Get **`Sodam-Mac-v3.zip`** from your distributor (instructor).
2. Double-click the ZIP **once** in Finder to unzip it.
3. The **`GitHub` folder** inside `Sodam-Mac-v3` is this kit. (`Dev`, `Supabase` and `Vercel` are other kits.) That ZIP does not contain the guide you are reading.

## Installation

The kit itself needs no installation. **Prepare the tools below on the Mac.** Paste every command into a **Terminal** window and press Enter. (To open Terminal: `⌘ + Space` → type `Terminal` → Enter)

### Step 1 Check Python

```bash
python3 --version
```

- **Normal:** a number `Python 3.9` or higher appears.
- **Missing or older:** install it with the [macOS installer from python.org](https://www.python.org/downloads/macos/). If you already have Homebrew, `brew install python` also works.
- If a window offering developer tools appears, ask your instructor first.
- The kit looks for Python only in `/opt/homebrew/bin`, `/usr/local/bin`, the python.org installation and, when developer tools exist, `/usr/bin`. A pyenv, conda or MacPorts Python is not found even if `python3 --version` looks fine.

### Step 2 Check or install Homebrew

```bash
brew --version
```

- **Normal:** `Homebrew` and a version number appear.
- **Missing:** use the official install command from [brew.sh](https://brew.sh/).

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

- It shows what it will do and may ask for your Mac password (administrator rights). Seeing no characters while typing a password is normal.
- On Apple Silicon you can instead use `Homebrew.pkg` from the [Homebrew releases](https://github.com/Homebrew/brew/releases/latest).
- On a school or company Mac, check the administrator's policy first. The kit does not install Homebrew for you.
- The kit looks for `brew` directly in `/opt/homebrew/bin` and `/usr/local/bin`.
- If you installed Homebrew while the kit was open, **quit the kit and start it again.**

### Step 3 Install GitHub CLI

[Start the kit](#running-the-kit), click **설치와 점검 › 설치** (Install and check › install, 3) and type `진행` (proceed) in Terminal. It runs `brew install gh`.

- **Normal:** **설치와 점검 › 버전** (version, 5) shows `gh version 2.…`.
- The kit looks for `gh` only in `/opt/homebrew/bin`, `/usr/local/bin`, `~/.local/bin` and system folders. A `gh` installed elsewhere, for example by MacPorts or conda, shows as `없음` (missing).
- To install it yourself, follow the [official macOS instructions](https://github.com/cli/cli/blob/trunk/docs/install_macos.md). The `업데이트` (Update) and `CLI 제거` (Remove CLI) buttons use Homebrew and cannot manage such an installation.

## Quick start

If this is your first time, just follow this order. On the page click the **group › button name**; in the Terminal menu type the number in brackets. The words to type are Korean, so **copy and paste** them.

| Step | Do | Type in Terminal | Normal result |
| --- | --- | --- | --- |
| 1 | Double-click `시작.command` | — | Terminal and the browser open |
| 2 | **시작 › 설치 경로 점검** (Start › path check, 1) | — | `brew 있음 · … · gh 있음/없음` (있음 = found, 없음 = missing) |
| 3 | If `gh` is missing, **설치와 점검 › 설치** (install, 3) | `진행` | `gh 완료` (done) |
| 4 | **설치와 점검 › 로그인** (sign in, 6) | `진행`, then answer `gh`'s questions | `✓ Logged in as your-id` |
| 5 | **설치와 점검 › 계정 확인** (check account, 7) | `진행` | The signed-in account name |
| 6 | In Finder, create a folder `github-practice` inside `Documents` | — | An empty folder |
| 7 | **시작 › 실습 폴더 선택** (choose practice folder, 2). Pick it in the folder window that opens (if you cannot see it, look behind other windows) | — | `폴더 선택 완료 · github-practice` (folder selected) |
| 8 | **저장소 › 복제** (Repositories › clone, 11). Enter `owner/repo` first | `조회` → `진행` | A repository folder appears inside |
| 9 | **실습 폴더 선택** (2) again and choose the **cloned folder** | — | `폴더 선택 완료 · repo-name` |
| 10 | **이슈 › 새 이슈** (new issue, 34) → **조회 › 이슈** (Look up › issues, 18) | `조회` → `진행` | Your issue appears in the list |

No practice repository yet? Use **저장소 › 첫 저장소 만들기** (create first repository, 10) before step 8. Read [answering the repository questions](#answering-the-repository-questions) and [questions when creating an issue](#questions-when-creating-an-issue) first.

## Running the kit

### Browser page (recommended)

In the kit folder, double-click **`시작.command`**.

- **Normal:** Terminal shows a line `http://127.0.0.1:number/?t=long text / 종료 Control+C …` and the default browser opens.
- **Do not close the Terminal window.** Confirmations are typed there.
- Do not open `dashboard.html` directly. Its buttons will not work.

### Numbered Terminal menu

Double-click **`터미널.command`** to get a numbered list. Type a number to run it, `0` to quit. Use it also when the browser cannot open.

### If double-clicking does not work

In Terminal type `cd ` (with the space), drag the kit folder into the window and press Enter. Then:

```bash
zsh 시작.command
# for the numbered menu
zsh 시작.command --terminal
```

If the execute permission was lost, run `chmod +x 시작.command 터미널.command` once.

> **Stop if a security warning appears.** macOS can block files received from the internet or a messenger. Confirm that they came from the repository above or from your own distributor (instructor), then follow [Apple's official instructions](https://support.apple.com/102445). Do not turn security features off.

### Quitting

When the job is finished and Terminal is waiting, press **`Control + C`**. Closing the browser window does not quit the kit. Installed tools, sign-ins, changes made on GitHub and saved files remain after quitting.

## Settings

### Changed on screen

| Setting | How | How long it lasts |
| --- | --- | --- |
| Light or dark screen | `☀` `☾` buttons at the top right | The port number changes on every start, so it may not be remembered next time |
| Practice folder | Button 2 | Until the kit quits |
| Editor | Button 64 | Saved in `gh` settings |
| Other `gh` settings | Buttons 62 (list), 63 (read), 87 (change) | Saved in `gh` settings |

### Turn off usage statistics (optional)

- By default `gh` sends [pseudonymous usage statistics](https://docs.github.com/en/github-cli/github-cli/github-cli-telemetry) to GitHub. To stop it, use **계정과 설정 › 설정 변경** (change setting, 87) and enter the name `telemetry` and the value `disabled`.
- Turn off Homebrew's [anonymous analytics](https://docs.brew.sh/Analytics) with `brew analytics off` in Terminal.

### Environment variables (advanced)

Run `export NAME=value` in Terminal and then start the kit **in that same window** with `zsh 시작.command`.

| Name | Effect |
| --- | --- |
| `GH_HOST` | Target a GitHub Enterprise host. The host is shown in Terminal |
| `GH_CONFIG_DIR`, `XDG_CONFIG_HOME` | Change where `gh` keeps settings. Backup button 108 checks that place too |
| `GH_TOKEN`, `GITHUB_TOKEN` | If set, `gh` uses it instead of the saved sign-in. Better not set during class |
| `GH_TELEMETRY=false` | Turn off `gh` usage statistics |

The kit sets `HOMEBREW_NO_AUTO_UPDATE=1` and `HOMEBREW_NO_INSTALL_UPGRADE=1` itself so that Homebrew does not update other things on its own.

## How to use

### Typing confirmations

After you click a button the **Terminal window** waits for input. Type the shown word **exactly**. Anything else, or just Enter, **cancels**.

| Word to type | Meaning | When it appears |
| --- | --- | --- |
| `조회` | look up | Checking the current account and target first |
| `진행` | proceed | Last confirmation of all other jobs (including buttons that change GitHub, such as creating repositories, issues, pull requests or Codespaces, forking and syncing) |
| `확인` | confirm | Last confirmation in the `삭제` (delete), `공개` (make public) and `원격 변경` (remote changes) groups (button 83 asks `제거`) |
| `요청` | request | Sending an API request |
| `직접 실행` | run directly | Button 107 direct command |
| `표시` | show | Button 86 show token (stop screen sharing first) |
| `제거` | remove | Button 83 remove program |
| `백업` | back up | Settings backup |
| `휴지통 이동` | move to Trash | Button 109 cleanup |
| `재시도` | retry | One more attempt after a failed install |

Without a Korean keyboard, **copy the word from this table and paste it**.

### Rules for typed values

- Values (`owner/repo`, number, ID and so on) are asked **before `조회`**. Only the API buttons (104–106) ask after `조회`.
- **Do not add quotation marks.** Your text is passed as typed, so the quotes would be saved too. Exceptions: the JSON of button 105 and the GraphQL of button 106 use the quotes their syntax needs, and the direct command (107) interprets quotes.
- An empty value cancels (for the button 105 body it means `no body`, and for a folder name in button 109 it means `skip`). Values starting with `-` are rejected.
- Before deleting a key, check its ID with list button 57 or 58.
- Repositories are written as `owner/repo`, for example `my-id/github-practice`.
- Dragging a file into Terminal may add `\` before spaces. The kit does not interpret `\`, so remove it.

### Practice folder rules

| Allowed | Not allowed |
| --- | --- |
| A separate folder under your home folder (for example `Documents/github-practice`) | The home folder itself, or `Downloads`, `Documents`, `Desktop` themselves |
| A repository folder cloned inside it | The kit folder, anything inside it, and its parent folders |
| | Outside home, inside `Library`, or hidden folders starting with `.` |

Buttons marked `repo folder` in the [command list](#full-command-list) need **a folder cloned from a GitHub repository**.

### Questions during sign-in

Button 6 makes `gh` ask questions. Choose with the arrow keys and press Enter.

1. `What is your preferred protocol for Git operations …?` → **`HTTPS`** (recommended for beginners)
2. A question about connecting Git to your sign-in → the **recommended choice** (`Yes`, or the one marked `(recommended)`)
3. `First copy your one-time code: XXXX-XXXX` → copy the code
4. `Press Enter to open … in your browser` → press Enter, paste the code in the browser and approve
5. `✓ Logged in as your-id` means you are done

> Most `gh` buttons other than sign-in **require that you are signed in**. (Exceptions: 5 version, 6 and 84 sign in, 7 check account, 77 full help)

### Answering the repository questions

Button 10 asks `gh`'s questions one by one.

| Question | Recommended answer |
| --- | --- |
| `What would you like to do?` | `Create a new repository on github.com from scratch` |
| `Repository name` | Letters, numbers and hyphens |
| `Visibility` | **`Private`** (the default is `Public`, so change it) |
| Add a README file | `Yes` (so the repository is not empty) |
| `Clone the new repository locally?` | **`No`** → then clone it inside your practice folder with button 11. `Yes` puts it directly under your home folder |

### Questions when creating an issue

| Question | Answer |
| --- | --- |
| `Title (required)` | Type a title and press Enter |
| `Body` — `[(e) to launch nano, enter to skip]` | Just Enter skips the body. `e` opens the editor (`nano` by default): `Control + O` then Enter saves, `Control + X` closes |
| `What's next?` | `Submit` |

### Buttons that need extra permissions

The default sign-in permissions (`repo`, `read:org`, `gist` and so on) may not be enough for the buttons below. **Only when you need them**, choose a folder with `시작 › 실습 폴더 선택` and type one line into **고급 › 직접 명령** (Advanced › direct command, 107).

| Buttons | Type this |
| --- | --- |
| SSH keys: list, add, delete (57, 91, 97) | `auth refresh -s admin:public_key` |
| GPG keys: list, add, delete (58, 92, 98) | `auth refresh -s admin:gpg_key` |
| Codespaces (72–74, 95, 99, 101, 102) | `auth refresh -s codespace` |
| Delete a repository (96) | `auth refresh -s delete_repo` |

GitHub explains each permission in its [scopes documentation](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps).

### Reading results

- Most results appear in **Terminal**. The status box on the page shows a summary and refreshes about every 2 seconds.
- List buttons 17–20 show **only the first 4,000 characters**, in Terminal and on the page. For everything, type for example `issue list --limit 200` in button 107.
- "Recent jobs in this window" keeps the last 10. Private repository titles may appear, so take care when sharing your screen.

## Full command list

Click a group title to open it. `<…>` is a value you type in Terminal after pressing the button, **before the confirmation words** (the API values of 104–106 come after `조회`). `gh` may ask further questions of its own. Button names are shown in Korean, as on screen, followed by an English meaning.

- **Folder** column: `—` not needed / `practice folder` any folder chosen with button 2 / `repo folder` a cloned GitHub repository folder
- **Type** column: enter the words in the order of the arrows.
- `¹` Asked only when a `gh` settings folder already exists. `²` Type the folder name (`gh`) for each folder to move; Enter skips it.

<details>
<summary>Start (시작) — 2 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 1 | 설치 경로 점검 (path check) | Checks tool paths only (runs no command) | — | nothing |
| 2 | 실습 폴더 선택 (choose practice folder) | Opens a folder picker | — | nothing |

</details>

<details>
<summary>Install and check (설치와 점검) — 7 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 3 | 설치 (install) | `brew install gh` | — | `진행` |
| 4 | 업데이트 (update) | `brew upgrade gh` | — | `진행` |
| 5 | 버전 (version) | `gh --version` | — | `진행` |
| 6 | 로그인 (sign in) | `gh auth login --web` | — | `진행` |
| 7 | 계정 확인 (check account) | `gh auth status` | — | `진행` |
| 8 | 계정 전환 (switch account) | `gh auth switch` | — | `조회` → `진행` |
| 9 | 로그아웃 (sign out) | `gh auth logout` | — | `조회` → `진행` |

</details>

<details>
<summary>Repositories (저장소) — 9 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 10 | 첫 저장소 만들기 (create first repository) | `gh repo create` | — | `조회` → `진행` |
| 11 | 복제 (clone) | `gh repo clone <owner/repo>` | practice folder | `조회` → `진행` |
| 12 | 내 목록 (my repositories) | `gh repo list` | — | `조회` → `진행` |
| 13 | 현재 저장소 (current repository) | `gh repo view` | repo folder | `조회` → `진행` |
| 14 | 브라우저로 열기 (open in browser) | `gh browse` | repo folder | `조회` → `진행` |
| 15 | 포크 (fork) | `gh repo fork` | repo folder | `조회` → `진행` |
| 16 | 동기화 (sync) | `gh repo sync` | repo folder | `조회` → `진행` |
| 89 | 다른 저장소 보기 (view another repository) | `gh repo view <owner/repo>` | — | `조회` → `진행` |
| 90 | 다른 저장소 포크 (fork another repository) | `gh repo fork <owner/repo>` | repo folder | `조회` → `진행` |

</details>

<details>
<summary>Look up (조회) — 4 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 17 | 풀 리퀘스트 (pull requests) | `gh pr list` | repo folder | `조회` → `진행` |
| 18 | 이슈 (issues) | `gh issue list` | repo folder | `조회` → `진행` |
| 19 | 릴리스 (releases) | `gh release list` | repo folder | `조회` → `진행` |
| 20 | Actions (Actions runs) | `gh run list` | repo folder | `조회` → `진행` |

</details>

<details>
<summary>Pull requests (풀 리퀘스트) — 9 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 21 | 만들기 (create) | `gh pr create` | repo folder | `조회` → `진행` |
| 22 | 상세 (details) | `gh pr view <number>` | repo folder | `조회` → `진행` |
| 23 | 코드 비교 (code diff) | `gh pr diff <number>` | repo folder | `조회` → `진행` |
| 24 | 체크아웃 (check out) | `gh pr checkout <number>` | repo folder | `조회` → `진행` |
| 25 | 검사 (checks) | `gh pr checks <number>` | repo folder | `조회` → `진행` |
| 26 | 리뷰 (review) | `gh pr review <number>` | repo folder | `조회` → `진행` |
| 27 | 준비 완료 (mark ready) | `gh pr ready <number>` | repo folder | `조회` → `진행` |
| 28 | 닫기 (close) | `gh pr close <number>` | repo folder | `조회` → `진행` |
| 29 | 다시 열기 (reopen) | `gh pr reopen <number>` | repo folder | `조회` → `진행` |

</details>

<details>
<summary>Remote changes (원격 변경) — 9 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 30 | 병합 (merge) | `gh pr merge <number>` | repo folder | `조회` → `확인` |
| 31 | 이슈 옮기기 (transfer issue) | `gh issue transfer <number> <owner/repo>` | repo folder | `조회` → `확인` |
| 32 | 릴리스 만들기 (create release) | `gh release create <tag>` | repo folder | `조회` → `확인` |
| 33 | 워크플로 실행 (run workflow) | `gh workflow run <workflow-file>` | repo folder | `조회` → `확인` |
| 91 | SSH 공개키 등록 (add SSH public key) | `gh ssh-key add <full path to public key file>` | — | `조회` → `확인` |
| 92 | GPG 공개키 등록 (add GPG public key) | `gh gpg-key add <full path to public key file>` | — | `조회` → `확인` |
| 93 | 저장소 이름 변경 (rename repository) | `gh repo rename <new-name> -R <owner/repo>` | — | `조회` → `확인` |
| 94 | 저장소 보관 (archive repository) | `gh repo archive <owner/repo>` | — | `조회` → `확인` |
| 95 | Codespace 중지 (stop Codespace) | `gh codespace stop -c <name>` | — | `조회` → `확인` |

</details>

<details>
<summary>Issues (이슈) — 9 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 34 | 새 이슈 (new issue) | `gh issue create` | repo folder | `조회` → `진행` |
| 35 | 내용 (view) | `gh issue view <number>` | repo folder | `조회` → `진행` |
| 36 | 편집 (edit) | `gh issue edit <number>` | repo folder | `조회` → `진행` |
| 37 | 댓글 (comment) | `gh issue comment <number>` | repo folder | `조회` → `진행` |
| 38 | 닫기 (close) | `gh issue close <number>` | repo folder | `조회` → `진행` |
| 39 | 다시 열기 (reopen) | `gh issue reopen <number>` | repo folder | `조회` → `진행` |
| 40 | 고정 (pin) | `gh issue pin <number>` | repo folder | `조회` → `진행` |
| 41 | 라벨 (labels) | `gh label list` | repo folder | `조회` → `진행` |
| 42 | 라벨 추가 (add label) | `gh label create <name>` | repo folder | `조회` → `진행` |

</details>

<details>
<summary>Gist (Gist) — 5 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 43 | 내 코드 조각 (my snippets) | `gh gist list` | — | `조회` → `진행` |
| 44 | 보기 (view) | `gh gist view <ID>` | — | `조회` → `진행` |
| 45 | 새 코드 조각 (new snippet) | `gh gist create <file>` | practice folder | `조회` → `진행` |
| 46 | 수정 (edit) | `gh gist edit <ID>` | — | `조회` → `진행` |
| 47 | 복제 (clone) | `gh gist clone <ID>` | practice folder | `조회` → `진행` |

</details>

<details>
<summary>Releases and automation (릴리스와 자동화) — 9 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 48 | 버전 상세 (release details) | `gh release view <tag>` | repo folder | `조회` → `진행` |
| 49 | 파일 받기 (download files) | `gh release download <tag>` | repo folder | `조회` → `진행` |
| 50 | 릴리스 제목 변경 (rename release) | `gh release edit <tag> --title <title>` | repo folder | `조회` → `진행` |
| 51 | 실행 상세 (run details) | `gh run view <number>` | repo folder | `조회` → `진행` |
| 52 | 로그 (log) | `gh run view <number> --log` | repo folder | `조회` → `진행` |
| 53 | 관찰 (watch) | `gh run watch <number>` | repo folder | `조회` → `진행` |
| 54 | 재시도 (rerun) | `gh run rerun <number>` | repo folder | `조회` → `진행` |
| 55 | 취소 (cancel) | `gh run cancel <number>` | repo folder | `조회` → `진행` |
| 56 | 결과 받기 (download results) | `gh run download <number>` | repo folder | `조회` → `진행` |

</details>

<details>
<summary>Keys and extensions (키와 확장) — 5 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 57 | SSH 목록 (SSH list) | `gh ssh-key list` | — | `조회` → `진행` |
| 58 | GPG 목록 (GPG list) | `gh gpg-key list` | — | `조회` → `진행` |
| 59 | 확장 목록 (extension list) | `gh extension list` | — | `조회` → `진행` |
| 60 | 확장 설치 (install extension) | `gh extension install <owner/extension>` | — | `조회` → `진행` |
| 61 | 확장 업데이트 (upgrade extensions) | `gh extension upgrade --all` | — | `조회` → `진행` |

</details>

<details>
<summary>Settings (설정) — 5 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 62 | 설정 목록 (list settings) | `gh config list` | — | `조회` → `진행` |
| 63 | 값 읽기 (read value) | `gh config get <key>` | — | `조회` → `진행` |
| 64 | 편집기 설정 (set editor) | `gh config set editor <editor>` | — | `조회` → `진행` |
| 65 | 별칭 목록 (list aliases) | `gh alias list` | — | `조회` → `진행` |
| 66 | 별칭 만들기 (create alias) | `gh alias set <name> <gh subcommand>` | — | `조회` → `진행` |

</details>

<details>
<summary>Search (검색) — 5 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 67 | 저장소 검색 (search repositories) | `gh search repos <query>` | — | `조회` → `진행` |
| 68 | 이슈 검색 (search issues) | `gh search issues <query>` | — | `조회` → `진행` |
| 69 | PR 검색 (search PRs) | `gh search prs <query>` | — | `조회` → `진행` |
| 70 | 코드 검색 (search code) | `gh search code <query>` | — | `조회` → `진행` |
| 71 | 커밋 검색 (search commits) | `gh search commits <query>` | — | `조회` → `진행` |

</details>

<details>
<summary>Codespaces and API (Codespaces와 API) — 12 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 72 | 목록 (list) | `gh codespace list` | — | `조회` → `진행` |
| 73 | 만들기 (create) | `gh codespace create` | repo folder | `조회` → `진행` |
| 74 | 연결 (connect) | `gh codespace ssh` | — | `조회` → `진행` |
| 75 | 내 계정 API (my account API) | `gh api user` | — | `조회` → `진행` |
| 76 | API 도움말 (API help) | `gh api --help` | — | `조회` → `진행` |
| 77 | 전체 도움말 (full help) | `gh --help` | — | `진행` |
| 101 | VS Code 연결 (connect with VS Code) | `gh codespace code -c <name>` | — | `조회` → `진행` |
| 102 | 로그 보기 (view logs) | `gh codespace logs -c <name>` | — | `조회` → `진행` |
| 103 | 호출 한도 (rate limit) | `gh api /rate_limit` | — | `조회` → `진행` |
| 104 | GET 요청 (GET request) | `gh api <path> --method GET` | — | `조회` → `요청` |
| 105 | POST 요청 (POST request) | `gh api <path> --method POST --input -` | — | `조회` → `요청` |
| 106 | GraphQL 요청 (GraphQL request) | `gh api graphql --input -` | — | `조회` → `요청` |

</details>

<details>
<summary>Delete (삭제) — 10 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 78 | 이슈 라벨 삭제 (delete issue label) | `gh label delete <name>` | repo folder | `조회` → `확인` |
| 79 | Gist 삭제 (delete Gist) | `gh gist delete <ID>` | — | `조회` → `확인` |
| 80 | 릴리스 삭제 (delete release) | `gh release delete <tag>` | repo folder | `조회` → `확인` |
| 81 | 확장 제거 (remove extension) | `gh extension remove <name>` | — | `조회` → `확인` |
| 82 | 별칭 삭제 (delete alias) | `gh alias delete <name>` | — | `조회` → `확인` |
| 83 | CLI 제거 (remove CLI) | `brew uninstall gh` | — | `진행` → `백업`¹ → `제거` |
| 96 | 저장소 영구 삭제 (delete repository permanently) | `gh repo delete <owner/repo>` | — | `조회` → owner/repo → `확인` |
| 97 | SSH 키 삭제 (delete SSH key) | `gh ssh-key delete <key-id>` | — | `조회` → key ID → `확인` |
| 98 | GPG 키 삭제 (delete GPG key) | `gh gpg-key delete <key-id>` | — | `조회` → key ID → `확인` |
| 99 | Codespace 삭제 (delete Codespace) | `gh codespace delete -c <name>` | — | `조회` → `확인` |

</details>

<details>
<summary>Account and settings (계정과 설정) — 5 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 84 | 기업 호스트 로그인 (enterprise host sign in) | `gh auth login --hostname <hostname>` | — | `진행` |
| 85 | 인증 갱신 (refresh sign-in) | `gh auth refresh` | — | `조회` → `진행` |
| 86 | 토큰 표시 주의 (show token (careful)) | `gh auth token` | — | `조회` → `표시` |
| 87 | 설정 변경 (change setting) | `gh config set <name> <value>` | — | `조회` → `진행` |
| 88 | 별칭 가져오기 (import aliases) | `gh alias import <file>` | practice folder | `조회` → `진행` |

</details>

<details>
<summary>Make public (공개) — 1 button</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 100 | 공개 Gist 생성 (create public Gist) | `gh gist create <file> --public` | practice folder | `조회` → `확인` |

</details>

<details>
<summary>Advanced (고급) — 1 button</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 107 | 직접 명령 (direct command) | `gh <your input>` | practice folder | `조회` → `직접 실행` |

</details>

<details>
<summary>Settings care (설정 관리) — 2 buttons</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 108 | 설정 백업 (back up settings) | Backs up `gh` settings (built into the kit) | — | `백업`¹ |
| 109 | 설정·확장·상태 선택 정리 (selective cleanup) | Moves `gh` settings, extensions, state to Trash | — | `백업`¹ → `gh`² → `휴지통 이동` |

</details>

<details>
<summary>Help (도움말) — 1 button</summary>

| No. | Button | What it runs | Folder | Type |
| ---: | --- | --- | --- | --- |
| 110 | 오류별 해결 방법 (error help) | Shows error help | — | nothing |

</details>

## How it works

1. `시작.command` finds Python 3.9 or later and runs `kit.py`.
2. `kit.py` reads the 110 button definitions from `menu.json`.
3. It starts a small **server reachable only from your own Mac** (`127.0.0.1`, random port) and opens the browser. `dashboard.html` is the frame of that page. The page address contains **a long secret that is new on every run**.
4. When you click a button the server checks the request and handles **one at a time**. Other buttons are locked meanwhile.
5. It shows the target in Terminal, takes your confirmation and runs `gh` or `brew`.
6. It reports the result in Terminal and on the page.

`터미널.command` does the same with a numbered menu, without steps 3 and 4.

## Workflow

The pictures below are written in a text format called Mermaid. GitHub [supports displaying Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams). Apps without support show code instead, so each picture is also described in words below it. At the time of writing they were checked to draw **locally only** with Mermaid 11, not on the GitHub website.

### Diagram 1 First practice session

Prepare the Mac, sign in, clone a repository and look at issues. The numbers in the picture are those of the Terminal menu and the command tables.

```mermaid
flowchart TD
    A1["Prepare Mac: Python 3.9 or later, Homebrew"] --> A2["Unzip the ZIP once"]
    A2 --> A3["Double-click 시작.command"]
    A3 --> A4["Button 1: path check"]
    A4 --> A5{"Is gh installed?"}
    A5 -- "No" --> A6["Button 3: install"]
    A5 -- "Yes" --> A7["Button 6: sign in"]
    A6 --> A7
    A7 --> A8["Button 7: check account"]
    A8 --> A9["Button 2: choose practice folder"]
    A9 --> A10["Button 11: clone"]
    A10 --> A11["Button 2: choose the cloned folder"]
    A11 --> A12["Button 34: new issue,<br/>or button 18: 조회 › 이슈"]
```

In words: prepare → unzip → run → check → (install if missing) → sign in → check account → choose folder → clone → choose the cloned folder → issues.

### Diagram 2 What happens when you press one button

`gh` jobs usually ask twice: first to look up the account, then to confirm the action.

```mermaid
flowchart TD
    B1["Press a button or type a number"] --> B2["Terminal shows the job name,<br/>enter needed values first"]
    B2 --> B3{"Does the job need an account lookup?"}
    B3 -- "Yes" --> B4["Type 조회, account status is checked"]
    B3 -- "No" --> B5["Type the final confirmation word"]
    B4 -- "Typed exactly" --> B5
    B4 -- "Other text or empty" --> B6["Cancelled: the job does not run"]
    B5 -- "Other text or empty" --> B6
    B5 -- "Typed exactly" --> B7["Run the gh or brew command"]
    B7 --> B8["Show the result in Terminal and on the page"]
```

| Step | Explanation |
| --- | --- |
| B2 | Buttons that need a value ask here. The API buttons (104–106) ask after the lookup |
| B3 | Version (5), full help (77), sign-in (6, 84), account check (7) and install, update, remove (3, 4, 83) have no lookup step |
| B5 | Depending on the job: `진행`, `확인`, `요청`, `직접 실행`, `표시`, `제거` |
| B6 | The kit stays open after a cancel |

Path check (1), folder choice (2) and error help (110) run without a confirmation word.

## Architecture

### Diagram 3 Parts

The kit creates a page and a server that live only on your Mac. Internet traffic is handled by `gh` and `brew`.

```mermaid
flowchart LR
    subgraph MAC["Your Mac"]
        C1["Browser page<br/>dashboard.html"]
        C2["kit.py<br/>local server 127.0.0.1"]
        C3["Terminal window<br/>confirmation words"]
        C4["menu.json<br/>button definitions"]
        C5["gh"]
        C6["brew"]
    end
    subgraph NET["Internet"]
        D1["GitHub"]
        D2["Homebrew download servers"]
    end
    C1 <--> C2
    C3 <--> C2
    C4 --> C2
    C2 --> C5
    C2 --> C6
    C5 <--> D1
    C6 <--> D2
```

| Part | File or program | Job |
| --- | --- | --- |
| C1 Browser page | `dashboard.html` + `kit.py` | Buttons and status |
| C2 Local server | `kit.py` | Checks requests, takes confirmations, runs commands |
| C3 Terminal | macOS Terminal | Your input and command output |
| C4 Button definitions | `menu.json` | Group, name, command to run |
| C5, C6 | `gh`, `brew` | Talk to GitHub and Homebrew |

### Diagram 4 Order of requests and responses

Example of a job with a lookup step, such as `조회 › 이슈` (issue list).

```mermaid
sequenceDiagram
    participant U as You
    participant B as Browser page
    participant K as kit.py
    participant T as Terminal
    participant G as gh
    participant H as GitHub
    U->>B: Click a button
    B->>K: POST /run (button number, temporary key for this run)
    K-->>B: 303 (reload the page)
    K->>T: Show job name, ask to confirm the lookup
    U->>T: Type 조회
    K->>G: gh auth status
    G->>H: Check account status
    H-->>G: Response
    K->>G: gh repo view (identify the repository of the folder)
    G->>H: Check repository
    H-->>G: Repository name
    K->>T: Show the command, ask for the final confirmation
    U->>T: Type 진행
    K->>G: The chosen gh command
    G->>H: HTTPS request
    H-->>G: Result
    G-->>K: Exit status and result
    K->>T: Show the result
    B->>K: GET /state about every 2 seconds
    K-->>B: Progress and result
```

In words: click → the kit checks where the request came from and its temporary key → `조회` in Terminal → account check → `진행` in Terminal → `gh` talks to GitHub → result shown. The page re-reads the state about every 2 seconds.

## Files and documents

```text
GitHub-CLI_One-Click_Kit_MacOS/
├── 시작.command
├── 터미널.command
├── kit.py
├── menu.json
├── dashboard.html
├── 사용안내.txt
├── 명령목록.txt
├── README.md
├── README.en.md
├── LICENSE
├── NOTICE
└── docs/
    └── images/
        ├── dashboard-light.png
        ├── dashboard-dark.png
        └── dashboard-guide.png
```

The repository also holds the Git settings files `.gitattributes` (keeps Mac line endings) and `.gitignore` (files never uploaded). In the distributor ZIP the kit folder is named `GitHub`.

| File | Role | Open it directly? |
| --- | --- | --- |
| [`시작.command`](시작.command) | Start with the browser page | Double-click |
| [`터미널.command`](터미널.command) | Start with the numbered menu | Double-click |
| [`kit.py`](kit.py) | The kit itself | Read only |
| [`menu.json`](menu.json) | Button definitions | Read only |
| `dashboard.html` | Page frame | Do not open directly |
| [`사용안내.txt`](사용안내.txt) | Short class guide in Korean (also has some lines about other Mac kits) | Yes |
| [`명령목록.txt`](명령목록.txt) | Command per button (Korean) | Yes |
| [`LICENSE`](LICENSE) | Apache License 2.0 text | Yes |
| [`NOTICE`](NOTICE) | Copyright, trademark and third-party notices | Yes |

### Files the kit can create

| Location | When | Contents |
| --- | --- | --- |
| Practice folder | Clone and download buttons | Repositories, release and run artefacts |
| `~/Sodam-GH-Backups/date-time-id/` | Settings backup, removing `gh`, cleanup | A copy of `gh` settings (without `hosts.yml`, not encrypted) |
| Trash | Button 109 cleanup | Folders named `Sodam-…-gh` |
| Global Git settings (`~/.gitconfig`) or the Mac keychain | You agreed to connect Git during sign-in | A setting line that calls `gh`, or a `github.com` sign-in entry |

`~` means your home folder.

## Security and data flow

### Where information goes

| Information | Destination | Note |
| --- | --- | --- |
| Button choice, status | Stays on your Mac (browser ↔ `kit.py`) | Never leaves for the internet |
| Repository, issue and other work, API requests | GitHub (sent by `gh`) | GitHub's terms and privacy statement apply |
| Sign-in token | `gh` stores it in the macOS keychain. If the keychain cannot be used, `gh` may store it in a plain text file. If you agree to connect Git, it may also be saved in the credential store Git already uses | The kit does not store tokens |
| Install and update | Homebrew download servers | Homebrew analytics can be turned off |
| Usage statistics | GitHub (a `gh` default feature) | [How to turn it off](#turn-off-usage-statistics-optional) |
| Kit author | **Nothing is sent** | `kit.py` contains no code that connects outward |

### Protections in the kit

- The server listens only on `127.0.0.1`, on a random port each time.
- The page address contains a secret made new on every run; requests without it are refused for the page, the status and run requests alike. The first address (`?t=…`) works **once** and leads straight to that secret address. No cookies are used.
- A run request is accepted only if the secret address, Host, origin and this run's temporary key all match.
- The page is restricted (CSP) from loading outside resources and is not cached.
- Private keys are refused, and the **SHA-256 of the public key file** is shown before sending (it differs from the key fingerprint GitHub displays).
- Python runs in isolated mode (`-I`).

### Limits and cautions

- **Other programs or browser extensions running under your own account** can learn the address, so it cannot stop them. The page keeps the folder name and recent results, so on a shared Mac quit with `Control + C` when done. Changes proceed only **when a confirmation word is typed into your Terminal**.
- Tokens and API responses remain in the **Terminal scrollback**.
- Backups are not encrypted and are not deleted automatically. Do not share them.
- **Button 107 (direct command)**, extensions and aliases get none of the kit's target checks or backups. Use only commands you understand.

## Testing build and distribution

### Build

**There is no build step.** The files run as they are. The kit contains no automated test files.

### Verification status (when this document was written)

| Item | Status |
| --- | --- |
| Python 3.9 syntax check | Checked |
| Confirmation and command flow of all 110 buttons | Simulated on Windows with external commands faked |
| Practice folder restrictions, local server rejecting bad requests | Checked on Windows |
| Page appearance | Checked in a browser on Windows |
| **Running on a real Mac, real install, sign-in and GitHub work** | **Not checked** |

### Check on a Mac before class (administrators and instructors)

Run in the kit folder. The first two lines only check syntax and change nothing.

```bash
zsh -n 시작.command
python3 -I -B -c "import ast,pathlib; ast.parse(pathlib.Path('kit.py').read_text(encoding='utf-8'), feature_version=(3,9)); print('OK')"
zsh 시작.command --terminal
```

The last line is fine if the numbered menu appears. Type `0` to quit.

### When distributing

**Through GitHub:** share the repository address (https://github.com/sodam-ai/GitHub-CLI_One-Click_Kit_MacOS). To change something, commit on a working branch → push → Pull Request → merge into `main`; do not push to `main` directly. Replace the placeholders (`short-name` and so on) with real values.

```bash
git switch -c fix/short-name
git add <changed-files>
git commit -m "fix: what changed and why"
git push -u origin fix/short-name
gh pr create --base main --fill
```

**As a ZIP:**

- Compress with Finder's `Compress` on a Mac. **Re-zipping with Windows tools can remove the execute permission of the `.command` files.**
- Keep Mac line endings (LF) in the `.command` files. Windows line endings (CRLF) stop them from running.
- Include `LICENSE` and `NOTICE`.
- Do not include hidden folders starting with `.`, backups or personal data.
- The kit does not update itself. Get the new version from the repository again, or ship a new ZIP.

### Updating gh

The kit runs Homebrew with auto-update turned off. To get the newest version, run `brew update` in Terminal first, then press **설치와 점검 › 업데이트** (update, 4).

## Uninstall and cleanup

Do only what you need, from the top.

1. **설치와 점검 › 로그아웃** (sign out, 9) — do this while `gh` is still installed.
2. (Optional) **설정 관리 › 설정 백업** (back up settings, 108)
3. **삭제 › CLI 제거** (remove CLI, 83) — checks the settings backup, then removes `gh`. Only Homebrew installations are affected.
4. (Optional) **설정 관리 › 설정·확장·상태 선택 정리** (selective cleanup, 109) — moves the folders you choose among `~/.config/gh`, `~/.local/share/gh` and `~/.local/state/gh` to Trash. Recoverable until you empty the Trash.
5. On the GitHub website, open your [authorized apps](https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/reviewing-your-authorized-oauth-apps) and revoke `GitHub CLI`. Deleting settings files does **not revoke access**.
6. Delete the kit folder. Check `~/Sodam-GH-Backups` and delete it yourself.

**Checking what stays in Git** — if you agreed to connect Git during sign-in, one of two things may remain.

- **A `github.com` sign-in entry in the Mac keychain** (when Git already used the keychain): after you revoke access in step 5, the token `gh` received no longer works. To remove the entry, search `github.com` in the `Keychain Access` app, and make sure it is not something you saved yourself before deleting it.
- **A Git setting line that calls `gh`**: after `gh` is removed, Git can show errors. Check with `git config --global --get-all credential.https://github.com.helper` and run the two lines below only if `gh` is listed.

```bash
git config --global --unset-all credential.https://github.com.helper
git config --global --unset-all credential.https://gist.github.com.helper
```

## Troubleshooting

The **first English error line** in Terminal is the most accurate clue. Hide tokens, email addresses and private repository names before sharing it. The kit's own messages are Korean; they are quoted as they appear.

| Symptom | Cause | Fix |
| --- | --- | --- |
| Warning such as unidentified developer on double-click | macOS security check | Stop, confirm the source with your instructor → [Apple's instructions](https://support.apple.com/102445) |
| `permission denied` or execute permission error | Execute permission lost | `zsh 시작.command` or `chmod +x 시작.command 터미널.command` |
| `Python 3.9 이상이 필요합니다` (Python 3.9+ required) | Python missing or old, or in a place the kit does not search | [Installation step 1](#step-1-check-python) |
| Browser does not open | Default browser problem | If the numbered list appears in Terminal, just use it (the address is closed then). If there is only the `http://127.0.0.1:…` line, copy the **whole** address including the part after `?t=` and open it yourself |
| `키트가 연 화면의 주소가 아닙니다` (this is not the address of the page the kit opened) | The first address was already used, or only part of the address was copied | Quit with `Control + C` in Terminal and run the kit again |
| `Homebrew가 필요합니다` (Homebrew required) | No `brew` | [Installation step 2](#step-2-check-or-install-homebrew) |
| `설치 메뉴를 먼저 확인하세요` (check the install menu first) | `gh` not found | Button 3, then button 1 |
| `먼저 실습 폴더를 선택하세요` (choose a practice folder first) | No folder chosen (reset on every start) | Button 2 |
| `홈 안에 별도로 만든 실습 폴더를 선택하세요…` (choose a separate folder inside home) | Folder not allowed | [Practice folder rules](#practice-folder-rules) |
| `중단 또는 실패 (1)` (stopped or failed) after cancelling the folder picker | Cancel is also shown as failure | Nothing is wrong. Press button 2 again |
| `취소했습니다` (cancelled) | Confirmation word differed | Type it exactly or paste it |
| `You are not logged into any GitHub hosts` | Not signed in | Button 6 |
| A repository job shows `터미널의 첫 오류와 대상 폴더를 확인하세요` (check the first error and the folder) with no original error | The chosen folder is not a GitHub repository | Choose the **cloned repository folder** with button 2 |
| SSH or GPG button says `명령이나 경로를 찾지 못했습니다` (command or path not found) | May actually be missing permission (scope) | [Extra permissions](#buttons-that-need-extra-permissions) |
| `HTTP 403` or wording about `scope` | Not enough permission | Same as above. For organisation repositories check your organisation rights |
| No original error or success message in Terminal, only a summary or `완료` (done) | Some buttons hide `gh`'s messages | Choose a practice folder and run the same command in button 107 (for example `search repos keyword`) |
| Install fails or is very slow on an Intel Mac | Homebrew's reduced Intel support | Consider another method from the [official macOS instructions](https://github.com/cli/cli/blob/trunk/docs/install_macos.md) |
| `업데이트` finished but the version is old | Auto-update is off | `brew update`, then button 4 |
| Page says `연결을 확인할 수 없습니다` (cannot reach) | The kit has quit | Run `시작.command` again and use the new window |
| Buttons are greyed out | Another job is waiting for input | Look at the Terminal window |
| Watching a run (button 53) never ends | It keeps watching | `Control + C` in Terminal (during a job it stops only that job) |
| You want to leave a Codespace connection (button 74) | You are connected to a remote computer | Type `exit` (`Control + C` is passed to the remote side) |

The folded error guide at the bottom of the page and button 110 (which prints the same content in Terminal) also list entries for other Mac kits (Docker, Supabase, Vercel). Ignore them in the GitHub kit.

## FAQ

**Is it free?**
The kit is free under Apache 2.0, and `gh` and Homebrew are free. GitHub has a free plan, but Codespaces, Actions and so on can cost money depending on use. Check [GitHub pricing](https://github.com/pricing).

**Do I need to know commands?**
No. In Terminal you only type confirmation words and a few values.

**Why does it ask twice?**
`조회` first shows which account you are signed in with; `진행` or `확인` confirms the action. This prevents working on the wrong account.

**Does closing the browser quit it?**
No. Press `Control + C` in Terminal.

**Can I use it on Windows?**
This edition is Mac only. On Windows use the [Windows kit](https://github.com/sodam-ai/GitHub-CLI_One-Click_Kit).

**Does the kit store my password?**
No. `gh` handles sign-in.

**Is there an English interface?**
No. The page and prompts are Korean; this English document explains how to use them, and the [Korean document](README.md) is the primary one.

**Can I use it in company training or paid courses?**
The kit itself may be used commercially if you follow Apache 2.0. Also check the third-party terms and trademark notes in [License and copyright](#license-and-copyright).

## Change summary

The Git history of this repository starts with the first upload on 2026-12-28. Earlier items list only what can be confirmed from `변경사항.txt` (change notes) in the distribution ZIP.

<details>
<summary>2026-12-29 · v3.0.0, first release</summary>

- Published `v3.0.0` on GitHub Releases with `GitHub-CLI_One-Click_Kit_MacOS.zip` for download.
- Changed the download steps in the README to start from Releases.
- Includes the access security fix of 2026-12-28. It has not been tested on a real Mac yet.

</details>

<details>
<summary>2026-12-28 · Documentation and GitHub upload</summary>

- First upload to the GitHub repository, and added how to get the kit from GitHub to the README.
- Added the Korean `README.md` and the English `README.en.md`.
- Added three screen pictures in `docs/images/`.
- Corrected Windows-only statements in `NOTICE` (winget, Scoop, Edge, PowerShell server file) to match the Mac. The copyright line, trademark notices and no-warranty notice were kept.
- Security fix: the browser page now opens only at a secret address made new on every run, so that other accounts on the same Mac cannot read the page or send run requests (`kit.py`, `dashboard.html`). What the buttons run was not changed.

</details>

<details>
<summary>2026-12-28 · Mac edition v3 — port of the Windows kit to the Mac</summary>

- Opening `시작.command` opens Terminal and the default browser; `터미널.command` is the numbered menu.
- Windows-only BAT, PowerShell, HTA and Edge handling was replaced with zsh and Python 3.9 or later.
- The install tool is Homebrew.
- Sign-in and command input happen in Terminal. The page refreshes about every 2 seconds.
- A 4-step picture guide and Korean guidance per error are provided.
- You choose the work folder each time; folders outside home and hidden paths are not allowed.
- Public key add and key delete, repository delete, rename and archive, public Gist, Codespaces, authentication refresh and token display are provided.
- GitHub API GET and POST and one-line GraphQL requests are supported.
- Lists (PRs, issues, releases, Actions) show up to the first 4,000 characters.
- Settings are backed up before removal, and settings cleanup is chosen separately.

</details>

## License and copyright

**Apache License 2.0** (SPDX identifier: `Apache-2.0`)
**Copyright 2026 SoDam AI Studio**

The full text is in [`LICENSE`](LICENSE) and the notices are in [`NOTICE`](NOTICE). The summary below is only an aid; **the original text prevails**.

| You may | You must |
| --- | --- |
| Use, copy, modify, redistribute | Give recipients a copy of `LICENSE` |
| Use commercially (including paid courses) | Keep copyright, patent, trademark and attribution notices and the contents of `NOTICE` |
| Offer your modifications under other terms | State in modified files that you changed them, and keep Apache 2.0 for the original parts |
| Receive the contributors' patent licence (section 3) | That patent licence ends if you sue claiming this work infringes a patent |

- **No trademark rights are granted** (section 6). Do not use the kit's name or logos as your own product.
- **There is no warranty** (section 7). Liability is limited as far as the law allows (section 8).

### What it covers

- **Included:** this kit's code, button definitions, documents, this README and the screen pictures.
- **Excluded:** `gh`, Homebrew, Python, Git, macOS, browsers and every company's trademarks. The kit **does not contain or redistribute** them; it runs the copies installed on your Mac.

### Third-party software

| Name | License | Source |
| --- | --- | --- |
| GitHub CLI | MIT | [text](https://github.com/cli/cli/blob/trunk/LICENSE) |
| Homebrew | BSD 2-Clause | [text](https://github.com/Homebrew/brew/blob/main/LICENSE.txt) |
| Python | Python Software Foundation License | [text](https://docs.python.org/3/license.html) |
| Git | GPL-2.0 | [explanation](https://git-scm.com/about/free-and-open-source) |

The kit contains no external libraries, fonts or artwork taken from elsewhere. The pictures in `docs/images` are captures of this kit's own page. Symbols such as `☀` `☾` are ordinary characters shown with the computer's own fonts.

"GitHub" and "GitHub CLI" are trademarks of GitHub, Inc.; "Mac" and "macOS" are trademarks of Apple Inc. This kit is **not affiliated with, sponsored by or endorsed by** either company.

## Legal notes and disclaimer

> This section is **for reference only** and guarantees no legal effect. You are responsible for your use, and **checking with a lawyer is recommended** for important decisions.

| Topic | What to check |
| --- | --- |
| Terms of service | [GitHub's Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) apply to your use of GitHub. The kit's license does not replace them |
| Personal data | See [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Class recordings and screen sharing can expose account names, email addresses and private material, so tell people in advance and get consent. Which laws apply (for example Korea's Personal Information Protection Act) depends on the situation |
| Copyright | Cloned and forked repositories follow their own licenses. Code in a public repository without a license is not free to reuse |
| Trademarks | Before commercial distribution under a name containing "GitHub", check [GitHub's logo and trademark guidance](https://github.com/logos) (**expert review recommended**) |
| Patents | No patent search or guarantee of non-infringement has been made |
| Costs and damage | Losses and charges from deletion, publication or paid services may not be recoverable. Check the target before running |
| Organisation policy | On school or company Macs and accounts, check the administrator's policy before installing and signing in |
