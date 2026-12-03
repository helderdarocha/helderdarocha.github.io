---
layout: post
title:  "Data visualizations with D3.js"
date:   2026-12-03 18:30:00 -0300
categories: d3 dataviz
description: "Restarting my blog with projects on data visualization, IoT, electronics and programming. First up: an interactive D3.js dashboard of global temperatures, 1940–2026."
image: /public/images/2026-12/temperature-dashboard.png

---

Hi! I'm restarting this blog after a long pause. I'll use it to write about the projects I work on, most of which end up in my [GitHub repositories](https://github.com/helderdarocha): data visualization on the Web, IoT and electronics, and other programming experiments. Whenever possible, a post will link to working code you can try, read or download.

I'll start with data visualization. Most of what I've written about it is in my book [*Learn D3.js, Second Edition*](https://www.packtpub.com/en-us/product/learn-d3js-9781837639151), published by Packt in 2026. It is a hands-on guide to D3.js v7 and modern JavaScript, from the basics of selections, scales and SVG shapes to charts, hierarchies, networks and maps. All the code from the book is on GitHub at [PacktPublishing/Learn-D3.js-Second-Edition](https://github.com/PacktPublishing/Learn-D3.js-Second-Edition).

A book page is not the best place to see an interactive chart, though, so this is also where I'll publish live visualizations: some based on examples from the book, some new, and some just experiments.

## First example: global temperatures

The first one is a small dashboard of **monthly global temperature anomalies from 1940 to 2026**:

**[Open the dashboard →](https://helderdarocha.github.io/temperature-dashboard/)**

It shows the same data in three ways:

* **Whole period**: every month as a single time series.
* **By month**: one line per year, over January to December.
* **Spiral**: one loop per year around a twelve-month clock, so warmer years sit further from the center.

Press *Start animation* and the three charts are drawn year by year, together. Afterwards you can hover over any year to highlight it in all of them. Each chart also works on its own: [single line](https://helderdarocha.github.io/temperature-dashboard/singleline/), [one line per year](https://helderdarocha.github.io/temperature-dashboard/multiline/) and [spiral](https://helderdarocha.github.io/temperature-dashboard/spiral/).

The data comes from the ERA5 reanalysis of the Copernicus Climate Change Service, via [Our World in Data](https://ourworldindata.org/grapher/global-temperature-anomalies-by-month), shifted to a 1951–1980 baseline. The value for November 2026 is a preliminary estimate. The dashboard uses D3 v7 and plain JavaScript modules, with no build step, and the code is at [helderdarocha/temperature-dashboard](https://github.com/helderdarocha/temperature-dashboard).

More soon!
