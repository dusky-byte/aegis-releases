# Aegis Island

Latest: **1.7.4** · ARM64 Android · 19.04 MB

[Download the signed APK](https://raw.githubusercontent.com/dusky-byte/aegis-releases/main/releases/31/Aegis-Island-arm64-v8a.apk)

Install this version once to enable future in-app updates. In Aegis, open Settings → Software update.
Voice verification downloads its 26.6 MB model once, then works offline.

This repository contains signed downloads, update metadata, and release notes. Application source stays private.
Updates are built automatically by GitHub Actions and signed with the same key as existing Aegis installations.

## What changed

Capsule expansion now returns to island-only mode when the overlay activity is reused. The media player fills the expanded deck with larger controls and artwork.

Full-screen Island app, independent collapsed and expanded wallpapers, corrected close and expansion behavior, and a restored notch droplet animation.

A launch update card slides in when a newer version is available, with a custom download action and a quiet Maybe later option. The software update page has a refreshed download button.

The collapsed Island sits 3 dp below the camera cutout. Opening it with the camera gesture reveals the collapsed pill for five seconds; it expands only after the user interacts. The media card fills the expanded Island edges.

Settings now have a shape preview, clearer groups, icons, and search.

Island corner choices clip the actual surface, removing the mismatched grey corner layers.

The collapsed player shows available media artwork, including Spotify session and notification thumbnails. The media panel and three distinct waveform shades follow the artwork, with a dark fade at the bottom.

The slider interpolates playback smoothly, handles seeking and cancellation, and supports keyboard/accessibility input. Transport controls adapt to compact panel heights without clipped discs.

The ARM64 APK stays below 20 MB. Existing settings, enrolled voice profiles, and update support are retained.

