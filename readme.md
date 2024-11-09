![Project Banner](docs/images/readme-banner.svg)

# Binance Crypto Market Data Engine

A Go-based cryptocurrency market data client collection with a static browser chart for viewing market price history.

## Project Type

Backend/API and static chart

## Tech Stack

- Go
- HTML
- JavaScript
- Highstock
- jQuery

## Key Features

- Exchange client packages and command-line examples for market data workflows
- Static cryptocurrency chart page using local JavaScript assets
- Source files for Binance, GDAX, Kraken, and shared market-data helpers
- Useful as a reference project for crypto data ingestion and visualization

## Folder Structure

- binance/ - Binance exchange client code
- cmd/ - command-line examples for exchange calls
- core/ - shared market data helpers
- index.html - static cryptocurrency price chart
- highstock.js, theme.js - local chart dependencies

## Installation

- Install Go if you want to run the command examples.
- No package manifest is present, so use the existing source layout as restored.
- For the chart, open index.html in a browser.

## Run Command

- Static chart: open index.html.
- Go examples: run individual files from cmd/ in a properly configured Go workspace.

## Build Command

No dedicated build script or package manifest was found.

## Usage

Use this repository as a focused project workspace. Start with the files listed in the folder structure section, then follow any project-specific notes in nested README files or configuration files.

## Screenshots

No verified screenshots are included yet. Add real application or notebook screenshots under docs/images/ when available.

## Deployment Notes

The static chart can be hosted on any static web host. The Go tools require a Go runtime/build environment.

## Credits and Attribution

The README banner is an original local SVG created for this repository at docs/images/readme-banner.svg. No external image assets were used.

## Disclaimer

This appears to include restored/reference exchange-client code and local vendor assets. Verify upstream licensing and attribution before publishing publicly.
