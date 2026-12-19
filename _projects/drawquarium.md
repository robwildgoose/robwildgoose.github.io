---
title: Drawquarium
status: In Review
project_type: Personal app
summary: A calm, creative aquarium client on .NET 11 MAUI and SkiaSharp for drawing fish, crabs, and plants with stencil overlays, tracking your tank roster, and watching them move.
platforms:
- Android
tech:
- .NET 11 MAUI
- C#
- SkiaSharp
order: 8
privacy_url: /privacy/drawquarium/
terms_url: /terms/drawquarium/
---

## Drawing Your Own Tank Mates in Drawquarium

Built so you can sketch fish, crabs, and plants with optional stencil guides, drop them into your tank, track everything in your roster, and watch them come to life.


### What's Included in so far.

- **Draw Fish, Crabs & Plants:** Sketch custom creations on the canvas with multi-pen strokes and full undo history, then release them straight into the tank.
- **Stencil Overlays:** Toggle outline stencils over the sketchpad to trace or guide shapes for fish, crabs, and plants while keeping your own colors and strokes stencil lines do not stay in the finished creation.
- **Tank Roster:** View a list of every fish, crab, and plant currently in your tank so you can see your ecosystem at a glance.
- **Live Tank Motion:** Watch fish steer through the open water column, crabs stay grounded along the floor, and plants sway gently in the current.

### Under the Hood (Notebook Architecture)

- **Baked Multi-Pen Sprites:** Strokes are baked onto a transparent `SKImage` (keeping an un-deformed base sprite for wiggling) so multi-colored pen work stays locked together at 60 FPS.
- **Zero-Account, Local-First:** Drawings live locally in app storage with optional LAN/QR pairing to send creations between devices without requiring accounts.

### App Store Screenshots

<div class="row g-3 project-gallery" aria-label="Drawquarium App Store screenshots">
  <div class="col-3">
    <img class="img-fluid rounded" src="/assets/images/drawquarium/screen-0.png" alt="drawquarium screenshot 1">
  </div>
  <div class="col-3">
    <img class="img-fluid rounded" src="/assets/images/drawquarium/screen-1.png" alt="drawquarium screenshot 2">
  </div>
  <div class="col-3">
    <img class="img-fluid rounded" src="/assets/images/drawquarium/screen-2.png" alt="drawquarium screenshot 3">
  </div>
  <div class="col-3">
    <img class="img-fluid rounded" src="/assets/images/drawquarium/screen-3.png" alt="drawquarium screenshot 4">
  </div>
</div>