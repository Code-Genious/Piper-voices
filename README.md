# Piper Voice Models

High-quality Piper voice models trained using **F5-TTS**, **VoiceBox** and **TextyMcSpeechy**.

The goal of this project is simple: create high-quality custom Piper voices that sound as natural as possible while preserving the personality of the original character.

I have only created Medium models because High defeats the purpose of what I want to achieve.  Fast generation of a sentence through piper for usage in Home assistant.  Also I have not found any difference in quality between High and Medium models, the only thing I noticed was longer generation time

---

# How this started

It all started because I was looking for a good **Samuel L. Jackson** voice for my Piper + Home Assistant setup.  After a lot of searching I did not find this voice anywhere... So i decided to try creating one myself.

There isn't much useful documentation available on how to create high-quality custom Piper voices. My first attempts used audio from an audiobook, but no matter what I tried, I could never completely get rid of the robotic sound even though I considered this 'clean audio'.

Then I discovered **[Simoniz0r's Piper Voice Models](https://github.com/simoniz0r/piper-voice-models)** and heard an incredibly clean Eminem voice. That was the moment I realized this level of quality was actually possible.

Looking through his repository, I saw he was using **F5-TTS** together with **TextyMcSpeechy**, so I started experimenting with those tools myself.

My results improved significantly, but I still wasn't completely satisfied. I kept refining every step of the workflow until I consistently achieved the quality I was aiming for.

From what I've seen in the Piper community so far, I can confidently say these voices are among the best custom Piper voices currently available.

---

# My workflow

For every voice I create, I roughly follow the same workflow.

1. Learn the target voice using **F5-TTS**.
2. If F5-TTS struggles with a particular voice, switch to **VoiceBox**.
3. Generate approximately **200–300 Harvard sentences** for clean, natural speech.
4. Add iconic catchphrases, emotional lines, laughs, shouts and character-specific expressions.
5. Train a Piper model using the combined dataset.

The result is a voice that sounds natural during everyday speech while still being able to reproduce the character's most memorable moments.

Homer's famous **"D'oh!"** and **"Woohoo!"** were the original reason I started adding iconic clips (because Homer without DO'H is like a bar without beer, right?). Once I heard how well this worked, I decided to apply the same approach to every character I created.

---

# Available Voices

| Voice | Quality | Sample | Model | Iconic Phrases |
|:------|:-------:|:------:|:-----:|----------------|
| **Barney Gumble** | <span style="color: #f59e0b;">★★★★½</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/BarneyGumble.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/BarneyGumble.zip) | **"BURP!"**, **"OW!"** |
| **Bart Simpson** | <span style="color: #f59e0b;">★★★★★</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/BartSimpson.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/BartSimpson.zip) | **"Eat my shorts"**, **"The one, the only, the Bartman!"**, **"Booyakasha!"**, **"Booyah!"**, **"Get bent!"**, **"Kick-ass!"**, **"NOT COOL!"**, **"MWAHAHAHAHAHAHAHA"**, **"Ay caramba!"**, **"Don't have a cow, man!"** |
| **Homer Simpson** | <span style="color: #f59e0b;">★★★★★</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/HomerSimpson.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/HomerSimpson.zip) | **"DO'H!"**, **"WOOHOO!"**, **"ENJOY LOSING, LOSER!"**, **"WHY YOU LITTLE!"**, **"AHH!"**, **"WHAT THE HECK?!"**, **"LITTLE HELP!"**, **"DAMMIT!"**, **"MY SPINE!"**, **"HELP!"**, **"Mmm, donut!"**, **"I GOT ZAPPED!"**, **"SWEET!"** |
| **Montgomery Burns** | <span style="color: #f59e0b;">★★★★½</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/MrBurns.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/MrBurns.zip) | **"Excellent"**, **"Have you gone mad?"**, **"Huzzah!"**, **"Release the hounds!"** |
| **Apu Nahasamapeeliton** | <span style="color: #f59e0b;">★★★★½</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/ApuNahasamapeeliton.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/ApuNahasamapeeliton.zip) | **"Thank you! Come again!"**, **"THIS IS NOT A LIBRARY!"**, **"Thank you. Don't come again"**, **"They used to call me the Indian Fonzie. Hey!"**, **"The customer is always right"** |
| **Nelson Muntz** | <span style="color: #f59e0b;">★★★★½</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/NelsonMuntz.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/NelsonMuntz.zip) | **"HA-HA!"**, **"Really?!"**, **"No fair!"**, **"Smell you later, Simpson"** |
| **Ned Flanders** | <span style="color: #f59e0b;">★★★★½</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/NedFlanders.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/NedFlanders.zip) | **"Gosh, darn it!"**, **"Hi, diddly-ho, neighborino!"**, **"Okie dokie."** |
| **GLaDOS** | <span style="color: #f59e0b;">★★★★☆</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/GLaDOS.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/GLaDOS.zip) | None |
| **HAL 9000** | <span style="color: #f59e0b;">★★★★☆</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/HAL9000.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/HAL9000.zip) | None |
| **J.A.R.V.I.S** | <span style="color: #f59e0b;">★★★★★</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/JARVIS.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/JARVIS.zip) | None |
| **Russ Bray** | <span style="color: #f59e0b;">★★★★★</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/RussBray.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/RussBray.zip) | **"Game On!"**, **"Game shot"**, **"180!"**, **"[All score calls]!"** |
| **Optimus Prime** | <span style="color: #f59e0b;">★★★★★</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/OptimusPrime.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/OptimusPrime.zip) | **"Autobots, roll out!"**, **"Affirmative."**, **"I am Optimus Prime."**, **"You chose the wrong side!"**, **"This ends now!"**, **"We fight in the name of freedom!"**, **"Good will always triumph over evil."**, **"One shall stand... One shall fall!"**, **"Till all are one."**, **"Freedom is the right of all sentient beings."** |
| **Yoda** | <span style="color: #f59e0b;">★★★★½</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/Yoda.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/Yoda.zip) | **"Fear is the path to the dark side."**, **"The dark side, I sense in you."**, **"Much to learn you still have."**, **"Do or do not. There is no try."**, **"Mm-hmm strong you are with the force."**, **"Hmm."**, **"I sense much fear in you."**, **"May the force be with you."** |
| **Siri (classic)** | <span style="color: #f59e0b;">★★★★☆</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/Siri-classic.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/Siri-classic.zip) | None |
| **Alexa** | <span style="color: #f59e0b;">★★★★☆</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/Alexa.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/Alexa.zip) | None |
| **Majel Barrett** (Star Trek Computer) | <span style="color: #f59e0b;">★★★★½</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/MajelBarrett.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/MajelBarrett.zip) | None |
| **Rick Sanchez** | <span style="color: #f59e0b;">★★★★½</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/RickSanchez.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/RickSanchez.zip) | **"Shit."**, **"Fuck!"**, **"Fuck you!."**, **"I turned myself into a pickle!"**, **"I'm pickle Rick!"**, **"No, you're, you're, you're, you're a bitch! Ow! You're a bitch!"** |
| **Kronk** | <span style="color: #f59e0b;">★★★★½</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/Kronk.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/Kronk.zip) | **"I'm so proud of you guys."**, **"Yo!"**, **"Oh, yeah.  It's all coming together."**, **"You got it."**, **"Can do."**, **"I'll have to charge you full price."**, **"Strange.  That usually works"** |
| **Alfred Pennyworth** (Michael Kane) | <span style="color: #f59e0b;">★★★★½</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/AlfredPennyworth.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/AlfredPennyworth.zip) | None |
| **DankPods** | <span style="color: #f59e0b;">★★★★</span> | 🎧 [Listen](https://raw.githubusercontent.com/Code-Genious/Piper-voices/main/Samples/DankPods.ogg) | 📦 [Download](https://github.com/Code-Genious/Piper-voices/releases/download/v1.0.0/DankPods.zip) | **Power on**, **Power off**, **Auxiliary mode**, **Bluetooth mode**, **Device paired**, **TWS pairing**, **TWS cleared** |

*More voices will be added over time.*

---

# Using Iconic Phrases

Many of these models have been trained with iconic catchphrases, emotional expressions and character-specific sounds in addition to normal speech.

To reproduce these correctly, the phrase should be generated as a separate sentence or utterance.

For example, instead of embedding a catchphrase inside a normal sentence, let Piper finish the current sentence first and then generate the iconic phrase separately.

This allows Piper to build the correct phonemes and intonation for the expression. When the same word is used as part of a normal sentence, Piper will naturally pronounce it as regular speech rather than using the iconic delivery that was learned during training.

Examples:

✔️ Hello everybody. D'OH!

❌ Hello everybody D'OH!

✔️ The beer is gone. BURP!

❌ He made me burp after dinner.

---

# Installation

1. Download the ZIP archive of the desired voice.
2. Extract the archive.
3. Copy the `.onnx` and `.onnx.json` files into your Piper voices directory.
4. Select the voice in your application.

---

# Credits

A huge thank you to everyone whose work made this possible.

- **[Simoniz0r](https://github.com/simoniz0r/piper-voice-models)**
- F5-TTS
- TextyMcSpeechy
- VoiceBox
- Piper

Without these amazing projects, this repository would never have existed.

---

## ☕ Support My Work

Creating and fine-tuning high-quality Piper TTS models takes time and compute power. If you find these voices useful and would like to support the project, any donation is greatly appreciated!

[![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/thierryverhaegen1)
