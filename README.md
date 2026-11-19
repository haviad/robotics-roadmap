# Robotics Fieldnote — .NET to Robotics Roadmap

A self-paced, source-backed interactive learning roadmap for a frontend-focused engineer transitioning into robotics, anchored to a C# .NET 8 lab-automation liquid-handling robot.

## Features
- 10 prerequisite-ordered phases and 35 detailed learning units.
- Per-unit concepts, lab-robot application, implementation sketch, practical exercise and references.
- Timeline roadmap with phase and unit navigation.
- Search, completed-unit filter, progress summary and next-uncompleted navigation.
- Progress persists in the browser using localStorage.
- Responsive dark engineering-console interface.

## Run locally
```bash
npm install
npm run dev
```

Build production assets:
```bash
npm run build
npm run preview
```

## Progress storage
Completion state is stored locally in the current browser under `robotics-done`. It is not synchronized across browsers/devices.

## Technical notes
- React + Vite; no backend required.
- Learning content and reference URLs live in `src/main.jsx`.
- References link to primary documentation, standards bodies, reputable textbooks and vendor documentation. Check current revisions and your exact hardware datasheets before applying concepts to physical equipment.
- Safety standards do not replace a machine-specific risk assessment or qualified safety engineering review.
