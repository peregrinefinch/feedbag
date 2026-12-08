# Feedbag

[![Package Version](https://img.shields.io/hexpm/v/feedbag?style=for-the-badge&color=75618E)](https://hex.pm/packages/feedbag)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Ffeedbag.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://feedbag.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/peregrinefinch/feedbag/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/peregrinefinch/feedbag/actions/workflows/test.yml)

Atom and RSS feeds and sitemaps for Pooka. Text is escaped for XML,
addresses must be absolute, dates are written in UTC, and responses carry
an `ETag` so readers download a feed only when it changes.

## Installation

```sh
pooka add feedbag
```

## Usage

```pooka
module main

import feedbag.{Location}

main() {
  let assert Ok(map) = feedbag.sitemap([
    Location("https://notes.example/", Some("2026-12-04")),
    Location("https://notes.example/about", None),
  ])
  echo map
}
```

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
