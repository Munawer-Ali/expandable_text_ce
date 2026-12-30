## 2.4.2

* Screenshot on pub.dev and in the README, topics for pub.dev search.

## 2.4.1

* Imports `package:flutter/widgets.dart` wherever Material isn't needed, so the package analyzes cleanly on Flutter 3.47+ (Material moving to `material_ui`) and still supports older Flutter versions.

## 2.4.0

First release as `expandable_text_ce`, a maintained fork of `expandable_text` 2.3.0.

- Changing `expanded` after the first build now expands or collapses the text (#35)
- Text is selectable inside a `SelectionArea` (#20, #25)
- New `textScaler` parameter; `textScaleFactor` is deprecated
- Dispose the `TextPainter` used for measuring
- Requires Dart 3.2 / Flutter 3.16
- Tests tap the link text itself (Flutter 3.19+ hit testing, #41)

## 2.3.0

- New callback to handle link taps (`onLinkTap`)
- Improved URL parsing
- Fix unrecognized keywords starting on new line

## 2.2.0

- Text with tappable and styled links (`onUrlTap`, `urlStyle`)
- Text with tappable and styled @mentions (`onMentionTap`, `mentionStyle`)
- Text with tappable and styled #hashtags (`onHashtagTap`, `hashtagStyle`)

## 2.1.0+1

- Expand and collapse animation (`animation`, `animationDuration`, `animationCurve`)
- Tap on the text to expand or collapse the text (`expandOnTextTap`, `collapseOnTextTap`)

## 2.0.0

Null safety support

## 1.3.2

Fix expand link line break when using `prefixText`

## 1.3.1

Fix expand link line break when using `prefixText`

## 1.3.0

- New optional prefix (`prefixText`, `prefixStyle`, `onPrefixTap`)
- New option to change the link style (`linkStyle`)

## 1.2.0

Optional expand text, to disable collapsing

## 1.1.0

New callback for expanded changed (`onExpandedChanged`)

## 1.0.0

New option whether the ellipsis is part of the link (`linkEllipsis`)

## 0.1.0

Initial release
