# EPAS HMI Simulator

A browser-based **EcoStruxure Power Automation System (EPAS) HMI simulator** for training, demonstrations, and collaborative development. The application models a 13.8 kV substation with utility incomers, generators, bus sections, feeder protection, alarms, load shedding, event history, and operating scenarios.

> **Important:** This project is an offline simulator. It is not intended to control real electrical equipment, replace a protection study, or serve as a production SCADA/HMI.

## Features

- Interactive single-line diagram for a two-bus, 13.8 kV substation
- Two utility incomers, each modeled with a 15 MVA transformer
- Two 5 MW generators with start, stop, trip reset, and Auto/Manual modes
- Eight outgoing feeders with simulated kV, A, MW, Mvar, and Hz measurements
- Bus-tie operation and optional automatic dead-bus transfer
- Select-Before-Operate breaker control with simulated interlocks
- Fast Load Shedding (FLS) with configurable priorities, threshold, and stage delay
- Utility-loss, generator-trip, feeder-fault, and total-blackout scenarios
- Alarm acknowledgement, filtering, event history, and CSV export
- Five-minute load, capacity, and frequency trends
- Role-based access for administrator, operator, and viewer users
- Zoom, pan, and keyboard navigation for the single-line diagram

## Technology

The simulator is a self-contained HTML application using:

- HTML5
- CSS3
- Vanilla JavaScript
- SVG for the electrical single-line diagram
- Canvas for trend charts
- Web Audio API for alarm indication

No package manager, build tool, server, or external JavaScript dependency is required.

## Getting Started

### Option 1: Open locally

1. Clone the repository:

   ```bash
   git clone <YOUR_REPOSITORY_URL>
   cd <YOUR_REPOSITORY_FOLDER>
   ```

2. Open `EcoStruxure_Power_Automation_System_HMI_v2.html` in a modern browser.

For the most consistent browser behavior, serve the folder locally instead of opening it through a `file://` URL.

### Option 2: Run a local web server

Using Python 3:

```bash
python -m http.server 8080
```

Then open:

```text
http://localhost:8080/EcoStruxure_Power_Automation_System_HMI_v2.html
```

Other suitable static servers include the VS Code **Live Server** extension, `npx serve`, GitHub Pages, or any standard web server.

## Demo Accounts

The current simulator contains demonstration accounts for three roles:

| Username | Role | Access |
|---|---|---|
| `admin` | Administrator | Full access, including FLS settings and feeder priorities |
| `operator` | Operator | Breaker and generator control, alarm acknowledgement, and simulations |
| `viewer` | Viewer | View-only access; denied control attempts are logged |

Passwords are documented in the project delivery material and represented by hashes in the HTML source. Usernames and passwords are case-sensitive. After three failed attempts, login is locked for 30 seconds.

### Security warning

The login mechanism is **client-side only** and must not be treated as secure authentication. Anyone who can read or modify the source can bypass it. Before any public deployment:

- Do not publish real or reused passwords.
- Remove demo credentials from public documentation.
- Replace client-side authentication with a server-side identity provider.
- Consider Microsoft Entra ID using MSAL if organizational sign-in is required.
- Add authorization checks on the server for every privileged action.
- Do not connect this simulator directly to operational technology or live substation systems.

## How to Use the Simulator

### Breakers

Click a breaker square to open its control dialog. Choose **OPEN**, **CLOSE**, or **RESET TRIP**, then execute the selected command. The simulator rejects unsafe or invalid operations, including:

- Closing an incomer when utility voltage is unavailable
- Closing a generator breaker when the generator is not running
- Closing a tripped breaker before its lockout is reset
- Reconnecting a feeder when islanded generation capacity is insufficient and FLS is active

### Generators

Click a generator to:

- Start or stop the engine
- Reset a generator trip
- Change between Auto and Manual modes
- Review breaker state and simulated loading

In Auto mode, a generator can start following utility loss, close onto a dead bus, and stop after utility restoration.

### Fast Load Shedding

FLS is enabled in **AUTO** mode by default. When available generation cannot carry the connected load, eligible feeders are shed sequentially:

- **P1:** Essential, never automatically shed
- **P2:** Semi-essential, shed after P3 loads
- **P3:** Non-essential, shed first

Administrators can change feeder priorities, the trigger threshold, and stage delay. Shed loads can be restored manually or through automatic restoration when sufficient capacity is available.

### Tools and Scenarios

Open the **Tools** drawer to run scenarios such as:

- Loss of Utility 1
- Loss of Utility 2
- Loss of both utilities
- Generator 1 or Generator 2 trip
- Total blackout
- Feeder overcurrent fault injection
- Utility restoration
- Reset to the normal operating state
- Plant load adjustment from 50% to 130%

A useful demonstration is to disable FLS, increase plant load, and remove a utility source. This can produce generator overload, frequency collapse, and a cascade blackout.

### Events and Alarms

The event list records operator actions, system events, and alarms. Its colors indicate:

- **Red:** Active and unacknowledged
- **Amber:** Active and acknowledged
- **Green:** Returned to normal but unacknowledged
- **White:** Historical or normal event

Use the filters to show all entries, active alarms, alarm history, or operations. Event history can be exported as CSV.

### Views

The **Views** menu provides:

- Electric Overview
- Load Shedding Table
- Load and frequency trends
- User Roles and Help

### Diagram Navigation

- Mouse wheel: Zoom
- Drag: Pan
- `+` / `-`: Zoom in or out
- `0`: Fit the full diagram
- Arrow keys: Pan while zoomed
- **BUS A**, **BUS B**, and **TOP**: Jump to preset views

## Simulation Model

The default model includes:

| Component | Quantity | Default model |
|---|---:|---|
| Utility incomers | 2 | 12 MW source rating each, through 15 MVA transformers |
| Generators | 2 | 5 MW each |
| Busbars | 2 | Bus A and Bus B at 13.8 kV |
| Bus tie | 1 | Normally open |
| Feeders | 8 | Four on each bus |

Equipment definitions and sample values are located near the top of the JavaScript in the `UTIL`, `GEN`, and `FEED` arrays. The ratings, loads, power factors, and priorities are illustrative and can be changed for demonstrations.

## Project Structure

```text
.
├── EcoStruxure_Power_Automation_System_HMI_v2.html  # Complete simulator
├── EPAS Simulator.docx                              # Delivery notes and usage details
└── README.md                                        # Project documentation
```

The application currently combines markup, styling, simulation logic, and UI behavior in one HTML file. This makes the demo portable, but contributors may eventually split it into separate modules.

## Suggested Development Roadmap

Good first improvements include:

1. Split the application into `index.html`, `styles.css`, data/configuration modules, and JavaScript components.
2. Move equipment settings into JSON with schema validation.
3. Add automated tests for breaker interlocks, generator state transitions, and FLS sequencing.
4. Add deterministic simulation mode by replacing direct randomness and time calls with injectable services.
5. Improve accessibility with keyboard-operable SVG devices, focus indicators, semantic dialogs, and tested color contrast.
6. Add persistent scenario import/export using JSON.
7. Add CI checks with GitHub Actions, ESLint, Prettier, and Playwright.
8. Add an open-source license and a contributor code of conduct.
9. Replace demo authentication before any hosted or multi-user deployment.
10. Add versioned releases and a changelog.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/short-description
   ```

3. Make a focused change and test it in a current version of Microsoft Edge, Google Chrome, or Mozilla Firefox.
4. Confirm that normal operation, utility-loss scenarios, generator controls, FLS, alarms, event export, and role restrictions still work.
5. Commit with a clear message:

   ```bash
   git commit -m "Add deterministic load-shedding test"
   ```

6. Push the branch and open a pull request.

### Pull Request Checklist

- [ ] The change has a clear purpose and limited scope.
- [ ] Existing simulator scenarios still work.
- [ ] New behavior includes tests where practical.
- [ ] No real credentials, customer data, or operational network information are included.
- [ ] UI changes are usable at common desktop resolutions.
- [ ] Documentation is updated when behavior changes.

### Issue Suggestions

When reporting a problem, include:

- Browser and version
- Operating system
- Steps to reproduce
- Expected and actual behavior
- Screenshot or screen recording when useful
- Relevant exported event-list entries, with sensitive information removed

## Disclaimer

This software is for simulation, training, demonstration, and software-development purposes only. Electrical protection settings, interlocking logic, operating sequences, equipment ratings, and load values are simplified examples. They must not be used for engineering design, safety decisions, commissioning, or operation of real equipment.

EcoStruxure and Schneider Electric are trademarks of Schneider Electric or its affiliates. Confirm branding, trademark, logo, and distribution permissions before publishing or redistributing branded assets. Replace any placeholder or embedded branding with approved assets where required.

## License

No license was specified in the supplied project files. Until a license is added, copyright law generally reserves reuse and redistribution rights to the copyright owner.

Before inviting public contributions, add a `LICENSE` file. Common choices are:

- **MIT License:** Simple and permissive
- **Apache License 2.0:** Permissive with an express patent grant
- **GNU GPLv3:** Requires distributed derivative works to remain open source

Choose a license that is compatible with your organization’s intellectual-property, branding, and open-source policies.
