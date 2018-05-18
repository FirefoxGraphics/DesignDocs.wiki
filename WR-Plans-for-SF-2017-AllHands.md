Big things to solve before/at SF 2017 All Hands:
1. ~~(gw) cpu optimizations made possible by the gpu resource cache~~
1. ~~(kvark?) optimizations to allocated clip mask area / gpu time~~
1. ~~(kvark) removing layer combined clip rect~~
1. ~~(all?) discussion - how can we move more pixels to the opaque pass - make a list~~
1. ~~(gw?, mrobinson) blur filter for stacking contexts~~
1. ~~(gw?) automated performance regression testing: prototype, discuss, add memory usage tracking~~
1. ~~(mrobinson+all?) a post-mortem of the clip-scroll tree, and how we represent items, primitive runs, packed layers etc~~
1. ~~(all?) how can we make sure that no page makes the render backend get stuck for more than 16ms~~
1. ~~(all) figure out proper coordinate spaces (reference frame anyone?)~~
1. ~~(gw) Display list format changes (flat + index buffer?).~~
1. ~~(gw) Glyph cache optimizations (maybe)~~
1. ~~(kvark, jrmuizel, kats, nical) fast-path for APZ~~
1. ~~(jrmuizel, nical) what's left to do with blob images~~
1. ~~(kvark, gw) when baking stacking contexts, don't include the origin space~~
1. ~~current progress recap~~

Features that would be great to demo on All Hands:
* preserve3d
* blur filter
* APZ

Action items:
* (mrobinson) remove `SC::local_bounds`
* (kvark) compute tighter preserve-3d bounds
    * excluding the children preserve-3d contexts
    * use `ClipScrollGroup::local_combined_viewport_rect` instead of `SC::local_bounds`
* (?) spaces!
    * remove LayoutPoint
    * add ReferenceFrame space
    * keep and re-evaluate the use of ScrollLayer space
    * option? LayerPoint -> ClipScrollPoint
* Separating out properties of Clips, ScrollFrames, and ReferenceFrames
    * move `local_viewport_rect`  -> `ScrollFrame::scroll_rect`
    * content_size -> ScrollFrame
* Invalidation
    * return the list of bounding boxes of animated properties
* Blurring abstract content in stacking contexts
    * (gw/kvark) fairly trivial - have render task support for text-shadow, re-use this
* Packed layers
    * only generate per (SC, clip_id, scroll_id) as opposed to each clip/scroll
    * option? only generate per RF, pass an offset in addition per layer (to be done in VS)
        * works well with the needs of preserve-3d generated polygons
* Display lists
    * would be great to have quick access to bounding boxes for layer culling
    * then access the rest of the heavy item-specific data in a separate AuxList, only for visible items
        * this is more important to Servo than to FF at the moment
        * we could send (Tag, ItemRange, BoundingBox) per display item
* More opaque pass
    * filter clip instances in the local space in addition to screen space
    * option? tile big primitives for early tile discards in the vertex shader for opaque pass, if it detects that the tile is not fully opaque
        * option? construct the mipmap chain of the final image mask and sample it in order to get a conservative answer
    * improve the optimization we do for rectangles during the display list building
        * option? generate more opaque rectangles to cover more space
        * use it for images and gradients (note: ensure we know if the image is opaque in advance)
        * figure out if there is only one *effective* clip as opposed to just given clip
* Clip-Scroll tree edge cases
    * situation: contained block -> scroll frame -> clip node -> item with position=fixed
    * current: item gets clipped by the scroll frame and clip node
    * expected: item gets only clipped by the clip node
    * option-1: mark the clip nodes and items that are position=fixed
    * option-2: branch out the tree when encountering a position=fixed, copying out only the clip nodes (skipping scroll nodes) up until the nearest reference frame
    * might need to create artificial ref frame nodes for the containing blocks (e.g. when it's made by a stacking context with filter on it)
* Automated testing
    * Glenn is WIP of finding a machine that would run our builds and records stats of perf/memory
* Glyph optimizations
    * Work with all sub-pixel offsets at once, choices:
        * render all of them
        * allocate all together, render as needed
    * Do less hashing for the GlyphKey
        * reduce the key size
        * have fixed offsets for 0-256 chuAPZ-2:
* make more stages independent of resource cache (culling, scene building)
* make RB do an event loop executing different stages separately (as opposed to the whole pipeline in a single call)
* allow for multiple scenes in flight
* (some way of enforcing that a group of external blobs is ready at once)
* option? move ImageReq into the Culling phase
* option? UI in a separate document
* option? delay threshold between ImageReq and Batching
* option? totally inconsistent render - show stuff as it goes


Removing clips from items
* Plan to remove them from the per-item API.
* We still want to be able to add 'extra_clips' per item internally (e.g. box-shadow).
* Perhaps in Servo we should schedule some work to provide 'viewports' to match closer to what Gecko does currently.

Current progress recap
* new things:
    * new Wiki pages
    * clip-scroll tree
    * GPU resource cache
    * bincode serialization
    * preserve-3d
    * rich border/gradient rendering
    * tiling
    * reference testing
* improved:
    * clipping
    * rasterization
    * threading
    * text rendering
    * debugging/profiling
    * snapping