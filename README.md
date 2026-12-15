# 5G NR Beamforming

An interactive, scroll-driven explainer of 5G NR beamforming.

Scroll to fly through a 3D night city to a rooftop base station. The page then shows:
- omnidirectional waves and the interference they cause
- an antenna array forming a focused beam
- the beam electronically steering onto a person walking with a phone
- beam management: sweep, measure, determine, report and track

Below the story:
- **Array lab:** the live array factor of a uniform linear array (elements, steering angle, spacing).
- **Beam management** step by step.
- **Cramér–Rao bound** calculator for angle estimation with a uniform linear array.
- The CRB-based optimization loop and the applications: 5G NR, massive MIMO, smart cities, autonomous vehicles and IoT.

Everything is in a single `index.html`; three.js loads from cdnjs.

**Live site:** enable GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).
