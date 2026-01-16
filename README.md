# Race Analysis Page

A static single-page React app for displaying political race analysis visualizations. Shows win probability bar charts and vote share distribution curves with interactive hover states.

![Race Analysis Screenshot](screenshot.png)

## Quick Start

```bash
# Serve locally (required for fetch to work)
python3 -m http.server 8000
```

Then open http://localhost:8000

## Configuration

Edit `config.json` to customize for any race:

```json
{
  "race": {
    "title": "Race Title",
    "subtitle": "Analysis subtitle",
    "notes": "Optional notes shown below charts"
  },
  "candidates": [
    {
      "name": "Candidate Name",
      "role": "Current Position",
      "color": "#B91C1C",
      "winProb": { "mean": 50, "low": 45, "high": 55 },
      "voteShare": { "mean": 35, "stdDev": 5 }
    }
  ],
  "settings": {
    "voteShareMax": 60,
    "winProbExplainer": "Explanation of win probability...",
    "voteShareExplainer": "Explanation of vote share...",
    "footer": "Data source disclaimer"
  }
}
```

## Features

- **Win Probability Chart**: Horizontal bars with uncertainty ranges
- **Vote Share Distribution**: Bayesian normal distribution curves
- **Candidate Cards**: Summary stats for each candidate
- **Interactive Hover**: Highlighting across all chart elements
- **Animated Entry**: Smooth animations on page load

## Tech Stack

- React 18 (CDN)
- Babel standalone (in-browser JSX compilation)
- Pure SVG charts (no charting library)
- No build step required
