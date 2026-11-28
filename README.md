# Paper Day

A cozy browser game where you play as a man's mind folded into paper.

**[Play the demo](https://tejash-raj.github.io/Paper-Day/)** · **[Read the UX case study](YOUR-BEHANCE-LINK)**

![Paper Day cover](thumbnail.png)

## The story

Arjun has a career-making meeting at noon and a date at eight. He wakes up as a sheet of paper. His body is awake too, with nobody inside.

You can't walk, so you fold into a paper plane and let the Body throw you. Touch the right object and its muscle memory does the task. As the day goes on, the Body gets tired and every throw gets weaker.

## What's in this demo

- **Bedroom, 7:00 AM:** stop the alarm, open the curtains, lead the Body to the bathroom.
- **Bathroom, 7:20 AM:** fly through the shower, fold into a boat, fill the tub without letting it overflow.
- **3 memory gems** to find in each room.

The full design covers 13 rooms across one day. The case study has all 13 screens.

## How to play

| Action | Touch | Keyboard |
| --- | --- | --- |
| Aim and throw | Drag back from the plane, then let go | Arrow keys to aim, Space to throw |
| Lift the nose | Hold anywhere | Hold Space or Up |
| Paddle the boat | Tap the left or right side | Left and Right arrows |

Play in landscape on a phone for the best view.

## Design highlights

- **Tiredness weakens the throw, never the steering**, so the game stays fair.
- **The paper is the interface:** it flutters when slow and darkens when wet.
- **Hints with almost no text:** an animated finger shows how to throw, and the screen halves glow to show boat controls.
- **Assist mode:** after 3 misses on a task, the target grows and the aim guide gets longer.
- **Playtest log:** the end screen records time to the first successful throw, retries per task and taps instead of drags, to support user testing.

## Tech

One self-contained `index.html` file: plain JavaScript and HTML5 Canvas, with no libraries and no build step. Open it in any modern browser.

## Credits

Concept, story, UX and UI design by Tejash Raj, IIT Guwahati (IITG). The code prototype was built with help from Claude (AI).
