# TrackLab 0.6.9 beta: user guide

AI-assisted tracking inside Nuke, running on your Mac's own GPU. Nothing is sent over the internet.

- 2D tracking: a TrackLab tab on Nuke's own Tracker (Tracker4) fills its tracks using CoTracker3, a neural point tracker. It is strongest where Nuke's tracker struggles: occlusion, motion blur and points that leave the frame for a while.
- Camera solve: a CameraSolve node solves the camera of a moving shot and makes ordinary Nuke nodes from it: a Camera, a point cloud, the lens distortion as an undistort and redistort pair, and a scene to render through.
- After a solve, the CameraTracker way: see the solved points over the plate, select an area of ground to set the ground, select a wall or roof to place a card on it, set the origin and the scale, and see it all rendered over the plate straight away.
- Make splat: after a solve, one button trains a Gaussian splat of the shot (about a minute) and shows it in Nuke 17's 3D Viewer and through the solved camera, to line cards and geometry up against.
- Surface tracking: draw a roto around a surface on one frame and press Track; whatever you paint or place on that frame sticks to the surface on every frame. Flat surfaces (a wall, a screen, a sign) give a CornerPin; surfaces that bend (a face, skin, cloth) give an STMap per frame. Works in Nuke 17 and 14.1.

## Requirements
- A Mac with Apple Silicon (M1 or later), macOS 14 or later
- Nuke 17 (2D tracking and surface tracking also work in Nuke 14.1; the camera solve is made for Nuke 17, and Make splat needs it)
- About 4 GB of disk space, plus room for a temporary frame cache while a job runs (a few GB for an HD shot, up to about 15 GB for a long 4K one)
- Memory: 16 GB is enough for 2D tracking; surface tracking needs about 14 GB free for HD and 17 to 19 GB for 4K (more for longer shots), and the camera solve about 18 GB (20 GB for shots over 250 frames), so a Mac with 32 GB or more. TrackLab checks before it starts and tells you if there is not enough.

## Where it goes
Everything is in your own Library folder, `~/Library/Application Support/TrackLab`: the engine and its Python, the models and the Nuke plugin. One marked block in `~/.nuke/init.py` tells Nuke where to find it; the rest of that file is left as it is.

## Cache folder

While a job runs, TrackLab keeps its temporary files (the exported frames, the frame store and the logs, several GB for a long shot) in a cache folder, and deletes them when Nuke quits. By default that is a TrackLab folder inside the disk cache set in Nuke's Preferences (Performance > Caching > disk cache), so if you have pointed Nuke's cache at a fast drive, TrackLab follows it; if that is left at Nuke's own default, it is `~/Library/Caches/TrackLab`. To use another folder for one node, set Cache folder under Advanced on its TrackLab tab (it is saved with the script; leave it empty for the default). To set one for everyone, add a line like `nuke.knobDefault("TrackLab.tl_cache", "/Volumes/Fast/TrackLab")` to init.py or menu.py. Finished results (tracks, solves, point clouds, surface files and splats) are not cache and stay where they are.

## 2D tracking
1. Start Nuke. There is a TrackLab menu in the menu bar.
2. Select your Read node and choose TrackLab > New tracker. (Every new Tracker also gets the TrackLab tab.)
3. Open the Tracker's panel, go to a frame where your features are clear and add tracks with the Tracker's own "add track" button. Place each point on a feature you want to follow.
4. On the TrackLab tab, press Track. The status line shows progress, and Cancel stops the job without changing anything. The first job takes a little longer while the engine starts.
5. When it finishes, every frame has a key. Problem frames are listed in the status; "Go to next problem" steps through them. To fix one, drag the point to the right place and press Track again.
6. Use the Tracker's own Export (for example CornerPin2D) as usual.

## Camera solve
1. Save your Nuke script first, so the point cloud file is kept beside it.
2. Select your Read node and choose TrackLab > New camera solve. A CameraSolve node appears under it; its TrackLab tab has the buttons.
3. If people, cars or anything else moves through the shot, roto it and connect the roto to the CameraSolve's Mask input (white is ignored). If you know the lens's focal length, set Focal to Known under Advanced and type it in.
4. Press Solve. The status line shows each stage with the time left, and Nuke stays usable while it runs. A 200-frame HD shot takes about 7 minutes; 600 frames of 4K about 25. Cancel stops it and changes nothing.
5. When it finishes, the new nodes appear beside the CameraSolve and the Viewer switches to CameraSolve1_Comp: the scene rendered through the solved camera, with the lens put back on, over your original plate. The status gives a verdict: Good, Check or Bad, with the error in pixels. A Bad verdict says what to try (for example a cut in the shot, or moving people to mask).
6. Press Show points: the Viewer shows the solved points as yellow dots over the plate (and a cyan ground grid once the scene has a ground). If the dots stay on their features as you scrub, the camera is right. Go to worst frame jumps to the frame with the largest error.
7. Change a setting under Advanced and press Solve again: as long as the plate and frame range have not changed, the earlier work is reused and it takes about a minute.
8. Which way is up: when the solve finds a ground plane among its points it puts it at y = 0. When it cannot (a camera that hardly moves, like a drone hovering), it levels the scene from the upright lines in the plate (building edges, posts) and puts y = 0 at the ground below the camera. Set ground (below) makes it exact.

## The scene (after a solve)
Everything here uses the Pick on the current frame. With the CameraSolve's panel open, in the Viewer (best in Show points):
- Cmd+click a point (Ctrl+click on Linux and Windows): the Pick moves there.
- Cmd+Shift+drag an area: the Pick moves to its middle and the area is kept for the next button. These are Nuke's own colour-sampler gestures. A click clears the area.
- The Pick always means a pixel of the original plate, whichever of TrackLab's views you clicked in.
Buttons on the TrackLab tab:

- Set ground: select an area of ground (paving, a road, a floor) and press it. A plane is fitted to the AI depth over the whole area (and to the solved points, on a shot with enough camera movement), checked against the plate's upright lines, and the whole scene (camera, points, cards, splat) turns so the ground is flat at y = 0 with the origin at the pick. The status says in one line how level it is, and Show points draws the ground grid on the plate so you can see it lie on the ground. Undo puts it back.
- Add to ground: the same, but the new area is averaged in with the areas of the last Set ground. Use it on a large or uneven ground.
- Place card: select an area of a surface (a wall, a roof, the ground) and press it. A card the size of the area appears on that surface, facing out of it, as level and upright as the surface allows, in the node's scene and in CameraSolve1_Comp. A click instead of an area gives a card a fifth of the frame wide. The first card or ground of a shot takes about 20 seconds; later ones a second or two.
- Set origin: Cmd+click a point and press it: that point becomes the origin (the rotation and scale stay).
- Set scale: Cmd+click one point, then another, type their real distance in "distance" and press it.
- Create scene: makes (or mends) the render over the plate and shows it: CameraSolve1_Render (the scene through the camera, over black), CameraSolve1_Redistort (the plate's lens on the render) and CameraSolve1_Comp (that over the original plate). It is made by itself after every solve. The lens goes on the CG only, never on the plate, so nothing is softened and no black edges appear.
- Add axis: select an area of a surface (or Cmd+click it) and press it: an Axis appears on that surface with its Y pointing out of it. Connect geometry to it to stand it there. It moves with the scene when you set the ground, origin or scale.
- View 3D: the Viewer's 3D view of the scene, looking through the solved camera. Press Tab in the Viewer to go back to 2D.
- Point size: how big the points draw in the 3D Viewer and in Show points.
- Advanced > World: the translate, rotate and uniform scale Set ground, Set origin and Set scale fill in, to fine-tune by hand. Right-click > Set to default puts back the solve's own world.
**Texturing a card:** every card is drawn with a see-through orange grid (CameraSolve1_CardGrid), so you can see it stick in CameraSolve1_Comp as you scrub. In Nuke 17's 3D system the grid reaches the card through CameraSolve1_Card1_Material (a GeoBindMaterial); connect your own image to that node's second input to put it on the card instead. Under Advanced > 3D system: Classic the cards are Card2 nodes and the image goes into the card's own input.
**Classic 3D** (Advanced > 3D system: Classic): the camera is a Camera3 and the cards are Card2 nodes in CameraSolve1_CardScene; CameraSolve1_Render is a classic ScanlineRender of the cards (the points stay in the New 3D scene), and the rest is the same.
If the status says no surface was found (the sky), select a surface, or try another frame.

## Surface tracking
1. Save your Nuke script first, so the tracking files are kept beside it (an unsaved script writes them to `~/Library/Application Support/TrackLab/surfaces` and says so).
2. Go to a frame where the surface is clear and unblocked: this is the reference frame. Select your Read node and choose TrackLab > New surface. A TrackLab Surface node appears under it.
3. Draw an ordinary Roto around the surface on that frame and connect it to the node's TrackShape input. Only the roto's shape on the reference frame is used. A Roto set to another format than the plate is lined up the way Nuke lines up any two images, pixel for pixel from the bottom-left corner, and the status says so; if it was drawn for another size, put a Reformat to the plate's format after it.
4. Press Track. The status line shows each stage with the time left; Cancel stops it and changes nothing. A 120-frame HD shot takes about a minute (flat) to two (soft); 600 frames of 4K about 13 minutes.
5. When it finishes, a grid is stuck on the surface, and the status says what it found and how well it held, for example "Flat (within 0.02 px of a plane). Good: locked on 119 of 119 frames" or "Soft (bends up to 3.5 px from flat). Check: ...". Auto decides flat or soft by itself; Advanced > Surface forces either, and switching tracks nothing again. A rigid object that is not one plane (a case or a device front with knobs) comes back Soft on Auto; the status then suggests trying Flat, which may track it better. (0.6.5) A Soft result is also measured for wobble, paint on it kinking or changing shape from frame to frame; where it does, the status says Check and names the frames: for a rigid object, set Advanced > Surface to Flat and press Track.
6. Stick something on: press Make paint setup and paint on the reference frame with the Brush (the paint follows the surface; its strokes last all frames), or connect your own image, lined up on the reference frame, to the node's Patch input. Output chooses Patch over plate, Patch only (premultiplied, for your own Merge), Grid check, or STMap inverse (stabilised) to warp the plate back to the reference frame so the tracked surface holds still (inverse STMap on soft surfaces, inverted CornerPin on flat).
7. Things that cross in front of the surface (a hand, an arm, hair): connect a matte of them to the node's Matte input (any alpha: a Matte Hatter matte, a key, a roto). Whatever it covers is kept out of the track and the patch sits behind it. With nothing in Matte the patch is drawn over whatever crosses; the status names the frames where the tracker saw something cross, for example "something crosses the surface on frames 20-125: connect a matte of it to Matte so the patch sits behind it". (TrackLab 0.6.0 made its own rough cover matte; 0.6.1 leaves matting to the matting tools. A 0.6.0 script opens as is: its Holdout connection becomes the Matte, and its old Matte settings are dropped.)
8. Problems: the status lists problem frames with what to try, and Go to next problem steps through them. A flat surface can be corrected by dragging its corner handles on a bad frame and pressing Track; on any surface, go to the last good frame and press Re-track from this frame. Only the frames from there on are tracked again.
9. Ordinary nodes, if you prefer them, as a round trip (0.6.7): Create CornerPin (flat) and Create STMap setup (soft) build, beside the node and top to bottom, the plate stabilised (an inverted CornerPin, or inverse STMap files) so the surface holds still as on the export reference frame, a Dot labelled WORK HERE, the motion put back, a cut to the surface, and a Merge over the plate. Paint, merge a logo or clean up after WORK HERE and it lands on the moving surface; with nothing after WORK HERE the plate comes back unchanged apart from filtering. (0.6.9) The patch edge is clean and antialiased: after WORK HERE an EdgeExtend carries the colour on past the surface's edge, so the edge never picks up black, and one Blur labelled EDGE SOFTNESS (Surface1_STMapEdge1 or Surface1_CornerPinEdge1, 2 px) softens the cut. Raise its size for a softer patch edge, lower it for a tighter one; there is real colour under the edge either way. Every press makes a new, numbered set (Surface1_CornerPin1, Surface1_CornerPin2, ...), so you can make as many as you like. The export reference frame (with its own Set to current frame, above the two buttons) chooses the frame each new set holds still: any tracked frame, with no need to track again. Each set keeps its frame (its label says "ref 120") and its own keys or STMap files: changing the frame, pressing again, tracking again or Recreate files never changes a set already made. A soft set on another frame takes a few seconds to write its files. The flat cut follows the Matte input live; the soft cut is the Matte as it was at Track. Sets made by an earlier version (no number) are left as they are. One press is one undo. Make paint setup also makes a new numbered set each press and connects it to Patch (what was on Patch stays in the script). The node is made of stock Nuke nodes inside, so the script renders without TrackLab, as long as its TrackLab folder of map files travels with it. Recreate files writes the node's own files again from the tracking data if they go missing.
**Weak cases**, flagged rather than solved: reflective screens (roto the whole device, its bezel and outer edge included, and expect 1 to 2 pixels of slide) and heavy motion blur on bending surfaces.

## Make splat (after a solve)
1. Press Make splat on the CameraSolve's TrackLab tab. It takes about a minute for an HD shot; Cancel stops it and changes nothing.
2. Two nodes appear: CameraSolve1_Splat, the splat, already in the node's scene with the camera, points and cards, and CameraSolve1_SplatRender, which renders it through the solved camera. View the scene in the 3D Viewer to line cards and geometry up against the plate, or view the SplatRender to compare it with the plate. The splat holds the plate's colours as your script has them (any colour setup, ACES included), highlights above 1.0 too.
3. Whatever is white in the Mask input is left out of the splat: moving people become holes instead of smears. On a camera that hardly moves, nothing shows what is behind a person, so the hole is everywhere they stood during the shot.
4. The splat is a quick reference, not a final render. It is only reliable near the shot's own camera path, and a shot where the camera barely moves (or only pans) has little real depth in it. The splat file (.ply) is saved beside your script in its TrackLab folder; press Make splat again after a new solve.

## Updating
Run the newer TrackLab installer. It replaces the old version and keeps your Nuke setup.

## Uninstalling
Quit Nuke, then double-click "Uninstall TrackLab.command" in `~/Library/Application Support/TrackLab` (in Finder, use Go > Go to Folder and paste that path). It removes the TrackLab block from `~/.nuke/init.py`, so the file is back to how it was, and deletes the TrackLab folder and its cache. Surface tracking files of scripts you never saved (in the folder's surfaces subfolder) are kept; delete them yourself if you do not need them. If macOS will not open the file, Control-click it and choose Open.
