# The First Electron App

## Ad-hoc Signature on `node_modules/Electron.app`

Even if you follow every instruction in [Building your First App](https://www.electronjs.org/docs/latest/tutorial/tutorial-first-app), the following error can occur when your app has started:

```
hello % npm run start
npm notice run hello@1.0.0 start
npm notice run electron .
sandbox_extension_issue_file failed ...
```

> sandbox_extension_issue_file failed for /Users/you/your_repo/electron/code/tutorial/hello/node_modules/electron/dist/Electron.app/Contents/Frameworks/Electron Helper.app/Contents/Resources: 1 (Operation not permitted)

Apple Silicon (M1 onward) Macs strictly require every executable binary to have at least a valid ad-hoc code signature before macOS will run it.

This error occurs because `npm` downloads prebuilt binaries from the internet and extract or modify them in ways that conflict with Apple’s Gatekeeper and code-signing rules, which makes macOS triggers quarantine flags or invalidates ad-hoc code signatures on `Electron.app` inside `node_modules`.

You can clear the quarantine attribute and re-apply a valid ad-hoc signature to the binary in `node_modules`:

```bash
# 1. Remove the quarantine flag recursively
xattr -dr com.apple.quarantine node_modules/electron/dist/Electron.app

# 2. Force-apply a fresh ad-hoc signature
codesign --force --deep --sign - node_modules/electron/dist/Electron.app
```