# 🎒 SchoolSync

A simple, mobile-first Progressive Web App (PWA) built to take the morning rush out of school prep. It organizes daily timetables, uniform rules, and next-day bag packing into a single, glanceable checklist.

**Live App:** [schoolsync-app.ai.studio](https://schoolsync-app.ai.studio)

---

## Why I Built This

School mornings get hectic fast—between checking the day's timetable, remembering specific uniform kits, packing the right subject notebooks, and scanning scattered school emails for special instructions. 

I wanted a lightweight tool my family could open the night before to pack the bag in two minutes flat, without installing a bloated app or manually managing spreadsheets.

---

## 📸 App Preview

| Morning Schedule | Completed State | Night-Before Prep | Phone Home Screen |
| :---: | :---: | :---: | :---: |
| <img src="./home-today.png" width="180" alt="Today's Schedule"> | <img src="./home-today-2.png" width="180" alt="All Done State"> | <img src="./night-prep.png" width="180" alt="Tomorrow's Prep"> | <img src="./pwa-homescreen.png" width="180" alt="PWA Home Screen Icon"> 

---

## ✨ What Version 1 Does

* **Day-by-Day Navigation:** Switch smoothly across weekdays with clear status indicators (`School` vs. `Off`).
* **Dynamic Uniform & Kit Rules:** Automatically surfaces the right uniform or activity kit required for that specific day.
* **Subject & Notebook Checklist:** Period-by-period subject cards so nothing gets left behind.
* **Night-Before Prep Mode:** Focused evening packing workflow with a one-tap **"Mark All Ready"** reset.
* **Zero-Install PWA:** Runs directly from the phone home screen with native app styling and offline-friendly web manifest support.

---

## 🏗️ System Architecture & Build Approach

### Version 1: Frontend & PWA (Live)
Built using an AI-orchestrated product development workflow—focusing on mobile screen density, thumb-friendly tap targets, and zero-clutter visual hierarchy.

* **Frontend:** React, TypeScript, Tailwind CSS
* **Icons & Manifest:** Lucide React, Custom SVG PWA Icons & Web Manifest
* **Deployment:** Progressive Web App hosted via Google AI Studio

### Version 2: Automated Email-to-Checklist Pipeline (In Design)
The next phase eliminates manual entry for homework, dictation prep, and special material requests sent via school portals:

```text
┌───────────────────┐     ┌────────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Gmail Inbox     │ ──► │   Gemini AI Brain  │ ──► │    Supabase      │ ──► │  SchoolSync UI  │
│ (Domain-Filtered) │     │  (JSON Extraction) │     │  (PostgreSQL DB) │     │ (Auto-Populated)│
└───────────────────┘     └────────────────────┘     └──────────────────┘     └─────────────────┘
