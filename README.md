# Flight Deck — GPT-6 Flight Simulator

A standalone browser-based 3D flight simulator prototype built with Three.js. The ChatGPT/GPT-6 implementation lives in this repository; the Gemini implementation is maintained independently in `flight-simulator-gemini`.

## Live application

Once the GitHub Pages workflow completes: https://pinakbakshi.github.io/flight-simulator/

## Run locally
```bash
python -m http.server 8000
```
Open http://localhost:8000.

## Controls
- W/S: pitch; A/D: roll; Q/E: rudder; Space: brakes
- Mobile: touch yoke, throttle/rudder sliders and optional device orientation (iOS permission required)

## Prototype limitations
This is an experimental browser simulator, not certified training software or a validated flight-dynamics model. Its current force model is simplified; a fully validated 6-DOF rigid-body model, inertia tensor, aerodynamic moments, control-surface modelling, ground steering and device QA remain roadmap items.

## Development workspace
See [chat-gpt-gpt-6/](chat-gpt-gpt-6/) for features, changelog, roadmap and development notes.
