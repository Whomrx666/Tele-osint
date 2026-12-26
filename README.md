# TeleOSINT
![Tele-osint preview](tele-osint.jpg)

<p align="center">
  <strong>Advanced Telegram OSINT Framework</strong><br>
  <em>"In-depth intelligence from Telegram, at your fingertips." – Mr.X</em>
</p>

## Introduction
**TeleOSINT** is an advanced OSINT (Open Source Intelligence) framework focused on Telegram, designed for ethical hackers, security researchers, and curious analysts. It provides a comprehensive suite of modules to profile Telegram users, analyze chats, enumerate members, search messages, download media, track activity patterns, and much more.
Developed by **Mr.X**, TeleOSINT leverages the **Telethon** library and rich CLI UI (powered by `rich`), delivering a smooth and powerful experience for conducting detailed Telegram intelligence gathering.
This tool supports interactive menu-driven use as well as command-line operations, with options to export reports in JSON, CSV, and Markdown formats.

## Features
- **User Profiling:** Extract detailed information about a Telegram user, including bio, status, linked groups, and behavioral footprint.
- **Chat Analysis:** Analyze group or channel activity, including posting patterns, top contributors, hashtags, links, and media breakdown.
- **Member Enumeration:** List all members and administrators in groups/channels.
- **Keyword Search:** Search messages for specific keywords within chats.
- **Media Downloading:** Archive profile photos or download media from messages.
- **Behavioral Analytics:** Timezone estimation based on posting hours, trending hashtags, sticker stats, and more.
- **Invite Preview:** Preview info from invite links without joining.
- **Deleted Message Detection:** Attempts to identify deleted messages by detecting gaps in message IDs.
- **Export Capability:** Export results in JSON, CSV, and Markdown for further analysis or record keeping.
- **Interactive CLI:** User-friendly, colorful terminal interface with help and guide menus.
- **Multiple Authentication Options:** API ID and hash from `my.telegram.org`, with configuration saving.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Tele-osint.git
$ cd Tele-osint
$ python3 install.py
```
## Run manually
```
$ python3 tele-osint.py
```

## First time setup:
- Obtain your Telegram API credentials:
  1. Go to [https://my.telegram.org](https://my.telegram.org) and log in.
  2. Select "API development tools".
  3. Create an application to get your `api_id` and `api_hash`.

- On first run, TeleOSINT will ask for API ID, API Hash, and session name. You can save these config settings.

### Interactive Menu
- After login, you will see the main menu with **30 module options**.
- Type the number corresponding to the functionality you want:
  
  For example:

  - `1` – User Profile
  - `2` – Chat Analysis
  - `3` – Members Lister
  - ... and many more.

- You can type:
  - `help` to display module descriptions,
  - `guide` to revisit this guide,
  - `about` for author & project info,
  - `0` to exit.

- You will be asked to input targets (`@username`, numeric user ID, or Telegram links including invite links).

### Command-Line Mode Examples
Run operations directly from CLI:
```bash
$ python3 teleosint.py user @targetusername --messages 0 --export json,md
$ python3 teleosint.py chat @groupname --limit 1000 --export csv
$ python3 teleosint.py members @channelusername --limit 0
$ python3 teleosint.py search @groupname keyword --limit 500
$ python3 teleosint.py overpower
```

## Modules Overview

| #   | Module                     | Description                                               |
|-----|----------------------------|-----------------------------------------------------------|
| 1   | User Profile               | Profile detailed info about a Telegram user               |
| 2   | Chat Analysis             | Analyze group/channel stats and behaviors                 |
| 3   | Members Lister            | Enumerate members and admins in a group/channel          |
| 4   | Keyword Search            | Search chat messages by keyword                            |
| 5   | Overpower Mode            | Fun cyberpunk-style animation and status display          |
| 6   | User ID Lookup            | Lookup user by numeric ID                                  |
| 7   | User Photo Archive        | Download all profile photos of a user                      |
| 8   | Common Chats             | Show common groups/chats with a user                       |
| 9   | Last Seen Info            | Check user's last online status                            |
| 10  | Bot Inspector             | Inspect Telegram bot commands and description             |
| 11  | Chat Media Stats          | Media analytics in a chat                                  |
| 12  | Pinned Messages           | Fetch pinned messages from a chat                          |
| 13  | Link Extractor            | Extract all URLs in chat messages                          |
| 14  | Chat Activity Stats       | Activity patterns by day/hour/week                         |
| 15  | Admins Lister             | List admins and creator of a chat                          |
| 16  | Invite Preview            | Preview invite links without joining                       |
| 17  | Date Range Search         | Search messages by date range                              |
| 18  | Message Downloader        | Download media from specific message ID                    |
| 19  | Timezone Estimator        | Estimate timezone based on posting times                   |
| 20  | Bio Extractor             | Extract user bio and birthday info                         |
| 21  | Forward Source Analysis   | Analyze sources of forwarded messages                      |
| 22  | Sticker Stats             | Get statistics on sticker use                              |
| 23  | Media Downloader          | Bulk download media from chat                              |
| 24  | User Message Search       | Search messages from a specific user                       |
| 25  | Geo Chat Search           | Search chats near given GPS coordinates (not supported)   |
| 26  | Trending Hashtags         | Show trending hashtags in a chat                           |
| 27  | Last N Messages           | Get last N messages in a chat                              |
| 28  | Deleted Message Detector  | Detect possible deleted message IDs                        |
| 29  | Export Last Report        | Export last run's data to files                            |
| 30  | About                     | Show TeleOSINT and author info                             |
| 0   | Exit                      | Exit the TeleOSINT terminal                                |

## Important Notes
- **Authorization:** Use this tool only on Telegram accounts, groups, or channels you own or have explicit permission to analyze.
- **Legal Warning:** Unauthorized use is illegal and unethical.
- The author assumes no responsibility for misuse.
- Telegram API limits may cause delays (e.g., flood waits).

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Tele%20osint-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>