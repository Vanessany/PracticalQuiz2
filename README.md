# PracticalQuiz2 – A-Frame Dining Room Scene

## What Was Fixed
- Cups were previously clipping through the table surface due to wrong Y coordinates.
- All items now use a precise base calculation:
  - Tabletop surface Y = 0.85 + 0.05 = 0.90
  - Table cloth top Y = 0.922
  - Each item placed at Y = 0.922 + (item_height / 2)

## Objects in Scene (No external models — primitives only)
- Table with 4 legs and apron rails + table cloth
- Chair × 2 (with seat, cushion, spindle backrest, 4 legs each)
- Milo Tin (green cylinder with label, lid, knob)
- Milk Tin (white/blue cylinder with label, lid, pull ring)
- Cup × 2 (tapered cylinder + torus handle + saucer + liquid surface)
- Flower vase with stems and petal rings
- Sugar bowl, salt & pepper shakers
- Painted back wall with framed art
- Window with glass pane and cross-bars
- Pendant ceiling light with emissive bulb
- Area rug with layered border
- Potted plant in corner

## Time Taken
Approximately 2 hours total including debugging and positioning fixes.

## Controls
- W/A/S/D — Move around
- Mouse drag — Look around
