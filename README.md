# GridBagWeightReceipt

[配布ZIPをダウンロード](./GridBagWeightReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A free, offline compatibility workbench for AWT GridBagLayout. Inspect actual weighted track sizes, fixed limited spans, preferred/minimum fallback, physical orientation and bounded rectangles after a proposed constraint change. Find the minimum permitted policy edits preserving explicitly chosen observations and export a replayable receipt verified on a real headless JVM.

## The practical problem

An equal number of cells does not imply equal column widths. In the included three-column, two-row example, single-cell requirements plus a two-cell span produce preferred widths [19,23,0]. Weights [1,2,0] and a 37-pixel horizontal surplus produce widths [31,47,0]; one pixel remains outside the grid. The minimum-size calculation has different track bases. Reducing only the height below the preferred height switches both axes to minimum sizing. The same first widget's physical x changes from 4 in LTR to 68 in RTL, while reported column widths and GridBagLayout.getLayoutOrigin remain the same. The physical RTL grid's leftover odd pixel may be on the opposite side.

A span can also reveal how overrides affect the track-size calculation: with minimum-width override 20 and weight override 4 on the first column, the tested JVM yields preferred widths [22,20,0], whereas applying those overrides only after an otherwise completed span distribution gives [20,23,0]. The latter is an explicit comparison baseline, not an assertion that a different implementation must use it. The observed ordering matters during layout policy migrations. Moving a constraint, hiding a widget, changing its requested size or mutating a copied constraint is not itself an explicit layout call; old bounds can remain until layout.

This tool is different from GridLayoutReceipt (equal-cell layout), BorderSlotReceipt (named border slots), GridPass (DBeaver column arrangement transfer), and generic GUI designers: focused weighted GridBagLayout tracks, limited span, rounding, orientation, actual per-stage bounds and a replayable minimum-change contract; no claim of global novelty or demand.

## Run

Tested on Linux, existing OpenJDK 21.0.13.1 (headless EDT), Python 3.12.16 standard library. No network, installation or third-party package.

    python3 grid_bag_weight.py plan examples/01-weighted-tracks-not-equal-cells.json --out receipt.json --export replay
    python3 grid_bag_weight.py check examples/01-weighted-tracks-not-equal-cells.json receipt.json
    python3 replay/replay.py replay/recipe.json --out-dir reproduced

Fresh output paths only. A successful plan exports the Java probe source, standalone Python replay, recipe, selected evidence, trace and canonical final observation bytes (not a screenshot or a serialized UI). An unsupported runtime or unknown model/native difference yields HOLD.

## Bounded fixture and contract format

Version 1 JSON. A fixture includes box [width,height] 0..100; padding [top,left,bottom,right] 0..6; rtl boolean; tracks [columns,rows], each a list of 1..3 [minimum size,weight] override pairs with min 0..40 and integer weight 0..4. Zero to five children, fixed insertion order. Each child has:
- metrics [preferredWidth,preferredHeight,minimumWidth,minimumHeight], all 0..40 and minimum <= preferred per axis.
- constraints [gridx,gridy,gridwidth,gridheight,weightx,weighty,fill,anchor,insetTop,insetLeft,insetBottom,insetRight,ipadx,ipady]. Explicit cell coordinates within tracks, positive spans 1..2. Weight 0..4 on single-cell axes; strictly zero on any spanned axis. Insets 0..6, internal padding 0..8. Overlapping display areas are allowed and only their geometry is observed, not painting/stacking.
- visible boolean.

At most four fixtures, eight policy steps, one to five distinct ordered choices per step. Each step has an old policy and choices, choice zero the proposed baseline.

Operation args:
- box [w,h], padding [t,l,b,r], orient [0 LTR / 1 RTL].
- visible [child,0/1], metrics [child,pw,ph,mw,mh], weight [child,wx,wy], cell [child,x,y,wspan,hspan], fill [child,mode], anchor [child,mode], insets [child,t,l,b,r], ipad [child,x,y].
- override [axis,track,min,weight], axis 0 column, 1 row; clone_weight [child,wx,wy] changes the actual copy returned by getConstraints without setting it back (observed no-op). layout [] invokes doLayout; noop [], reset [] reconstructs fixture and clears layout cache. Changes are not implicitly laid out.
- Fill IDs: 0 none, 1 horizontal, 2 vertical, 3 both. Anchor IDs: 0 center, 1 north, 2 northeast, 3 east, 4 southeast, 5 south, 6 southwest, 7 west, 8 northwest, 9 line start, 10 line end, 11 page start, 12 page end, 13 first-line start, 14 first-line end, 15 last-line start, 16 last-line end. These are tool IDs mapped to actual Java constants.
- Child/track out-of-range, span outside explicit tracks, or placing nonzero weight on spanned axis are explicit tool guards; not assertions of general Java exceptions.

Views specify a fixture, stage (0 initial), metric and target (old preserves old behavior, candidate preserves baseline, soft minimizes disturbance); at least one hard view. state means the entire snapshot. The planner minimizes changed policy sites, then changed specified observations vs candidate, then choice-index lexicographic order, searching the entire earliest feasible depth. Evaluation cap (1..10000) yields hold_cap rather than certifying an incomplete same-depth selection. match/repair exit 0; hold_* exit 3 without export; malformed input/check exit 2. check recomputes including JVM observations. Expected guards are selectable observations; unknown native discrepancy is not certifiable.

## Observations and comparisons

- preferred_tracks/minimum_tracks and computed_weights: derived track requirements and weights on current input. Actual preferred_size/minimum_size are verified against them. Single-track constraints take the largest required size and weight. A span of two cells, with no span weight, distributes a positive required-size deficit proportional to existing track weights, truncates the first track's share and gives the remaining deficit to the second (all to the second if zero total). Processing is in fixed insertion order after single-track requirements. The observed model seeds from track overrides before this step; late_override_* is a separate reference that initializes without overrides and applies them after. override_timing_difference compares those reference track arrays, not model/native discrepancy.
- layout_dimensions/layout_weights/layout_origin are actual Java API outputs from the last explicit layout. bounds are actual child bounds. layout_inputs stores the input at that layout; layout_pending says current input differs or no layout yet. preferred/minimum sizing is recalculated on current config, separately from stale cached layout outputs.
- layout_mode (minimum if either box dimension is below preferred, otherwise preferred), base_tracks/base_weights, available, distribution_deltas, leftover, track_intervals, layout_rectangles and clipped_or_empty come from the verified layout model using last layout inputs; hidden child positions have null modeled new placement. Each axis distributes available minus base sum at fixed proportional weights with truncation toward zero; negative-size tracks clamp to zero; leftover is centered with truncation toward zero. Zero weights get no surplus, and when total weight is zero the whole leftover is centered. RTL reverses logical horizontal interval order and swaps component inset interpretation; physical left edge may differ from origin by the odd remainder.
- Fill and anchor position the child within its cells after component insets and internal padding; current implementation clips negative left/top and resets an empty/nonpositive rectangle to [0,0,0,0], without claiming symmetric right/bottom clipping. Hidden bounds are observed separately (layout does not assign them); hidden_retained, changed_bounds and guard_retained report actual state differences. Geometry is not a guarantee of on-screen painting. 
- Example 05 shows override timing, 07 height-triggered minimum sizing, 11 RTL, 20 hidden bounds, 24 clone mutation, 33 intentional infeasibility. The output retains all observations and identifies constraints outside this scope rather than guessing.

## Scope and sources

Bounded synthetic Component sizes with AWT Container/GridBagLayout, explicit track override arrays, positive span 1..2, strictly zero component weight on spanned axes, integer weights, specified orientation and anchors excluding baseline. No arbitrary UI, real user data, window display, component peers, dynamic preferred-size side effects, RELATIVE/REMAINDER, nonzero spanned weights, floating weights, arbitrary constraints or large layouts, baseline alignment, painting, actual touch/keyboard/GUI interaction, timing/performance or other JDK version/platform guarantees. The observed integer rounding and override ordering are version-specific, not claimed to be mandated by the API. Any unexpected actual mismatch is HOLD.

Official Oracle Java SE 21 [GridBagLayout](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/GridBagLayout.html) and [GridBagConstraints](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/GridBagConstraints.html). These supply the API and sizing/weight/fill/orientation concepts; this tool adds constrained candidate search, derived integer evidence, native comparison and standalone replay. See VALIDATION.md.
