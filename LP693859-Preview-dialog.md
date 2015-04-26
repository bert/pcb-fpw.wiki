### Why?

pcb-gfpw definitely needs a preview dialog as to communicate to input
and output expectations with the user. 

### What?

A non-modal GtkDialog window with a Cairo canvas and "OK" and "Close" button.

### How?

Draw the footprint preview on a Cairo canvas, and not on a GDK canvas
as this will be deprecated soonish.

General drawing routines of primitives with cairo go into preview.c.

Specifying drawing routines relating to the actual footprint remain in
the footprint source file, for instance, drawing a rectangular courtyard for a BGA package
should remain in bga.c (preview_draw_courtyard_rectangular) and for a circular courtyard in cappr.c (preview_draw_courtyard_circular).

<hr>
Last update: April 26th, 2015.
<hr>