# Trivia Content

> ⚠️ **LIVE DATA. DO NOT BREAK.**
> The Quick Trivia Pro app on the App Store reads these files directly from the `main` branch. A bad change here breaks the live app for every user.

## Rules for any change
- **Never** rename, move or delete a category file.
- **Never** change field names, field order or the file layout.
- Every question keeps: `id`, `category`, `type`, `difficulty`, `question`, `correct_answer`, `incorrect_answers` (3 items). `movies.json` and `tv-shows.json` also have `release_year`. Never add, remove or rename a field.
- **Never** change or reuse an `id`.
- Only edit the *text* of questions and answers.

## How to change it safely
1. Make the change on a new branch and open a pull request. Never commit straight to `main`.
2. Check **Files changed**: only question and answer text should differ.
3. Merge, then play that category in the app.
4. If anything breaks, click **Revert** on the pull request and merge the revert.

## Categories
Each file holds 300 questions: 100 easy, 100 medium, 100 hard.

| File | Category |
|---|---|
| `animals.json` | Animals |
| `geography.json` | Geography |
| `history.json` | History |
| `movies.json` | Movies |
| `music.json` | Music |
| `science.json` | Science |
| `seasonal-christmas.json` | Christmas (seasonal, swapped in for the holidays) |
| `sports.json` | Sports |
| `tv-shows.json` | TV Shows |

## Copyright
Copyright © 2025-Present Taz Heath / Web Services Utah LLC

All rights reserved.

This content may not be copied, reproduced, or distributed without written permission.
