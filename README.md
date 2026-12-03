# Whatnot Price Checker

Look up Pokémon TCG card prices during Whatnot live streams using a Chrome extension and a local Python backend. Press **W** while a card is on screen to grab the current video frame, read the card info with OCR, and show a price overlay (thumbnail, market price, condition grid, and tags) taken from JustTCG prices.

A legacy PyQt desktop version using OS screen capture is also included below, but the **Chrome extension is the easiest way to run it**—it reads straight from the `<video>` element, so there are no OS screen-recording permissions, DPI scaling issues, or wrong-window captures.

## Quick Start

### 1. Install
Requires Python 3.10+ and a Chromium browser (Manifest V3).

```bash
git clone [https://github.com/edmundchen9/whatnot-price-checker.git](https://github.com/edmundchen9/whatnot-price-checker.git)
cd whatnot-price-checker
pip install -e ".[ocr]"
