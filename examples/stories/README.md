# Sample stories

Each JSON file is a complete `studio apply` request. The samples use generated
scenes and locally composed soundtracks.

| Sample | Duration | Scenes |
| --- | ---: | --- |
| [Dry-run tip](dry-run-tip.json) | 24 s, vertical | Title, terminal, timing chips and end card |
| [Example reading log](sample-reading-log.json) | 22 s, vertical | Title, counter, bar chart and end card with clearly labeled fictional data |
| [Lantern teaser](lantern-teaser.json) | 19.2 s, landscape | Title, feature chips and end card for a fictional project |

From the repository root, pass one of these paths to `studio apply --request`.
Start with `--dry-run true` and check the schedule, then follow the
[build and render walkthrough](../../docs/STORY.md) to export an MP4.
