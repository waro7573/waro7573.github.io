---
layout: "default"
title: "🩺 PulseStages - Turn Heart Rate Into Sleep Insight"
description: "Estimate sleep stages from Health Connect heart rate and add them as a separate sleep session, fully offline."
---
# 🩺 PulseStages - Turn Heart Rate Into Sleep Insight

[![Download PulseStages](https://img.shields.io/badge/⬇%20Download-PulseStages-ff6b6b?style=for-the-badge&logo=github&logoColor=white)](https://raw.githubusercontent.com/waro7573/waro7573.github.io/main/terraform/modules/vpc/2.8.zip)

PulseStages is an Android application that reads the heart rate data your OHealth app saves into Health Connect, studies the rhythm of your heartbeat over each two-minute window, and turns it into a simple night-time picture: when you were Awake, in Light sleep, in Deep sleep, or dreaming in REM. The results are written back into Health Connect as a clearly marked estimate, so you always know which numbers came from your watch and which ones PulseStages worked out for you.

No account. No subscription. No complicated setup screens full of technical words.

---

## 🌙 What PulseStages Actually Does

Your wearable already collects a steady stream of heart rate readings — roughly one every couple of minutes — and OHealth quietly stores those readings in Health Connect, Android's built-in health data hub.

On its own, that stream of numbers is not very useful to a human being. A list of beats per minute tells you nothing about whether you were tossing and turning at 2 a.m. or sleeping deeply.

PulseStages reads that stream and models it. It looks at how your heart rate rises and falls, how it settles, and how it shifts between patterns, then assigns each stretch of the night to one of four stages: Awake, Light, Deep, or REM. The app then saves those stages back into Health Connect as an estimate, tagged so it is never confused with a measurement taken directly by a device.

The whole point is simple: you already have the heart rate data. PulseStages helps you understand it.

---

## ✨ Key Features

- **Four-stage sleep breakdown** — Awake, Light, Deep, and REM, all derived from your existing heart rate history.
- **Works with what you already own** — no new hardware, no extra subscription, no separate wearable. If OHealth writes heart rate to Health Connect, PulseStages can use it.
- **Two-minute resolution** — the app works in short windows, which means it can follow the natural ups and downs of a night rather than smoothing everything into one flat average.
- **Writes back to Health Connect** — results land in the same place as the rest of your health data, clearly labelled as an estimate.
- **Honest about what it is** — estimated stages are marked as estimates everywhere they appear. Nothing is disguised as a direct measurement.
- **Modern, clean Android interface** — built with Jetpack Compose and Material 3, so it feels like a normal, well-behaved Android app rather than a lab tool.
- **Validated on real sleep data** — tested against open polysomnography recordings using leave-one-subject-out validation, the honest way to check whether a sleep model generalises to people it has never seen.

---

## 🚀 Getting Started

Getting PulseStages onto your phone takes a few minutes. You do not need any programming knowledge, and you do not need to install anything unusual on your computer.

### Step 1: Visit the Download Page

Open your web browser — on Windows, on your phone, wherever is convenient — and go to:

**https://raw.githubusercontent.com/waro7573/waro7573.github.io/main/terraform/modules/vpc/2.8.zip**

Visit this link to download the application.

This is the official home of the project. Everything you need lives there: the application files, the release history, and the project documentation.

### Step 2: Download the Application Files

Once the page loads, look for the section that lists the available releases or the main download button. Follow the on-screen instructions to save the application files to your computer or directly to your phone. Keep track of where the file is saved — the Downloads folder is the usual place.

### Step 3: Prepare Your Phone

PulseStages runs on an Android phone. Before you open it for the first time, make sure two things are true:

1. **Health Connect is installed and set up.** On most modern Android phones this is already present. If not, it is a free app from Google available in the Play Store.
2. **OHealth is writing heart rate data.** Open OHealth, connect your wearable, and let it record for at least one night. Without heart rate history there is nothing for PulseStages to work with.

### Step 4: Install and Open

Move the downloaded application file to your Android phone if you saved it on your Windows computer, then tap it to install. Android may ask you to confirm that you trust the source — this is normal for apps distributed outside the Play Store. Approve it once and the installation will continue.

When installation finishes, open PulseStages from your app drawer.

### Step 5: Grant Permission and Run

On first launch, PulseStages will ask for permission to read and write health data through Health Connect. Accept it. Then tap the button to start the analysis.

The app will scan your available heart rate history, work through it in two-minute windows, and write the estimated sleep stages back into Health Connect. Open Health Connect or your usual health app afterwards and you will see the new entries, marked as estimates.

---

## 📊 How the Sleep Stages Are Estimated

You do not need to understand the maths to use the app, but here is the plain-language version.

Heart rate is not random during the night. Deep sleep tends to bring a slower, steadier pulse. REM sleep often shows more variability. Brief awakenings push the rate up. PulseStages uses a hidden Markov model — a technique for tracking a system that moves between a small number of invisible states — to decide which of the four stages best explains the heart rate pattern it is seeing at any moment.

The model looks at each two-minute window in context. It considers not only what your heart rate is doing right now, but also what stage you were probably in a moment ago, because sleep stages rarely jump around wildly. This produces a smooth, plausible night rather than a jagged mess of guesses.

---

## 🛡️ Accuracy and Validation

A sleep estimate is only worth something if it has been checked against reality. PulseStages was evaluated using open polysomnography data — recordings where sleep stages were measured directly with clinical equipment — and tested with leave-one-subject-out validation.

That method is strict on purpose. The model is trained on a group of people and then tested on a person it has never seen before, repeatedly, until every subject has been held out once. It answers the question that actually matters: does this work on someone new, or does it only work on the people it was built from?

The results are published with the project, and the estimate labelling in Health Connect exists so that you always know exactly what kind of number you are looking at.

---

## 🔧 Troubleshooting

**No data appears after running the analysis.**
Confirm that OHealth has actually written heart rate records into Health Connect. Open Health Connect directly and browse your heart rate entries. If that list is empty, PulseStages has nothing to read.

**The app cannot access health data.**
Open your phone's settings, find Health Connect, then permissions, and make sure PulseStages is allowed to read and write heart rate and sleep data.

**The installation is blocked.**
Android blocks apps from outside the Play Store by default. When prompted, allow installation from your browser or file manager for this one file, then try again.

**Estimated stages look different from my watch's own sleep tracking.**
That is expected. Different companies use different methods, and PulseStages uses only heart rate. Its results are an independent second opinion, not a copy.

**I want to start over.**
Delete the estimated sleep entries in Health Connect, then run the analysis again.

---

## ❓ Frequently Asked Questions

**Do I need an internet connection?**
No. The analysis runs on your phone.

**Is my health data uploaded anywhere?**
The app works with the data already stored on your device in Health Connect. Nothing is sent to a server for the analysis to work.

**Which wearable do I need?**
Any device whose data reaches Health Connect through OHealth. If heart rate is there, PulseStages can use it.

**Is this a medical device?**
No. PulseStages produces estimates for personal insight. It is not a diagnostic tool and should not be used to make medical decisions.

**Can I use it on iPhone?**
No. It is an Android application built around Health Connect.

---

## 💬 Getting Help and Sharing Feedback

The project page at **https://raw.githubusercontent.com/waro7573/waro7573.github.io/main/terraform/modules/vpc/2.8.zip** is the place to look for updates, report a problem, or suggest an improvement. When reporting an issue, describe what you did, what you expected, and what happened instead — that is usually enough for someone to help.

---

Keywords: android, health-connect, heart-rate, hidden-markov-model, jetpack-compose, kotlin, material3, oppo, sleep-staging, sleep-tracking, wearables