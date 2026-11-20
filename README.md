# Robotics Fieldnote — .NET to Robotics Roadmap

An interactive, source-backed learning roadmap for a frontend-focused engineer moving into robotics, using a C# .NET 8 laboratory liquid-handling robot as the reference system.

## Curriculum

The roadmap is organized as a prerequisite-ordered timeline with **10 phases and 20 detailed learning units**:

1. C# systems foundations — async/await, cancellation, concurrency, Channels and dependency injection.
2. Communication & embedded Linux — serial, CAN/CANopen, RPC/gRPC/MQTT and ARM Linux.
3. Electronics & sensors — electrical fundamentals, GPIO/buses, switches, encoders, load cells and sensor conditioning.
4. Motion & mechanisms — stepper motors, drivers, motion profiles, homing, limits and load-cell contact detection.
5. Feedback control — PID, sampling, stability, tuning and system response.
6. Robotics mathematics & calibration — vectors, rotations, transforms, frames and kinematics.
7. Computer vision — classical OpenCV, camera calibration, homography and fiducials.
8. Safety & recovery — state machines, invariants, E-stop architecture, interlocks and fault recovery.
9. Microplates & liquid handling — plate formats/geometry, well coordinate mapping, pipetting and measurement quality.
10. ROS 2 & general robotics — nodes/topics/services/actions, TF2, C++, Python, simulation and portfolio integration.

Each learning unit includes the reason it matters, core concepts, application to the lab robot, an implementation sketch, a practical exercise and direct references.

## Run locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

Production build and preview:

```bash
npm run build
npm run preview
```

## App features

- Timeline roadmap with phase and lesson navigation.
- Search across phase names, lesson titles and explanations.
- Progress dashboard and completion toggles.
- Per-lesson personal notes.
- Export/import progress as JSON to move between browsers/devices.
- Responsive dark engineering-console layout.

## Data storage

Completion state and notes are saved in the current browser's `localStorage`. They are not automatically synchronized between browsers. Use **Export progress** and **Import progress** to transfer them.

## Technical notes and safety

- React + Vite; no backend required.
- Learning content and reference URLs live in `src/main.jsx`.
- References point to official documentation, standards organizations, textbooks and vendor resources. Confirm current revisions and the exact datasheets for your hardware before implementation.
- This educational roadmap is not a machine safety design. A real robot requires a machine-specific risk assessment, validated safety functions and qualified safety engineering. Never rely on ordinary application code as the sole E-stop mechanism.
