---
layout: post
title: "A* Search with Claude"
date: 2026-12-12 15:11:00 +0100
categories: post
---

I've been interested in algorithms and data structures ever since studying computer science at university. However, it's easy to forget how an algorithm is implemented, how it works, and even why it works. Visualizations can help with all three.

I've had it on my mind for some time to do a simple visualization of A* search, an algorithm that finds the cheapest path between two points when each step has a cost.

I never found the time, but recently revisited the idea as a way to get more familiar with Claude Code. I first had Claude build the app in Java, then had it rewrite the app as a web app. You can [try the app here](/static/apps/astar/).

<!--more-->

The app includes instructions for using it, and an overview of how A* search works.

<iframe id="astar-app" src="/static/apps/astar/" title="A* search visualization" loading="lazy"
        style="width: 100%; height: 640px; border: 1px solid #e8e8e8; border-radius: 6px;"></iframe>
<script>
  // The post column is narrow, so the app uses its stacked layout, which is
  // taller than the frame. Size the frame to fit the app, so readers don't
  // have to scroll inside it, and resize it when the app's sections change
  // size (for example when its help is expanded or collapsed).
  // The app is on the same site, so the page can measure it.
  (function () {
    var frame = document.getElementById('astar-app');
    frame.addEventListener('load', function () {
      var doc = frame.contentDocument;
      var win = frame.contentWindow;
      var app = doc && doc.querySelector('.app');
      if (!app) return;
      // Keep the app's rows at their natural height. By default they stretch to
      // fill the frame, which would stop it shrinking when a section is collapsed.
      app.style.alignContent = 'start';
      // The app's sections. On narrow screens the app moves the grid and buttons
      // out of .grid-area into the main layout, so include those as well.
      var sections = app.querySelectorAll(':scope > *, .grid-area > *');
      var fit = function () {
        // Measure the content itself: the app always fills the frame,
        // so its own height would never let the frame shrink.
        var bottom = 0;
        sections.forEach(function (el) {
          bottom = Math.max(bottom, el.getBoundingClientRect().bottom);
        });
        var padding = parseFloat(win.getComputedStyle(app).paddingBottom) || 0;
        frame.style.height = Math.ceil(bottom + win.scrollY + padding) + 'px';
      };
      var observer = new ResizeObserver(fit);
      sections.forEach(function (el) { observer.observe(el); });
      fit();
    });
  })();
</script>

[Open the app in a full window](/static/apps/astar/)

## Lessons learned

- Refreshing my memory of how A* search works, and how Dijkstra's algorithm relates to it: it's A* with a heuristic of `0` for every cell
- Learning how to use Claude Code to build apps. It showed me how easy it is to work with Claude by describing the result I want rather than the code to get there. I didn't have to deal with the low-level details of writing the code, and still got exactly what I wanted.

Give the app a try. 

Press **G** to generate terrain, **H** to show each cell's weight, and **D** to compare A* with Dijkstra's algorithm. 

Next, I'm curious to see what else I can build with Claude.
