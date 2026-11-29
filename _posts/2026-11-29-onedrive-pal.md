---
layout: post
title: "OneDrive Pal: Monitoring Downloads and Making Backups Reliable"
date: 2026-11-29 00:00:00
description: Why I built a local macOS dashboard and resumable copier after struggling with OneDrive downloads, storage and failed backups.
tags: onedrive macos backup python
categories: software
thumbnail: assets/img/projects/onedrive_pal/dashboard-demo.jpg
---

I built **OneDrive Pal** after struggling with OneDrive downloads, syncing and storage constraints on my Mac. Repeated copy attempts failed, and rclone was not an option for my setup. Hundreds of GB appeared as macOS System Data while files still looked online-only; much of that content was already cached, awaiting materialisation into usable files.

I made a local dashboard to track cached content, materialisation and copy progress, alongside a resumable copier that preserves folder structure and verifies copied files with SHA-256. It helped me recover a usable local copy without restarting every failed transfer. Already-cached content did not need another full download or equivalent additional source space; a separate backup still needs room at its destination.

Before tackling the sync backlog, clean up unwanted files online and let deletions sync. Keep active code, virtual environments and build outputs outside OneDrive.

[Project overview]({{ '/projects/onedrive_pal/' | relative_url }}) · [Source code and quick start on GitHub](https://github.com/hylucalin/onedrive_pal)
