# Fragment Flow – Multithreaded Chrome Extension Download Manager

## Overview

Fragment Flow is a Chrome extension download manager designed to improve download speed and reduce system lag during large file downloads. It uses multithreading and parallel processing to divide a file into smaller segments and download those segments simultaneously.

Instead of allowing download threads to remain idle after completing their assigned segments, the extension dynamically reallocates available threads to unfinished segments. This approach aims to improve resource utilization and provide a smoother, more responsive downloading experience than traditional browser download managers.

## Objectives

- Apply multithreading and parallel processing to file downloads.
- Split large files into smaller chunks for simultaneous downloading.
- Dynamically reassign threads when their current chunks are completed.
- Reduce frame drops, pixel lag, and user-interface performance issues during downloads.
- Improve CPU and bandwidth utilization.
- Support pause and resume functionality.
- Use HTTP Range requests for segmented downloading.
- Provide a simple interface for monitoring downloads.

## How It Works

1. **File segmentation:** The download manager divides a supported file into smaller segments.
2. **Parallel downloading:** Multiple threads download different segments simultaneously using HTTP Range requests.
3. **Dynamic thread allocation:** When a thread finishes its assigned segment, it can be reassigned to an unfinished segment, reducing idle time.
4. **Download monitoring:** The extension provides an interface to monitor the download process.
5. **Pause and resume:** Downloading can be paused and resumed, as supported by the extension.

## Key Concepts

- Multithreading
- Parallel processing
- File chunking
- Dynamic thread reallocation
- HTTP Range requests
- CPU and bandwidth utilization

## Installation

1. Clone or download this repository.
2. Open Chrome and navigate to `chrome://extensions`.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the project directory.

## Usage

Open the extension from the Chrome toolbar and use its download interface to manage supported downloads. The available controls and behavior depend on the implementation in the extension.

## Project Structure

The repository contains the Chrome extension interface, scripts, styles, icons, and supporting documentation. Refer to the source files for the implementation details.

## Team

- Akarshana S (24PD02)
- Mithun Surya K Y (24PD24)

## Project Summary

Fragment Flow explores how segmented downloads, parallel execution, and dynamic thread management can improve download performance while keeping the browser experience responsive.
