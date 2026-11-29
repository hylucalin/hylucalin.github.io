---
layout: page
title: "OneDrive Assistant: Download Monitoring & Robust Copying"
description: A local macOS dashboard and resumable, verified copier, built after stalled downloads, storage confusion and repeated failed OneDrive backups.
permalink: /projects/onedrive_pal/
short_name: onedrive_pal
img: assets/img/projects/onedrive_pal/dashboard-demo.jpg
importance: 0
category: fun
github: https://github.com/hylucalin/onedrive_pal
---

I built **OneDrive Pal (`onedrive_pal`)** after struggling to download, sync and back up my OneDrive files. Storage constraints made the situation harder to diagnose, repeated copy attempts failed or stalled, and rclone was not an option for my setup. I needed a clearer picture of what was actually on the Mac and a more robust way to copy a complicated folder structure without starting again after every interruption.

<a class="btn btn-sm btn-outline-primary" href="https://github.com/hylucalin/onedrive_pal">View OneDrive Pal on GitHub</a>

## The problem behind the tool

Hundreds of gigabytes appeared as **System Data** in macOS Settings while files in the visible OneDrive folder still looked online-only. Much of the content was already in hidden local storage, awaiting materialisation. Making those files usable did not require the same amount of additional free space or another full download of the already-cached data.

OneDrive Pal separates **visible files, matching cached content, materialisation and backup-copy progress**, so I can see where work is happening and where a transfer is waiting. An independent backup still needs space at its destination.

## What it does

- A local dashboard for file availability, cache content, remaining work and observed progress.
- A resumable copier that retains the relative folder structure of regular files and verifies content with SHA-256.
- Failure logs and retained partial files, so an interrupted copy can be reviewed and resumed.
- Local operation with no account login, uploads, external assets or telemetry; Python 3.10+ and no third-party runtime packages.

The dashboard observes OneDrive rather than changing its internal download queue. The copier reads files through OneDrive and produces a separate, verified local copy.

{% include figure.liquid loading="lazy" path="assets/img/projects/onedrive_pal/dashboard-demo.jpg" title="OneDrive Pal dashboard with synthetic data" alt="Gold and pale ocean-blue OneDrive Pal dashboard showing fictional folders, cached data, materialisation and copy progress" class="img-fluid rounded z-depth-1" %}

<div class="caption">
  The gold-and-ocean dashboard, inspired by golden shaded cat near the sea. All folders, filenames and figures in this browser screenshot are synthetic.
</div>

Before attempting recovery, I recommend cleaning up unwanted files in OneDrive online and letting deletions sync. Active code, virtual environments and build outputs belong outside the synced folder; preserve important work before removing anything.
