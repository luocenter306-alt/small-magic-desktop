# Small Magic Desktop

[中文说明](../README.md) · [Mouse and keyboard only](https://luocenter306-alt.github.io/small-magic-desktop/?cleave&allspells&fire) · [Low graphics](https://luocenter306-alt.github.io/small-magic-desktop/?cleave&hands&fire&quality=low)

[Play with webcam gestures](https://luocenter306-alt.github.io/small-magic-desktop/)

Allow camera access. Face an open palm toward the camera to charge, then close your fist to release. Use 1 for fire, 5 for explosion, or 9 for pinch-and-draw Cleave. Right-drag to aim. C toggles camera preview.

Press B or click 法术书 to choose from 21 sandbox spells. The wheel cycles through all spells. Keys 1–9 keep their original assignments and 0 summons the Colossus. Hold the left mouse button or show an open palm to charge. Release the button or close your fist to cast. Move the palm while charging Ward, Constellation or Earth to place marks. R resets the scene.

The eleven additional spells are independent desktop adaptations using the existing MIT physics and rendering code. No newer Patch game code or assets are bundled. Tracking uses the aimed tree or point in this solo sandbox. Doom rebuilds the scene after the vortex. The Colossus uses a procedural figure when the optional wizard model is unavailable.

For local play, serve the extracted release with Python 3 using **python -m http.server 5550 --bind 127.0.0.1** and open http://127.0.0.1:5550/.

Adapted from jerex763 Small Magic Cleave. See the [license](../LICENSE.txt) and [asset notes](../LICENCE-NOTES.md).

## Movement and Zeus’s Spear

Use WASD to move and Space to jump. Tap Shift to dash on the ground or in the air. Hold Shift to sprint. Shift + Space boosts upward. Press P to pause, H to toggle hints and M to mute.

Choose 宙斯之矛 in the spellbook. Hold the mouse button or show an open palm to rise and hover about nine metres above takeoff on level ground. Move, turn and aim while holding. The cyan reticle shows the target. Release the button or close your fist to throw immediately and descend. Selecting another spell cancels the charge.

![Zeus’s Spear rising, aiming, flying and striking](smite-storm.jpg)

## Webcam view and Cleave

Move your palm inside the dashed centre box to position the hand without turning.
Moving outward near an edge turns the view, with more response on faster sweeps.
Stopping or releasing eases the view to rest. Bringing the hand back leaves
the view facing its new direction. Pinching to draw Cleave stops steering
immediately to keep the stroke steady. G toggles steering. Neither G nor C turns the webcam off. [ and ] adjust sensitivity.
Right-drag remains available. C hides the preview.

Use the upper-right full-screen button or Alt + Enter to toggle full screen.
In the desktop gesture game, full screen requests pointer lock. Move the
mouse to look around. Press Tab to free the cursor for the toolbar and Tab
again to resume looking. If the browser asks for a click, click the scene.
The gold crosshair marks the centre of the view. If pointer lock is denied,
moving the mouse still turns the view and the system arrow stays hidden.
Movement then stops at the window boundary. Press Tab to reposition the
pointer and Tab again to aim. In this mode a mouse Cleave starts at the
crosshair. Opening a menu frees the cursor. In windowed play the cursor
hides after 0.8 seconds of inactivity. Tab also enables aiming there.

Tracking targets 30 distinct camera frames per second by default. Actual
cadence depends on the camera and processing speed. When recognition is
busy, only the newest waiting frame is retained. The wrist and light move
between samples at the rendering rate, responding faster to broad sweeps.
During a pinch, reliable palm motion can continue even if the fingertips
are briefly ambiguous. Opening confirmation keeps the cut endpoint steady.

The preview is a selfie. The game shows your hand from your own eyes. Face
your palm toward the webcam to see the back of your hand in the game. Turn
your palm toward yourself to see it in the game. Left and right movement
matches the preview. Reaching toward the webcam extends your arm forward.
The game requests camera access after the title fades. The mirrored preview
appears on the upper left during play. Pausing, opening the spellbook or
leaving the tab hides it and suspends tracking. Returning respects your C
preference. Clean, shot, recording and capture views omit the preview.
Hand selection is automatic. To switch hands between gestures, briefly
move your hand out of view before presenting the other one. Press K or
use the preview gear for optional manual selection and palm calibration.
In automatic mode, calibrate with your left palm facing the camera for
half a second. The browser remembers camera orientation and starts each
session with automatic hand selection.

The hand rises from below the frame over 0.34 seconds. Outside a pinched stroke, when tracking is lost it lowers over 0.28 seconds in its last pose. A release finishes its half-second hold first. The last linen wrap carries a subtle “Prome 二创” print at full reach.

When the hand appears, the staff draws back toward the player and moves outward, to the right for a left-hand cast and to the left for a right-hand cast. The staff holds its position through small reversals. It yields when the fingers get close and eases back after half a second of sustained clearance. Its resting crystal position still sets the reach of Cleave, so the movement cannot pull the stroke off course.

The wrist follows mirrored tilt in both directions. During Cleave the game adjusts the wrist to match the projected finger angle along the sweep.

At rest the sleeve enters near the bottom corner. As the wrist moves,
the exit shifts partway with it to approximate a shoulder below the frame.
The hand slows near full extension. Apparent palm size estimates forward
reach, including during Cleave. A single webcam cannot measure absolute
distance or directly track the elbow.

During a charge the game keeps the back
of your hand visible through fist release. You can move, tilt and reach while
charging. Moving down alone keeps the charge. Turn your palm freely outside
this gesture.

For ordinary spells, the browser compares successive camera patches and
uses the visible hand outline to distinguish spread fingers from a fist.
MediaPipe supplies joint locations and depth on each sample and resolves
ambiguous images. Calibration and Cleave use the original landmark timing.
Camera images are processed locally.

All five fingers are articulated from the camera landmarks. You can curl or
extend one finger, spread at the knuckles, oppose the thumb and keep the same
finger pose while turning the palm over. The intermediate finger joints bend
as hinges, and the forearm shares the turn. The elbow position is estimated.
Keep the entire hand and wrist in view for best results.

During Cleave the sleeve follows the light along the measured sweep path.
A pinch starts at the current light, wherever the hand is. The stroke
follows relative palm movement and its start stays on the same screen
point during focus zoom. The sleeve shifts progressively as you sweep. The raised middle finger moves from about 31 degrees
off vertical toward 15 degrees, then opens upright on release. The right hand mirrors this path. Vertical aim remains
under player control and the staff crystal limits horizontal reach.
Raise the index finger to aim and slow time. Pinch thumb and index to
start at the light on your hand, or go straight to the pinch. The rig
guides the fingers into a ring with the remaining three fingers raised.
Move the light to draw, then
separate thumb and index. Release requires a consistent gap in the camera
projection and joint estimate across at least three distinct video frames
spanning 65 ms. After interrupted tracking the game waits for at least four
frames spanning 100 ms. Missing frames alone never complete a stroke. The cut ends at the last
pinched point. Holding still, making a fist or losing tracking cannot release
a cut. During tracking loss the hand and light stay in place indefinitely. Resume with the same pinch, open to finish, or switch spells to cancel. After release the entire hand
holds its final pose for half a second, open for Cleave and clenched for
ordinary spells.
