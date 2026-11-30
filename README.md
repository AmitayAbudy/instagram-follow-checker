# Instagram Follower Checker

This Python script analyzes your Instagram followers and following lists (JSON or HTML exports) and prints which users you follow who don't follow you back.

## Requirements

- Python 3
- `requests` (`pip install requests`)
- BeautifulSoup (`pip install beautifulsoup4`)
- `rich` (`pip install rich`) — optional but recommended for enhanced terminal UI

## Usage

1. Clone the repository or download the script (`followers_checker.py`).
2. Download your Instagram data in **JSON** or **HTML** format (see below).
3. Place the `connections` folder in the same directory as the script.
4. Run the script:

```bash
python followers_checker.py
```

By default, the script looks for:
- Followers: `connections/followers_and_following/followers_1.json`
- Following: `connections/followers_and_following/following.json`

You can also specify paths manually (supports both `.json` and `.html` files):

```bash
python followers_checker.py --followers custom_followers.json --following custom_following.json
```

You can skip network validation (faster, offline) with:

```bash
python followers_checker.py --skip-validation
```

To only see what changed since the last run (no network requests):

```bash
python followers_checker.py --changes
```

## Features & Terminal UI

- **Rich Terminal Dashboard**: Displays summary stats, categorized multi-column tables, and badges for easy scanning.
- **Interactive Flagging**: Post-run terminal menu allows you to flag celebrities, public figures, or brand accounts you don't expect to follow you back. Flagged accounts are saved to `ignored_users.json` and automatically separated from **The Shame List** on future runs.
- **Full Profile Caching**: Caches validation results (both valid active profiles and invalid/deleted profiles) in `profile_cache.json`. Subsequent runs skip HTTP checks for all cached profiles, executing instantly!
- **Incremental Cache Persistence**: Saves progress every 10 network checks so progress is never lost even if interrupted.
- **Changes Since Last Run**: Every run is remembered in `run_snapshot.json`. Pick "What's changed since last run" in the menu, or use `--changes`, to see who stopped following you, new followers, and who you started or stopped following. Re-running on the same export keeps showing the changes it brought. Username changes are detected by matching follow dates, which survive a rename, and are listed separately. A rename is missed if the date is missing or several people share it, and that person then shows up as both lost and new.
- **Search & Export**: Interactively search for usernames, export structured reports, or trigger on-demand profile re-validation.

## CLI flags

- `--skip-validation`, `-s`: skip the HTTP profile validation step and treat all detected non-followers as valid.
- `--cache-file`, `-c`: path to the JSON file storing cached profile validation statuses (default: `profile_cache.json`).
- `--ignored-file`, `-i`: path to the JSON file storing expected non-followers / celebrities (default: `ignored_users.json`).
- `--revalidate`, `-r`: force re-validation of all profile statuses over the network, updating the cache.
- `--non-interactive`, `-n`: disable the interactive menu loop post-run (useful for automated scripts).
- `--changes`, `-d`: only show what changed since the last run, then exit. Makes no network requests.
- `--snapshot-file`: path to the JSON file that remembers the previous run (default: `run_snapshot.json`). Use a separate file per account if you check more than one.

## Network & rate-limiting

- The script performs HTTP requests to Instagram for validation. Ensure you have network access when running it.
- To reduce the chance of rate-limiting, avoid running the script repeatedly in quick succession.

## Obtaining your Instagram data

Before running the script, follow this [tutorial](https://help.instagram.com/181231772500920) to access and download your Instagram information. You can select either JSON or HTML format. Select only the option to download your followers and following data. Also remember to request data from "All time", not just the past year.
