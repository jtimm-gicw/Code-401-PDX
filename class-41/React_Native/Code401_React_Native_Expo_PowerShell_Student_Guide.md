# 📱 Code 401 — Run Your React Native App with PowerShell

> **Student setup guide | Windows + Expo Go | Android or iPhone**  
> **Goal:** Get your existing React Native project from GitHub onto your phone.  
> **Why PowerShell?** If running Expo through Ubuntu/WSL is causing connection problems, run the project in **Windows PowerShell** instead. You can still write code in VS Code!

---

## ✅ Before you begin

You need:

| Item | Why you need it |
|---|---|
| **Windows PowerShell** | A terminal (a place to type commands) that runs directly in Windows. |
| **Node.js (LTS version)** | Runs the JavaScript tools your project needs. **npm** comes with Node.js. |
| **Git for Windows** | Downloads (clones) your code from GitHub and saves changes. |
| **VS Code** | Opens and edits your project. |
| **Expo Go on your phone** | Opens your React Native app for testing, if your project is compatible with Expo Go. |
| **Your GitHub repository link** | Tells Git where to find your project. |

**📌 Important:** Use a **Windows folder** such as `C:\Users\YourName\projects`, not a WSL-only folder such as `/home/yourname/...`. Run the commands below in **PowerShell**, not Ubuntu.

### 📲 STEP 1 — Install Expo Go on your phone

1. **Android:** Open the **Google Play Store** and search for **Expo Go**.
2. **iPhone:** Open the **Apple App Store** and search for **Expo Go**.
3. Install the app, then open it once to finish setup.
4. If Expo Go asks you to sign in, use your Expo account. For current iPhone versions, sign in to the **same Expo account on your phone and computer**.

🔗 Official download page: **https://expo.dev/go**

> 💡 **What is Expo Go?** It is a phone app that can load compatible React Native projects while you build and test them. Some projects with special native features require a *development build* instead. Expo Go also needs a compatible Expo SDK (the version of Expo used by your project).

---

## 💻 STEP 2 — Open PowerShell and check your tools

Open the **Start** menu, type **PowerShell**, and open it. You might see a prompt like:

```powershell
PS C:\Users\Student>
```

Type these commands **one at a time**:

```powershell
node -v
npm.cmd -v
git --version
```

✅ **Success:** Each command prints a version number. You do **not** need the same version numbers as your instructor.

### If Node.js or npm is missing

**Option A — easiest:** Visit **https://nodejs.org/**, download the **LTS** Windows installer, and complete the installation.

**Option B — install from PowerShell** (if `winget` is available):

```powershell
winget install --id OpenJS.NodeJS.LTS --exact
```

Close PowerShell, reopen it, and check again:

```powershell
node -v
npm.cmd -v
```

> **LTS** means *Long-Term Support*: a version designed to receive ongoing fixes and updates. If your project or instructor requires a specific Node version, use that version instead.

### If Git is missing

Download **Git for Windows** from **https://git-scm.com/downloads/win**, install it, then reopen PowerShell.

Or use:

```powershell
winget install --id Git.Git --exact
```

Check:

```powershell
git --version
```

### If you need VS Code

Download it from **https://code.visualstudio.com/**. Install it using the Windows installer.

> ⚠️ **PowerShell says “running scripts is disabled”?** You may see this when typing `npm` or `npx`. For this class, use **`npm.cmd`** and **`npx.cmd`** instead. You do not have to change Windows security settings.

---

## 📂 STEP 3 — Make a folder and clone your GitHub project

A **repository (repo)** is your project's collection of code files saved on GitHub. **Cloning** means copying that repo to your computer.

### 3A. Create a Windows project folder

```powershell
cd $HOME
mkdir projects
cd projects
```

If the folder already exists, that's fine—just use `cd projects`.

### 3B. Copy your repo URL from GitHub

Open your repo in a browser → **Code** → **HTTPS** → copy its link. It usually looks like:

```text
https://github.com/YOUR-USERNAME/YOUR-REPO.git
```

Then run (replace the example URL with **your own**):

```powershell
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
```

Now move **inside the folder Git created**:

```powershell
cd YOUR-REPO
```

Check the files:

```powershell
dir
```

You should find a `package.json` file. It lists the packages your project needs.

> 📌 **Already cloned the repo?** Don't clone a second copy. Open its existing folder in PowerShell, then run `git pull` if you want the latest committed changes. Use `git status` first so you don't overwrite work you haven't saved.
>
> 🔐 **Private repo?** Git may ask you to sign into GitHub through a browser or Git Credential Manager. Do not type your GitHub password into an unfamiliar prompt.

---

## 📦 STEP 4 — Install your project's npm packages

While inside the folder containing `package.json`, run:

```powershell
npm.cmd install
```

**What does this do?** npm reads your project's `package.json` and downloads the packages (ready-made code) your app uses. A folder named `node_modules` is created.

If your instructor has provided a working `package-lock.json` and wants an exact clean install, you may use `npm.cmd ci` instead. Otherwise, use `npm.cmd install`.

**Check your Expo package versions:**

```powershell
npx.cmd expo install --check
```

**Optional project health check:**

```powershell
npx.cmd expo-doctor@latest
```

> ⚠️ **Don't automatically run `npm audit fix --force`.** It can change versions that Expo expects and break your working app. Tell your instructor if you see security warnings.

### If you are starting a brand-new app (not cloning)

Only use this if your assignment asks for a **new** project:

```powershell
cd $HOME\projects
npx.cmd create-expo-app@latest my-first-app
cd my-first-app
```

Creating a new Expo project is **not necessary** when you already cloned your course project.

---

## 🚀 STEP 5 — Start your React Native app

Stay inside your project folder.

**Try this first:**

```powershell
npx.cmd expo start
```

Expo starts a **development server** (a program that sends your app to your phone while you work). A **QR code** should appear in PowerShell.

### If your phone cannot connect, use a tunnel

Press **Ctrl + C** to stop Expo, then run:

```powershell
npx.cmd expo start --tunnel
```

The tunnel gives your phone another way to reach your running app when Wi-Fi/network restrictions block a direct connection. It can be slower and may ask you to install a helper package or sign in.

**For our Code 401 Windows setup, `--tunnel` is a good fallback when the regular QR code doesn't work.**

### Android vs. iPhone: opening your app

| Android phone 🤖 | iPhone 🍎 |
|---|---|
| Open **Expo Go**, then use its QR scanner (or your camera if prompted). | Open the **Camera** app, scan the QR code, and follow the Expo Go link. |
| Expo Go opens the project. | Expo Go opens the project. Sign in to the **same Expo account** as the computer if requested. |

Keep PowerShell **open** while testing. When you save code in VS Code, Expo usually refreshes the app automatically.

### `npm start`, `npm run dev`, or `npx expo start` — which one?

**Look in `package.json` → `scripts`.** Different projects use different commands.

| Command | When to use it |
|---|---|
| `npx.cmd expo start` | Normal command for an Expo project. |
| `npx.cmd expo start --tunnel` | Expo project, if your phone cannot connect directly. |
| `npm.cmd start` | Only when your project's `scripts.start` starts Expo or the correct app. |
| `npm.cmd run dev` | Only if your project has a `dev` script. Often used for web apps with Vite, **not automatically** for Expo. |

Example Expo `package.json`:

```json
{
  "scripts": {
    "start": "expo start"
  }
}
```

For this example, **both** `npm.cmd start` and `npx.cmd expo start` work. You do **not** need to install the old global `expo-cli` package.

---

## 🧭 PowerShell vs. Ubuntu — quick cheat sheet

| What you want to do | Ubuntu/WSL | PowerShell |
|---|---|---|
| Show current folder | `pwd` | `pwd` |
| List files | `ls` | `dir` or `ls` |
| Change folders | `cd folder` | `cd folder` |
| Go up one folder | `cd ..` | `cd ..` |
| Go to home folder | `cd ~` | `cd $HOME` |
| Make a folder | `mkdir projects` | `mkdir projects` |
| Check Git changes | `git status` | `git status` |
| Install npm packages | `npm install` | `npm.cmd install` |
| Start Expo | `npx expo start` | `npx.cmd expo start` |
| Stop running Expo | `Ctrl + C` | `Ctrl + C` |

**💡 Student tip:** Paths are different: Windows typically uses `C:\Users\Student\projects`, while Ubuntu uses `/home/student/projects`. Don't copy Ubuntu paths into PowerShell.

---

## 🛠️ Troubleshooting — common problems

### ❌ `npm.ps1 cannot be loaded because running scripts is disabled`

✅ Use:

```powershell
npm.cmd install
npx.cmd expo start
```

### ❌ `node`, `npm`, or `git` is not recognized

✅ Install the missing program in **Step 2**; then close and reopen PowerShell. Recheck the version command.

### ❌ `ENOENT ... package.json` or “cannot find package.json”

✅ You're probably in the wrong directory. Run:

```powershell
pwd
dir
```

Move into the folder that contains `package.json` with `cd FOLDER-NAME`.

### ❌ QR code appears, but the app won't open

✅ Confirm Expo Go is installed, then stop Expo with **Ctrl + C** and try:

```powershell
npx.cmd expo start --tunnel --clear
```

`--clear` clears Expo's temporary cache (stored files used to speed up development). If the tunnel needs a login or a package installation, follow the on-screen instructions. Check your firewall or school Wi-Fi restrictions if problems continue.

### ❌ “Project is incompatible with this version of Expo Go”

✅ Your project's Expo **SDK version** may not match the Expo Go version on your phone. Check your `package.json`, run `npx.cmd expo install --check`, and ask your instructor before upgrading dependencies. For projects with unsupported native features, you may need a **development build** instead of Expo Go.

### ❌ You see a red error screen in Expo Go

✅ This usually means the app started but encountered a **code or package error**. Read the exact error on your phone and in PowerShell. Fixing Wi-Fi won't fix a JavaScript error.

### ❌ Git says `Permission denied (publickey)`

✅ You may be cloning with an SSH URL configured for Ubuntu instead of Windows. On GitHub, copy the **HTTPS** clone URL and try that. Sign in through the browser if prompted.

### ❌ Windows PowerShell shows a different version of Node than Ubuntu

✅ This is normal. WSL and Windows are different environments. Install/check Node **inside Windows** as shown above, because you're running Expo from PowerShell.

---

## 🎯 Final student checklist

- [ ] Expo Go installed on my Android phone or iPhone
- [ ] `node -v` shows a version
- [ ] `npm.cmd -v` shows a version
- [ ] `git --version` shows a version
- [ ] My GitHub repo is cloned into a Windows folder
- [ ] I can see `package.json` in my project folder
- [ ] `npm.cmd install` completes
- [ ] Expo shows a QR code
- [ ] My phone opens the app in Expo Go
- [ ] I can make a change, save, and see the updated app

### ⭐ Copy-and-paste commands for your next class

If your project is **already cloned and installed**, start with:

```powershell
cd "$HOME\projects\YOUR-REPO"
npx.cmd expo start --tunnel
```

Replace `YOUR-REPO` with **your** folder name. Leave PowerShell running while you use Expo Go.

---

### 🔗 Helpful links

- [Expo Go for Android and iPhone](https://expo.dev/go)
- [Expo — Start developing](https://docs.expo.dev/get-started/start-developing/)
- [Expo — Set up your environment](https://docs.expo.dev/get-started/set-up-your-environment/)
- [Node.js — Download](https://nodejs.org/)
- [Git for Windows](https://git-scm.com/downloads/win)
- [Visual Studio Code](https://code.visualstudio.com/)

*Code 401 · Student handout · Updated December 2026*
