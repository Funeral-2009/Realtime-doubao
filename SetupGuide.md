# Realtime Doubao Plugin Setup Guide

## Overview
Realtime Doubao (Volc S2S) is a Blueprint-first client that connects Unreal Engine projects to the Doubao real-time speech-to-speech service. The plugin streams PCM audio to Doubao, receives text and TTS responses, and exposes the interaction via `URealtimeDoubaoComponent` for both prototyping and production.

## Requirements
1. Unreal Engine 5.6 or newer.
2. Valid Doubao credentials (App ID, Access Key, App Key, Resource ID, and endpoint URL) created in the Volcengine console from https://www.volcengine.com/.
3. For Android builds: Android SDK/NDK installed plus microphone permission approval.
4. For Windows builds: `audio_processing.lib` from the provided WebRTC binary placed under `Source/RealtimeDoubao/ThirdParty/WebRTC/lib/Win64`.

## Installation
1. Copy the `RealtimeDoubao` folder into your project's `Plugins` directory (or keep it under `Plugins` in this repository).

## Configuration
1. Open **Edit > Project Settings > Plugins > Realtime Doubao**.
2. Fill in the `Default Config` section:
   - Provide your App ID, Access Key, App Key, and Resource ID.
   - Update the WebSocket endpoint if your environment differs from the default `wss://openspeech.bytedance.com/api/v3/realtime/dialogue`.
   - Choose the desired input mode (Audio/Text/Audio File) and tweak capture parameters.
   - Define dialog metadata such as bot name, speaking style, and timeout in English so they are Marketplace-compliant.
3. Save the project so the generated `DefaultRealtimeDoubao.ini` stores these settings. Do **not** ship demo credentials.

## Basic Usage
1. Add an `Actor` to your level and attach a `RealtimeDoubaoComponent`.
2. Bind to the component delegates (`OnChatMessage`, `OnPCM`, etc.) to react to streaming events.
3. Call `Connect`, then either `StartSession` or the convenience Blueprint methods to begin microphone streaming or send text queries.
4. Call `FinishSession`+`Disconnect` during teardown.

## Packaging Notes
- Windows: ensure `audio_processing.lib` ships alongside the plugin (already referenced in `RealtimeDoubao.Build.cs`).
- Android: the supplied `RealtimeDoubao_UPL.xml` registers microphone permissions, JNI helpers, and audio manager tweaks automatically; no manual manifest edits are needed.
- Reference this guide in your Marketplace listing documentation link so reviewers can validate the integration flow.
