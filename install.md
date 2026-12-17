# Set up Camveil in Chrome

[한국어 안내](install-ko.md)

Camveil blurs the room behind you in video calls. Setup takes about 2 minutes. You need a Windows, Mac or Linux
computer with Chrome. It does not work on a phone.

Open this page **in Chrome** on that computer.

## 1. Download Camveil

**[Download camveil-0.5.0-chrome.zip](https://github.com/phorvicheka/camveil-help/releases/download/v0.5.0/camveil-0.5.0-chrome.zip)**

Do not open or extract the file. You need it as it is.

## 2. Open the extensions page

1. Open a new tab, type `chrome://extensions` in the address bar, and press Enter.
2. At the top right, turn on **Developer mode**. Leave it on.

![The extensions page with Developer mode turned on](images/install-1-en.png)

## 3. Drag the file onto the page

1. Open your **Downloads** folder (File Explorer on Windows, Finder on Mac). Make the folder and Chrome windows smaller and
   put them side by side. On a Mac, leave full screen first.
2. Drag `camveil-0.5.0-chrome.zip` onto the extensions page. Windows may hide the ".zip" ending.
3. When you see **Drop to install**, let go.

![The file is dragged onto the page, which says Drop to install](images/install-2-en.png)

Camveil now appears on the page. You can delete the downloaded file.

![Camveil appears in the list of extensions](images/install-3-en.png)

## 4. Use it in a call

1. Open your video call in Chrome. Camveil does not work in a separate meeting app, so choose to join from the browser. If it was already open, reload the page once. This leaves the call, so join again.
2. Turn on your camera.
3. Click the Camveil icon next to the address bar. If you do not see it, click the puzzle icon first.
4. Turn on **Background blur**. It is off at first.

If the Camveil window shows **Use Camveil here** or **Reload tab**, do step 5.

![A call with a blurred room, and the Camveil window with Background blur turned on](images/install-4-en.png)

Check your own picture in the call before you rely on the blur.

## 5. The first time on another meeting site

The best-known meeting sites work at once. On any other site, such as your company's own meeting page, allow Camveil once:

1. Open the meeting page and click the Camveil icon.
2. Click **Use Camveil here**. Chrome asks you to confirm: click **Allow**.
3. Click the Camveil icon again if its window closed, then click **Reload tab**. Camveil does not work on this page until
   you reload it. If you are in a call, you leave it, so join again.
4. Turn on your camera.

![First click Use Camveil here, then click Reload tab](images/install-5-en.png)

## Everyday use

- **Change the blur:** move **Blur intensity** at any time, also during a call.
- **When you step away:** the whole picture is blurred, so your room stays private.
- **Show an object or a whiteboard:** under **When nobody is in view**, choose the original picture. Your room is then also
  visible when you step away.
- **Turn it off:** turn off **Background blur**. Your real room is visible at once.

## If something is wrong

| Problem | What to do |
| --- | --- |
| "Drop to install" does not appear | Check that **Developer mode** is on, then drag the file again. |
| The file became a folder | This can happen on a Mac. Click **Load unpacked** and choose that folder. Keep the folder: Chrome runs Camveil from it. |
| You cannot turn on Developer mode | Your company or school may manage this Chrome. Use your own computer. |
| No blur in the call | Reload the call page, then turn the camera on again. |
| The whole picture is blurred | Wait a few seconds. If it stays, Camveil does not see a person. Move closer and add light. |
| The window shows **Use Camveil here** or **Reload tab** | Do step 5. |

More help: [Support](support.md)

## Let an AI assistant guide you

If you get stuck, copy this text into Claude, Claude Code or another AI assistant:

```text
Help me set up the Camveil extension in Chrome on my computer. I am not a technical person.
Follow this guide: https://phorvicheka.github.io/camveil-help/install
If you cannot open the guide, tell me and I will paste it here. Do not guess the steps.
Give me one small step at a time in simple words, and wait for my answer before the next step.
If you can run commands on my computer, you may download the ZIP file from the guide and open my Downloads folder.
Do not extract the ZIP file. Do not change other Chrome settings or other extensions.
I will turn on Developer mode and drag the file onto chrome://extensions myself.
At the end, help me check that the blur works in a call.
```

The assistant can guide you, but you must drag the file yourself.

## Later

This copy does not update itself. When Camveil is in the Chrome Web Store, open `chrome://extensions`, click
**Remove** under Camveil, and install it from the store.
