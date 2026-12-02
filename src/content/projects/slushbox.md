---
code: R02
title: Slushbox
summary: An educational 3D web toy where you drive a real torque-converter automatic gearbox and see what happens inside it.
headline: See inside an automatic gearbox
status: in-service
period: "2026"
featured: false
order: 2
kind: open-source
setup: Automatic gearboxes are hard to picture from a diagram or a video. This web toy allows car fans to drive one themselves and watch what happens inside, in 3D. A hobby project, and a first project in three.js.
change: A Vite, React and three.js front end over a small TypeScript simulation. Four real gearboxes, from a 1973 3-speed to a 2013 8-speed, are described as data, and a gear solver works out every ratio and shaft speed. Hosted on Azure Static Web Apps.
result: Ten releases, v1.0 to v1.9, between 28 November and 2 December 2026. Every gear ratio on screen is exact, and the tests reproduce every published ratio. Working on mobiles.
measurements:
  - label: Gearboxes modelled
    before: "4"
  - label: Releases, v1.0 to v1.9
    before: "10"
  - label: From v1.0 to v1.9
    before: "4"
    unit: days
stack:
  - TypeScript
  - React
  - three.js
  - React Three Fiber
  - Vite
  - Vitest
  - Zustand
  - Web Audio
  - Azure Static Web Apps
  - GitHub Actions
links:
  - label: Try it
    url: https://slushbox.louislawson.co.uk
  - label: Source
    url: https://github.com/louislawson/slushbox
---

### what it is

A web toy for curious car fans. You take the brake off, press the throttle and watch a torque-converter automatic pull away, shift up and lock up at a cruise. Click any part and the camera moves in, with a plain-English explanation and an optional "How does this really work?" section for the maths. ("Slushbox" is affectionate car slang for an automatic.)

The rule for every feature is "educational yet fun": it has to teach something or make the toy more fun to play with. After about ten minutes, a visitor should be able to explain why an automatic can sit still in gear, how a planetary gearset gives different ratios, how a gearbox changes gear, and why the lock-up clutch saves fuel.

### four gearboxes

- A 3-speed GM TH350 in a 1973 Chevrolet C10: a Simpson gearset and no lock-up clutch, so the converter always slips.
- A 4-speed GM 4L60-E in a 1993 Chevrolet C1500: clutches, a band and one-way clutches swapping over at each shift.
- A 6-speed ZF 6HP26 in a 2005 BMW 545i: one simple gearset feeding a Ravigneaux.
- An 8-speed ZF 8HP70 in a 2013 Ram 1500: four gearsets and five shift elements, three applied in every gear.

Side by side, they show forty years of progress. Hold 100 km/h in each and the fuel readout shows why more gears and an earlier lock-up use less fuel.

There's more to try: a stall test, slow-motion shifts that show which element hands over to which, engine braking in the manual ranges, and two converter faults to break and diagnose. A sandbox with one planetary gearset lets you drive, hold or free each part and watch the ratio change.

### the gear solver

Each planetary gearset obeys one equation that links its sun, ring and carrier speeds. The solver applies that equation to every gearset, adds a constraint for each applied clutch or brake, and solves the lot. Any gear on any gearbox comes out exact. A gear that doesn't fully pin the gearbox down is reported, not guessed.

A gearbox is data: its gearsets, shafts, clutches and brakes, and which elements apply in each gear. A vehicle is data too: its engine curve, weight, axle ratio, shift points and fuel figures. Adding the 3-speed meant adding data and a 3D scene, with no new physics.

The drivetrain is kept simple on purpose. An engine torque curve, the torque converter, the gearbox, the axle and the vehicle are stepped every frame. The converter uses the standard K-factor model. Fuel uses a Willans line, tuned to each vehicle's official highway figure, or a typical period figure for the 1973 truck.

### exact numbers, friendly pictures

Every tooth count, ratio and clutch application chart is sourced and checked in a data document. The simulation was written test-first, and the tests reproduce every published ratio and check the shifts, the engine braking and the fuel.

Engine, vehicle, converter and fuel figures are representative rather than manufacturer data, and the site says so. The 3D layout is spread out and slowed down so you can follow it. Colour shows the type of part. Applied clutches, brakes and bands turn near-black, released ones are pale, and a label names every applied element too.

### how it was built

A solo hobby project, built with Claude Code one small playable step at a time. Each phase was planned and questioned until nothing was left assumed, then built, checked on desktop and phone, and released. The plan records the decisions, and everything left out.

### hosting

The Static Web App was created in the Azure portal and deploys through the GitHub Actions workflow that Azure generates, at a subdomain of this site. There's no backend, no accounts and no analytics.

### what it doesn't have

There's no Terraform and no OIDC. The workflow signs in with the deployment token Azure created, kept as a GitHub secret. For a hobby toy that was the simplest option; the other projects here show the Terraform and OIDC route.

Some ideas are parked because they cost a lot for what they would teach: clutch-to-clutch shift physics, particle fluid, guided tours and missions. Slow-motion shifts show the handover as a picture instead.
