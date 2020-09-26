Check the progress on the migration from invidious here.

| Invidious endpoint | Status | Viewtube equivalent | Note |
|---|---|---|---|
| /stats | :warning: Partial | /status | Only shows version, country and author |
| /videos | :heavy_check_mark: Full | /videos | Full reimplementation of the video api |
| /annotations | :x: Not implemented | _tbd_ |  |
| /comments | :x: Not implemented | _tbd_ |  |
| /captions | :x: Not implemented | _tbd_ |  |
| /trending | :x: Not implemented | _tbd_ |  |
| /top | :x: Not implemented | _tbd_ |  |
| /popular | :x: Not implemented | _tbd_ |  |
| /channels | :x: Not implemented | /channels | Check progress here [Channels API #120](https://github.com/ViewTube/viewtube-vue/pull/120) |
| /channels/videos | :x: Not implemented | _tbd_ |  |
| /channels/playlists | :x: Not implemented | _tbd_ |  |
| /channels/comments | :x: Not implemented | _tbd_ |  |
| /channels/search | :white_check_mark: Part of /search |  |  |
| /search/suggestions | :white_check_mark: Part of /search |  |  |
| /search | :heavy_check_mark: Full | /search | Full search implementation, including suggestions and channels |
| /playlists | :x: Not implemented | _tbd_ |  |
| /mixes | :x: Not implemented | _tbd |  |