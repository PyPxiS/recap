# Récap

Android app that records your meetings, transcribes them, summarizes them with Claude, and emails you the recap.

## How it works
- **Record**: captures audio on your phone
- **Transcribe**: speech-to-text with the phone's built-in speech recognition
- **Summarize**: sends the transcript to Claude (Anthropic API) for a structured summary
- **Send**: emails the summary and transcript to you via EmailJS

## Stack
Capacitor (web app packaged for Android). Each push to `main` builds an APK automatically with GitHub Actions (see **Releases** → `recap.apk`).

## Status
Personal project, work in progress. Built with Claude Code.
