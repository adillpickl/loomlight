# Loomlight

A 3D studio for exploring light through printed textile panels. Download **index.html** and open it in a modern browser. The studio runs offline in one file. Enable WebGL 2 for the full preview. A simpler canvas view is available without WebGL.

![Flute shade in Loomlight](preview.png)

## Explore

- Drag horizontally to orbit or vertically to look into the lamp. Dragging pauses automatic rotation. Use **Orbit** to restart it. The studio respects reduced-motion preferences.
- Scroll, pinch or use the zoom buttons for a closer look. Select the zoom percentage to center the camera again.
- Choose a form and adjust its geometry. **Generate** switches form and varies the parameters. **Classic tiles** opens Ripple, Facet, Reed and Petal from the first version.
- Move the light up or down, adjust its brightness and temperature, or switch it off to inspect the surfaces. **Flat pattern** unfolds the geometry into a panel layout.
- Save a PNG of either view. Export settings as JSON to restore your design and camera with **Load**. Earlier settings files load as classic tiles.

## Four form studies

![Flute, Shard, Fold and Bloom in order](forms.jpg)

| Form | Printed relief | Assembly concept |
| --- | --- | --- |
| Flute | Continuous parallel fins with undulating height | A gently twisted cylindrical wrap |
| Shard | Tapered, irregular Voronoi cells | A rounded lantern with light between the raised faces |
| Fold | Paired triangular plates | Alternating raised and recessed corners on a spiral |
| Bloom | Petal-shaped plates with sloped tops | A lobed shade with narrow rims |

## Fabrication

Start with the **sample STL**. It includes whole pieces inside the central 100 × 90 mm window, or 90 mm sections of the long fins. The **full STL** contains the relief for a 480 × 180 mm sheet. **SVG** exports the footprints only. Import in millimeters, keep the pieces in their original positions and split the full layout if needed for your print bed.

Check minimum feature size, overhangs and gaps in your slicer. With 0.2 mm layers, test a pause after layer three to secure thin open mesh across the print. Keep fasteners outside the motion envelope. Confirm nozzle clearance and check that the plastic bonds through the mesh. Test adhesion, folding and light transmission before scaling up.

The assembled shape is a concept. Twist, curvature and folds may require stretch, seams, a support frame or further pattern adjustments. The studio approximates transmitted light and projected shadows. It does not simulate fabric mechanics, optical output or heat. Lamp hardware, seam allowances and supports are excluded. Use a low-heat LED with adequate clearance and test operating temperatures. These designs have not been physically validated.

## Background

Inspired by [Sonakshi Pandey’s Tactile Continuum](https://sonakshipandey.studio/2026/09/09/tactile-continuum-design-beyond-the-visual/). See also [Billie Ruben’s fabric printing guide](https://www.billieruben.info/post/guide-3d-printing-onto-fabric).
