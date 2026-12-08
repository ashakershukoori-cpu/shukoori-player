# Shukoori player

Video player page for the **Shukoori YouTube Kids Protection** TV app.

Samsung (Tizen) and LG (webOS) TV apps run from local files, and YouTube's embedded player needs to be
loaded from a real web address. The TV app shows `player.html` and tells it which parent-approved
video to play, pause or seek. The page uses the official
[YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference) unchanged.
It stores no data, sets no cookies of its own and contains no links.
