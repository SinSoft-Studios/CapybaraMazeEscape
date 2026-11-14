# Capybara Maze Escape

Public game and privacy pages for Capybara Maze Escape by SinSoft Studios. Uses the same static HTML layout and `docs/` structure as Goblin Workshop and Another Tabata App.

## GitHub Pages

After committing and pushing to `main`, choose **Settings > Pages > Deploy from a branch**, branch **main**, folder **/docs**. No build is required. `docs/.nojekyll` disables Jekyll processing.

Expected addresses once hosting is enabled:

- Home: https://sinsoft-studios.github.io/CapybaraMazeEscape/
- Privacy policy: https://sinsoft-studios.github.io/CapybaraMazeEscape/privacypolicy/capybaramazeescape.html

Use the privacy-policy address in the Play Console store listing and, if the game links to it, in the game. Keep internal links relative.

## Privacy planning

The current game keeps progress on the device only. It has no ads, billing, accounts, cloud saves, analytics, or crash-reporting service, and the Android export does not request the internet permission. The policy says so and describes future features only in general terms, because monetization and any online services are undecided.

Revise the public policy in the same change that adds any of the following, and match the store's Data safety form:

- advertising or purchases (providers, consent and withdrawal, age treatment, retention and deletion)
- accounts, cloud saves, Play Games, analytics, crash reporting, or any server
- a change of intended audience

This repository contains public pages only. Keep implementation in the game project and never add credentials, private project information, or player data here.
