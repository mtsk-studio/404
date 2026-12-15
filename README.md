# 404 Error Pages

<a href="https://github.com/mtsk-studio">
  <img src="https://raw.githubusercontent.com/mtsk-studio/mtsk-studio/main/assets/404-cover-animated-v3.webp" width="100%" alt="404 — Not Found, Reimagined. Animated Neon Void sculpture with a rotating gyroscope.">
</a>

## The collection

[Explore all seven interactive 404 pages](https://mtsk-studio.github.io/404/) on desktop or mobile.

| # | 404 Experience | Live Demo |
| --- | --- | --- |
| 1 | [Acid](404-acid.html) | [Open Acid](https://mtsk-studio.github.io/404/404-acid.html) |
| 2 | [Bent Reality](404-bent-reality.html) | [Open Bent Reality](https://mtsk-studio.github.io/404/404-bent-reality.html) |
| 3 | [Beach](404-beach.html) | [Open Beach](https://mtsk-studio.github.io/404/404-beach.html) |
| 4 | [Neon Void](404-neon-void.html) | [Open Neon Void](https://mtsk-studio.github.io/404/404-neon-void.html) |
| 5 | [Prism](404-prism.html) | [Open Prism](https://mtsk-studio.github.io/404/404-prism.html) |
| 6 | [Singularity](404-singularity.html) | [Open Singularity](https://mtsk-studio.github.io/404/404-singularity.html) |
| 7 | [Mercury](404Mercury.html) | [Open Mercury](https://mtsk-studio.github.io/404/404Mercury.html) |

## Universal AI Prompt

Copy the prompt into a coding assistant. Describe your idea in the first line, or leave it blank for help choosing a direction.

```text
My idea (optional) —
Site, visual style, home URL and constraints (optional) —

Build an original, interactive 404 error page around my idea. Work as
a creative developer, motion designer and real-time graphics engineer.
Deliver one self-contained 404.html that opens directly in a browser
and works offline.

1. Start with my idea

Use any details I have already given you in this conversation. If the
concept is clear, make sensible choices for missing details and build it.
If I have no concept yet, offer three distinct ideas in one sentence
each. Tell me what forms the 404, what I can do and how the scene reacts.
Ask me to pick one or suggest my own, then wait for my answer.

2. Study how the collection works

Repository — https://github.com/mtsk-studio/404
Gallery — https://mtsk-studio.github.io/404/

When you have access, follow the links in the README table to find the
current pages. Review the collection, then study the source and behavior
of the two examples most relevant to my idea. Look at how the digits read
at rest, how input changes the scene and how the scene settles afterward.

For example, Acid makes the digits tangible by letting you lift and drop
them into liquid. Prism turns the numerals into optical elements you can
aim light through. Find an equally specific relationship between my theme,
the number 404 and a visitor's action. Invent your own scene, assets and
code. If the references are unavailable, proceed from my brief and say
what you could not inspect.

3. Give the scene one clear rule

Before coding, describe the opening frame, the main action and its visible
consequence in three short sentences. Continue directly to implementation
unless a decision genuinely needs my input.

- Make 404 legible immediately. Build the digits into the world through
  their shape, material, negative space or behavior. Choose a viewpoint,
  silhouette, palette, light source and typography that support my idea.
- Design the still frame first. It should read as a finished composition
  even before the visitor moves. Use depth, shadows, reflections or texture
  only where they help explain the form or material.
- Give the visitor one discoverable action. Show an immediate response,
  a consequence in the surrounding scene and a graceful return to rest.
  For example, dragging a digit carved from ice might tilt it, send a
  ripple across its reflection and leave it bobbing as it settles.
  Adapt the principle to my idea. Do not default to the ice example.
- Make the response follow the visitor's input in real time. A slow drag,
  a quick swipe and a release should produce visibly different results
  where appropriate. Do not substitute a prerecorded animation for input.
- For physics, give objects coherent mass, constraints and collisions.
  Use elapsed time, bounded simulation steps and damping. Handle release
  outside the scene, interrupted touches and rapid repeated input.
- Keep the composition focused. Omit decorative controls, debug panels,
  unrelated particles and long explanations. Use a short hint only if
  the interaction would otherwise be hard to discover.

4. Make it useful as an error page

- Put a readable 404, a short page-not-found message and a real Back to
  Home link in semantic HTML. Use my home URL or a single editable href
  defaulting to /. Keep the link visible, keyboard accessible and usable
  from the first frame, even if scripts fail or graphics are unavailable.
- Fit portrait, landscape and narrow screens. Reframe the scene on resize
  so the digits and navigation stay visible. Support touch, mouse and
  keyboard. Never require hover, sound, a game or a completed animation
  to leave the page. Keep visible focus and strong text contrast.
- Respect prefers-reduced-motion with a composed still or gentle response.
  Provide a useful fallback for unavailable WebGL or a lost context.
- Use the simplest technique that delivers the intended effect, whether
  CSS, SVG, Canvas or WebGL. Inline the styles, scripts and every required
  resource, including fonts, textures, models, shaders and fallback images.
  The finished file must run without a server, CDN, asset folder or build
  step unless I explicitly request a different setup.
- Pause rendering when hidden, reset timing on resume and cap pixel
  density. Reduce expensive effects first on slow devices. Preserve the
  legibility of the digits and responsiveness of the main action.

5. Test, refine and deliver

If you have browser tools, test the exact file you will deliver.

- Copy only 404.html into an empty folder. Disable networking, open the
  file directly in a fresh browser session and confirm that the scene and
  controls work without fetching any other files.
- Inspect the first frame, peak interaction and recovery at 360 × 800,
  844 × 390 and 1440 × 900. Repeat the action before the scene settles.
  Look for clipped effects, leftover outlines, sudden background changes
  and jumps in lighting or reflections when the pointer leaves.
- Test touch cancellation, keyboard focus, resize, reduced motion and
  disabled JavaScript. Serve the page at a nested missing URL and verify
  that the home link still reaches its intended destination.
- Check console errors and frame pacing. Fix issues, then repeat the
  affected tests on the final file.

Review the result against my original idea. If swapping the background
and colors would make it fit any theme, strengthen the connection between
the digits, material and interaction before delivering it.

Provide the complete 404.html as a file or a single complete code block.
Briefly explain the interaction, where to change the home URL and which
checks actually ran. Flag untested behavior and never invent measurements.
Leave the reference repository untouched. Do not publish anything unless
I specifically ask.
```
