---
name: frontend-ui-engineering
description: Build and polish usable responsive interfaces using the project's actual design language, accessibility and runtime verification.
---

# Frontend Ui Engineering

Concise local adaptation of Addy Osmani's agent-skills 0.6.22 (MIT), source: https://github.com/addyosmani/agent-skills/blob/abeb209c43eb9fff62ab078d48c16d8d11d6257c/skills/frontend-ui-engineering/SKILL.md (blob e6822e647302ddc06ed55f2957e7bd5ceee912dc). No embedded scripts, external services, or mandatory additional dependencies. Follow project rules and user scope alongside Ponytail, Caveman, and Graphify.

- Start from the screen's job, primary action, required states and existing design tokens/components. When design is distinct, use two or three relevant approved references to establish hierarchy, density, navigation, responsive behavior and interactions; borrow principles, never another product's branding or exact layout.
- Prefer composition, small cohesive components, simplest adequate state, and separate data loading from presentation when useful. Reuse typography, spacing, color and controls. Avoid generic AI layouts, excessive gradients/shadows, arbitrary styling and decorative clutter.
- Cover loading, empty, error, permission, success and disabled states. Ensure responsive layout and real content, no clipping; use appropriate touch targets, keyboard navigation, visible focus, proper labels/roles, modal focus handling and screen-reader announcements. On web aim for WCAG 2.2 AA (4.5:1 normal text, 3:1 large text; don't rely on color alone); adapt to native/Roblox platform constraints honestly.
- Verify real rendered UI at relevant viewport/device sizes, including mobile, using existing tools. Check console/runtime errors and interactions; inspect visual finish and accessibility. Preserve approved UI and existing tests; don't install new toolchains solely for checking or claim device tests not performed.
