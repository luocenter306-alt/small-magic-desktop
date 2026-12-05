# The hand (Florence's cut, ?hands)

`right.glb`: the "generic-hand" right hand of the WebXR Input Profiles assets, version 1.0.20
(npm `@webxr-input-profiles/assets`, https://github.com/immersive-web/webxr-input-profiles), the same model
three.js's XRHandMeshModel loads. MIT licence, copyright (c) 2019 Amazon: see `LICENSE-MIT.txt`.
Unchanged; src/hand3d.js poses its 25 joints from MediaPipe's 21 landmarks and gives it its own look.

The desktop game uses `caster.glb`, derived from this MIT mesh by
`tools/sculpt-hand.py` in Blender 5.3. It retains the original bind skeleton,
with a subdivided skin surface, sculpted palm pads and creases, dorsal tendons,
and short curved nail plates. Each nail moves rigidly with the distal bone.
Skin weights concentrate bending around the joints. The desktop hand material
uses dual quaternion skinning to retain knuckle thickness when the fingers curl.
Run `node tools/check-finger-skinning.mjs` with a local Chromium browser to
check the deformed mesh. The sleeve and spell lighting are built separately.
