# ToolShare BW

A neighborhood tool-sharing demo where neighbors can rent useful equipment, collect income from idle items, and keep borrowing local.

## Live demo

https://mospat-afk.github.io/ToolShare-BW/

## Download

Download [`ToolShare-BW-demo.zip`](./ToolShare-BW-demo.zip) for the standalone app and these instructions. The demo page also has a **Download demo** button.

The ZIP contains a single `index.html` plus this README. Extract it and open `index.html` directly in a browser, or use the local server below.

## Run the demo

The app is a self-contained static page with no build step or external runtime dependencies.

```sh
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Demo features

- Search tools and filter listings by category or neighborhood.
- Sort by price or distance, and save favorite listings.
- Request a rental with pickup scheduling and a refundable deposit breakdown.
- Publish a sample listing to the current session.
- Responsive layout for desktop and mobile.

Listings and booking requests are demo data stored in the page; no payment or backend service is connected.
