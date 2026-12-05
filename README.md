# 🎨 KohakuMossTrainer - Train Your Own Image Styles Easily

[![Download KohakuMossTrainer](https://img.shields.io/badge/Download-KohakuMossTrainer-FF6B6B?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Craniatatartar569/KohakuMossTrainer/releases)

KohakuMossTrainer is a friendly Windows and Linux application that teaches an image-making AI your own personal style — your drawings, your photos, your colors, your mood. You give it a folder of pictures, it studies them, and afterwards the AI can create brand-new images that look like they came from your hand. No coding, no command lines, no programming knowledge required.

![A style LoRA after 100 steps: MOSS-Image-Base (top row) against the LoRA (bottom row), same prompts and seeds](docs/assets/teaser-style-lora.webp)

The picture above shows the same four prompts generated twice: the top row is the untouched base AI, the bottom row is the same AI after only 100 steps of training with KohakuMossTrainer. Same prompts, same random seeds — the only difference is the style that was learned.

---

## ✨ What Is KohakuMossTrainer?

Modern image AI models are generalists. They can draw anything, but they draw it in *their* style, not yours. KohakuMossTrainer fixes that. It takes a powerful open image model called MOSS-Image and adjusts it using your own pictures until it reliably reproduces your look.

Think of it like teaching a very talented illustrator to paint the way you paint. You do not need to know how the illustrator's brain works — you just show examples, and KohakuMossTrainer handles the rest.

Under the hood it supports every popular "style add-on" technique through a well-known library called LyCORIS: LoRA / LoCon, LoHa, LoKr, DoRA, OFT, BOFT, GLoRA, IA3, DyLoRA and T-LoRA, plus full finetuning when you want to go all in. The application also handles images at their native resolution and does the encoding work step by step, so quality stays high from the first minute to the last.

---

## 🖼️ What You Can Do With It

- **Learn a drawing style** — sketches, inks, watercolors, pixel art, 3D renders.
- **Learn a photo look** — film grain, lighting, color grading, a specific camera feel.
- **Learn a character** — a mascot, an original character, a pet, a product.
- **Create new images afterwards** — the app includes a built-in image generator so you can test your trained style immediately.
- **Run it on modest hardware** — training works on cards with as little as 6 GB of memory, and scales up to multi-GPU machines if you have them.
- **Work on Windows or Linux** — the same application, the same files, on either system.

---

## 📥 Download and Install

[![Download KohakuMossTrainer](https://img.shields.io/badge/Download-KohakuMossTrainer-4B9CD3?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Craniatatartar569/KohakuMossTrainer/releases)

Visit this link to download the application:

**https://github.com/Craniatatartar569/KohakuMossTrainer/releases**

Once it is downloaded, open it the same way you open any other program on your computer. The first screen you see is a short setup helper: it asks where you want your project files stored, checks that your graphics card is detected, and points you to the model file that needs to be downloaded one time before training can begin. Follow the prompts on screen — each one is a single click or a single folder choice.

---

## 💻 What You Need

You do not need a powerful workstation, but these are the comfortable ranges:

| Item | Minimum | Comfortable |
|------|---------|-------------|
| Graphics card | 6 GB video memory | 12 GB or more |
| System memory | 16 GB | 32 GB |
| Free disk space | 30 GB | 100 GB or more |
| Operating system | Windows 10 (64-bit) or a recent Linux distribution | Windows 11 or a recent Linux distribution |
| Graphics driver | Updated to the latest version from your card maker | Same |

If your computer has no dedicated graphics card, training will be extremely slow and is not recommended — but generating images after training still works, just slowly. Updating your graphics driver before your first run prevents most beginner problems.

---

## 🚀 Getting Started Step by Step

1. **Download the application** from the releases link above.
2. **Open it.** If Windows shows a security prompt asking whether you trust the program, choose the option that allows it to run.
3. **Pick a project folder.** Anywhere with plenty of free space works — for example, a folder on your largest drive called `KohakuMoss Projects`.
4. **Let the setup helper check your graphics card.** It reports how much memory it found, which decides the training preset you should choose later.
5. **Download the base model one time.** The setup screen gives you the exact page to get it from and tells you which folder to place it in. This is a large file, so give it time on a slower connection.
6. **Choose a training preset.** Presets are named by memory size — pick the one matching your card. If you are unsure, pick the smallest; it works everywhere and can be raised later.
7. **Point the app at your pictures.** Select the folder that contains the images you want the AI to learn from. Around 20 to 60 good pictures is plenty for a style.
8. **Press Start.** Progress, a preview image and the current memory use are shown live, so you always know what is happening.

The reference run in the picture at the top of this page reached a usable style in about 100 steps — roughly a couple of minutes of waiting on a modern card, not hours.

---

## 🧠 Training Your First Style

Preparing your pictures is the part that matters most, and it is entirely done with normal file operations:

- **Pick consistent images.** All in the same style, same medium, similar mood. Mixing watercolors with 3D renders confuses the training.
- **Keep them reasonably large.** Anything from about 1024 pixels on the long edge upward is good. The app works at the native size of each image, so it never has to squash your work.
- **Remove outliers.** One photo with a giant watermark or a totally different palette will drag the result toward itself. Delete it.
- **Write a short trigger word.** A made-up word like `mystyle` or `inkbloom` that you will type later to summon the style. Pick something that is not a normal English word.
- **Leave the advanced settings closed** for your first run. Every one of them has a sensible default.

When training finishes, the app saves your style as a small add-on file. Keep that file safe — it is the whole result of your work, and it is tiny compared to the base model.

---

## 🎯 Making Images With Your Trained Model

The generator tab is where the fun begins. Type a description of what you want, include your trigger word somewhere in the sentence, and press generate. For example:

> a quiet harbor at sunrise, fishing boats, soft fog, `mystyle`

Then adjust two simple sliders:

- **Steps** — how much refining the AI does. Higher is more detailed and slower. 32 is a good starting point.
- **Guidance (CFG)** — how strictly the AI follows your words. Around 3 keeps things natural and creative; higher values obey the text more literally.

Change the random seed number to get a completely different take on the same description, or keep the seed fixed while you edit the words to compare variations fairly.

---

## 🔧 Common Questions and Fixes

**The app says my graphics card was not found.** Update your graphics driver from the card maker's website, restart the computer, and open the app again.

**Training stops with a message about running out of memory.** Choose a smaller preset in the training settings. The lowest presets are designed for 6 GB cards and use clever offloading to fit.

**My results do not look like my pictures yet.** Train for more steps, or clean up the training folder — remove images that do not match the rest.

**Generation is very slow.** Reduce the number of steps, or lower the output resolution. Both have a large effect on waiting time.

**Where did my trained file go?** Inside the project folder you chose during setup, in the output area. The app shows the exact path when training completes.

**Can I train more than one style?** Yes. Create a separate project folder for each style so the files never mix.

---

## 💡 Tips for Best Results

- Start small. Train 100 steps, generate a few test images, and only continue if the style is not there yet.
- Use the same prompts and seeds each time you test, so you can honestly tell whether the training improved.
- Keep a written note of the settings that worked for you — the app remembers them, but your notes survive everything.
- Back up your finished style files to cloud storage. They are small and irreplaceable.
- If a run goes badly, delete the project's output and start again with cleaner pictures. Retraining from scratch is usually faster than trying to rescue a confused model.

---

Keywords: KohakuMossTrainer, MOSS-Image, LoRA training, LyCORIS, image style training, AI finetuning Windows, LoCon, LoHa, LoKr, DoRA, OFT, BOFT, GLoRA, IA3, DyLoRA, T-LoRA, full finetune, text-to-image, native resolution training, low VRAM training, multi-GPU, image generation, style transfer, download KohakuMossTrainer