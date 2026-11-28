# Changelog

## 0.1.0 — Initial public build
- Added Three.js flight scene, trainer aircraft, runway and terrain.
- Added prototype aerodynamic forces, stall cues, HUD and Flight Coach.
- Added desktop keyboard, mobile yoke, throttle/rudder and device-motion controls.
- Added GitHub Pages Actions deployment workflow.

## 0.2.0 — Scenario-based flight dynamics
- Replaced direct attitude steering with airspeed/dynamic-pressure-dependent pitch, roll and yaw moments with angular-rate damping.
- Added altitude-dependent air density, lift curve, induced/parasitic drag, post-stall lift degradation, engine spool-up and wind/gust components.
- Added taxi/takeoff/climb/flight/landing state handling and runway excursion, wing-strike, stall and unstable-landing checks.
- Expanded Flight Coach guidance and documented the model's educational limitations.
