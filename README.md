# Loomlight

A browser studio for exploring light through 3D-printed tiles on textile mesh. Download index.html and open it in a modern browser. Everything runs locally with no dependencies.

![Ripple shade in the studio](preview.png)

## Explore

Drag to rotate the table lamp. Choose Ripple, Facet, Reed or Petal and adjust the geometry, brightness and color temperature. Generate randomizes the geometry and preserves the light. Switch to Flat pattern to inspect the print layout. Save an image or export the settings as JSON and use Load to revisit a study.

## Test a swatch

The STL contains complete tiles within a central 100 × 90 mm window, extruded to 1.2 mm. Import in millimeters and preserve the relative placement of all pieces. Inspect gaps in your slicer. With six equal 0.2 mm layers, try pausing after layer three to secure thin open mesh across the tiles. Keep all fasteners outside the motion envelope. Confirm that the nozzle clears the mesh and that plastic can bond through its openings. Test adhesion, folding and light transmission.

The SVG is a 480 × 180 mm flat layout. Verify scale and split into sections for smaller beds. Nominal gap describes the unwarped cell spacing. Shear and compression change local clearance. Wave and twist deform the pattern, while the preview wraps it around an illustrative rippled surface. It does not simulate fabric mechanics, optical output or thermal performance. Allow for supports, seam and hardware separately. Use a low-heat LED with adequate clearance and test operating temperatures before use.

## Background

Inspired by [Sonakshi Pandey’s Tactile Continuum](https://sonakshipandey.studio/2026/09/09/tactile-continuum-design-beyond-the-visual/). See also [Billie Ruben’s fabric printing guide](https://www.billieruben.info/post/guide-3d-printing-onto-fabric). These are original experimental patterns. The dimensions and print suggestions have not been physically validated.
