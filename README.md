# Flight Deck — GPT-6 Flight Simulator

A standalone browser-based 3D light-aircraft simulator built with Three.js. The ChatGPT/GPT-6 implementation lives in this repository; the Gemini implementation is maintained independently in its own repository.

## Live application

https://pinakbakshi.github.io/flight-simulator/

## Run locally

```bash
python -m http.server 8000
```

Open http://localhost:8000.

## Flight controls

- **W / S:** pitch control
- **A / D:** roll control
- **Q / E:** rudder
- **Space:** parking brake toggle
- **Mobile:** touch yoke, throttle and rudder sliders, optional device orientation (iOS permission required)
- **Chase Cam / Orbit Cam:** change camera view
- **Reset:** return to the pre-flight state

Start the engine, release the parking brake, advance throttle progressively and maintain runway alignment. The trainer should accelerate toward approximately **55 knots** before a gentle rotation input. Avoid abrupt control movements.

## Scenario rules and flight model

The current scenario is a light single-engine trainer operating from a marked runway. The simulator now includes:

- SI-unit force model with altitude-dependent air density, dynamic pressure, lift coefficient versus angle of attack, induced and parasitic drag, thrust, gravity and a representative trainer-aircraft mass/wing geometry.
- Post-stall lift degradation and a stall warning; recovery guidance prioritizes reducing angle of attack rather than pulling harder.
- Airspeed-dependent aerodynamic control authority and damped pitch, roll and yaw rates, rather than direct attitude changes from the yoke.
- Engine spool-up, throttle-dependent thrust, head/crosswind components and small gust variation.
- Ground roll, rolling resistance, parking-brake force, runway centreline awareness and basic runway-excursion / wing-strike checks.
- Takeoff, climb, stable-flight and landing coaching, with incident conditions for hard, unstable, low-speed or off-field landings.
- HUD values for airspeed, altitude, heading, vertical speed, angle of attack and attitude.

## Important limitations

This is an **educational game prototype**, not certified flight-training software. The aerodynamic coefficients and inertia values are representative approximations, not aircraft-specific validated data. It does not yet model a full six-degree-of-freedom rigid-body solution with a complete inertia tensor, detailed control-surface hinge moments, propeller slipstream, engine/propeller maps, flap/gear systems, terrain collision mesh, ATC, navigation instruments or validated weather. The landing and runway rules are simplified gameplay checks, not operational procedures. Do not use it for real-world flight instruction or decision-making.

Three.js is loaded from jsDelivr, so the app needs an internet connection. Device-orientation behavior and performance still require testing on physical iOS and Android devices.

## Development workspace

See [chat-gpt-gpt-6/](chat-gpt-gpt-6/) for the feature log, changelog, roadmap and development notes.

## Portfolio context

Flight Deck is an educational browser-based simulator prototype. The aerodynamic and operational limitations documented above are intentional: it is not certified training software and must not be used for real-world flight instruction.
