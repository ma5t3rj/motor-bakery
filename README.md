# Motor Bakery — Live Marketplace Automotive RPG & Coded-Cinema Prototype

![Motor Bakery Loop](assets/motor-bakery-loop.svg)

**Motor Bakery** turns real-world vehicle hunting into an interactive game with real mechanical consequences: scroll privacy-masked live listings (cars, motorcycles, boats), negotiate directly with AI-modeled sellers, decide whether to baseline deferred maintenance in the **Motor Bakery Wrench Bay**, and test-drive the digital twin on real-world roads & coastal water — exporting clean **Z-Depth + Normal passes** for stylized 4K cinema.

## Live Visual Prototypes Included (Zero Build Step — Open Directly in Browser)
- **`index.html`** — Full playable vertical slice: Marketplace scroll → seller haggle → garage wrench bay → WASD/Arrow test drive with live **ComfyUI Z-Depth** and **Normal + Vectors** toggles.
- **`teaser-944-turbo.html`** — Interactive 250,000-mile **1986 Porsche 944 Turbo** teaser simulator: buy a tempting high-mileage transaxle coupe, skip baseline timing-belt/rod-bearing service, and experience real mechanical consequences 264 miles into full-boost corner drifting.

## System Flow
```mermaid
flowchart LR
    A["Live Marketplace Feed (Privacy Masked)"] --> B["AI Seller Haggle Engine"]
    B --> C{"Garage Baseline Fork"}
    C -->|"Service Belts / Bearings"| D["Reliable 300+ Mi Drive"]
    C -->|"Skip Garage -> Road Trip"| E["Wear & Mechanical Failure"]
    D & E --> F["Three.js / Godot / CesiumJS + Z-Depth Cinema Pass"]
```

## Open Modules — Collaborators Welcome!
1. **Listing Normalization & Privacy Masking Adapters:** Strip all seller PII/phone/addresses into clean standardized vehicle JSON cards.
2. **Mechanical Wear & Failure Simulation:** Realistic mileage/thermal wear models (timing belts, cooling systems, rod bearings, marine impellers).
3. **Real-World Driving Integration:** CesiumJS + Google Photorealistic 3D Tiles + OpenStreetMap road splines with Floating-Origin precision.
4. **Deterministic Cinema Export:** Clean native Z-Depth & Surface Normal frame buffers for Wan 2.2 VACE / ComfyUI stylized renders.

## Links
- Studio: https://m53studios.com
- Live Build Stream: https://www.twitch.tv/ma5t3rj
- Animated Series: https://www.youtube.com/@AoA_Series
