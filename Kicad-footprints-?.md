## The Kicad "Module" file format described.

Modules are the "footprints" used by Kicad for laying out a printed circuit board.

Pins and pads of the footprint are connected with traces to create the electrical connectivity of the parts.

### General structure.

A Kicad module description starts and ends with:

<pre>
$MODULE <module name>
...
$EndMODULE  <module name>
</pre>

The Module description has four sections:

1. Module header (fixed size).

2. Field description (variable size).

3. Drawing track entities description (variable size).

4. Pad description (variable size).

5. 3D shape information (variable size).

Note:

All coordinates are relative to the module position (insertion point).

Its means the coordinates of segments, pads, texts ... are given for a module in position 0, 0 and with a rotation of 0 degrees.

If a module is rotated or mirrored whilst laying out a printed circuit board with Kicad, real coordinates must be computed according to the real position and rotation.

<hr>

### Module header.

Format:

<pre>
$MODULE <module lib name>
Po Xpos Ypos Orientation Layer TimeStamp Attribut1 Attribut2
Li <module lib name>
Cd comment description
Kw Keyword1 Keyword2 ...
Sc TimeStampOp
Op <rotation cost 90 deg> <rotation cost 180 deg>
</pre>

Where:

<table border>
<tr><td>Field</td><td>Units</td><td>Meaning</td></tr>
<tr><td>Po</td><td>-</td><td>Position tag</td></tr>
<tr><td>Xpos</td><td>tenths of mils (.0001 inches)</td><td>X-coordinate of the origin of the module's overall position</td></tr>
<tr><td>Ypos</td><td>tenths of mils (.0001 inches)</td><td>Y-coordinate of the origin of the module's overall position</td></tr>
<tr><td>Orientation</td><td>tenths of degrees</td><td>angular rotation from horizontal, counterclockwise</td></tr>
<tr><td>Layer</td><td>enumeration</td><td>Usually, components are on layer 15 (component layer) or 0 (copper layer).<br>
If the component is on layer 0, it is "mirrored".<br>
The "mirror axis is the X axis.
</td></tr>
<tr><td> </td><td> </td><td> </td></tr>
<tr><td> </td><td> </td><td> </td></tr>
<tr><td> </td><td> </td><td> </td></tr>
<tr><td> </td><td> </td><td> </td></tr>
</table>

Attribut1 = ~ or 'F' for autoplace (F = Fixed, ~ = movable)

Attribut2 = ~ or 'P' for autoplace (P = autoplaced)

rotation cost = 0 (no rotation allowed) to 10 (null cost)

<hr>

### Field Description.

There are 2 to 12 fields

Field 0 = component reference (U1, R5 ...) (required)

Field 1 = component value (10K, 74LS02 ...) (required)

Other fields (optional) are comments.

Format:

<pre>
T field_number Xpos Ypos Xsize Ysize Rotation PenWidth N Visibility Layer "text"
</pre>

<table border>
<tr><td>Field</td><td>Units</td><td>Meaning</td></tr>
<tr><td>field number</td><td>enumeration</td><td>0 => reference, 1 => value, etc.</td></tr>
<tr><td>Xpos</td><td>tenths of mils (.0001 inches)</td><td>the horizontal offset relative to the module's overall position</td></tr>
<tr><td>Ypos</td><td>tenths of mils (.0001 inches)</td><td>the vertical offset relative to the module's overall position</td></tr>
<tr><td>Xsize</td><td>tenths of mils (.0001 inches)</td><td>the horizontal size of the character 'M'</td></tr>
<tr><td>Ysize</td><td>tenths of mils (.0001 inches)</td><td>the vertical size of the character 'M'</td></tr>
<tr><td>Rotation</td><td>tenths of degrees</td><td>angular rotation from horizontal, counterclockwise</td></tr>
<tr><td>PenWidth</td><td>tenths of mils (.0001 inches)</td><td>width of the pen used to draw characters</td></tr>
<tr><td>N</td><td>none</td><td>flag for the parser ?</td></tr>
<tr><td>Visibility</td><td>boolean</td><td>"I" = invisible, "V" = visible</td></tr>
<tr><td>Layer</td><td>enumeration</td><td>see layer numbers above</td></tr>
</table>

Examples:

<pre>
T0 500 -3000 1030 629 2700 120 N V 21 "P1"
</pre>

T0 for a reference designator (refdes).

<pre>
T1 0 3000 1201 825 2700 120 N V 21 "CONN_6"
</pre>

T1 for a value.

<hr>

### Drawing track entities.

Defines how to draw module shape.

Drawing track entities are segment, circle, arc.

DS is a Draw Segment:

Format:

<pre>
DS Xstart Ystart Xend Yend Width Layer
</pre>

<table border>
<tr><td>Field</td><td>Units</td><td>Meaning</td></tr>
<tr><td>DS</td><td>-</td><td>tag for a draw segment</td></tr>
<tr><td>Xstart</td><td>tenths of mils (.0001 inches)</td><td>X-coordinate of the start point</td></tr>
<tr><td>Ystart</td><td>tenths of mils (.0001 inches)</td><td>Y-coordinate of the start point</td></tr>
<tr><td>Xend</td><td>tenths of mils (.0001 inches)</td><td>X-coordinate of the end point</td></tr>
<tr><td>Yend</td><td>tenths of mils (.0001 inches)</td><td>Y-coordinate of the end point</td></tr>
<tr><td>Width</td><td>tenths of mils (.0001 inches)</td><td>Width of the (trace) segment</td></tr>
<tr><td>Layer</td><td>enumeration</td><td>Layer</td></tr>
</table>

A Draw Segment example:

<pre>
DS -6000 -1500 -6000 1500 120 21
</pre>

Another Draw Segment example:

<pre>
DS 6000 1500 6000 -1500 120 21
</pre>

DC is a Draw Circle:

Format:

<pre>
DC Xcentre Ycentre Xpoint Ypoint Width Layer
</pre>

<table border>
<tr><td>Field</td><td>Units</td><td>Meaning</td></tr>
<tr><td>DC</td><td>-</td><td>tag for a draw circle</td></tr>
<tr><td>Xcentre</td><td>tenths of mils (.0001 inches)</td><td>X-coordinate of the centre point</td></tr>
<tr><td>Ycentre</td><td>tenths of mils (.0001 inches)</td><td>Y-coordinate of the centre point</td></tr>
<tr><td>Xpoint</td><td>tenths of mils (.0001 inches)</td><td>X-coordinate of the index point</td></tr>
<tr><td>Ypoint</td><td>tenths of mils (.0001 inches)</td><td>Y-coordinate of the index point</td></tr>
<tr><td>Width</td><td>tenths of mils (.0001 inches)</td><td>Width of the (trace) circle</td></tr>
<tr><td>Layer</td><td>enumeration</td><td>Layer</td></tr>
</table>

DA is a Draw Arc:

Format:
<pre>
DA X0 X0 X1 Y1 Angle Width Layer
</pre>

<table border>
<tr><td>Field</td><td>Units</td><td>Meaning</td></tr>
<tr><td>DA</td><td>-</td><td>tag for a draw arc</td></tr>
<tr><td>X0</td><td>tenths of mils (.0001 inches)</td><td>X-coordinate of the start point</td></tr>
<tr><td>Y0</td><td>tenths of mils (.0001 inches)</td><td>Y-coordinate of the start point</td></tr>
<tr><td>X1</td><td>tenths of mils (.0001 inches)</td><td>X-coordinate of the end point</td></tr>
<tr><td>Y1</td><td>tenths of mils (.0001 inches)</td><td>Y-coordinate of the end point</td></tr>
<tr><td>Angle</td><td>tenths of degrees</td><td>angular rotation from horizontal, counterclockwise ?</td></tr>
<tr><td>Width</td><td>tenths of mils (.0001 inches)</td><td>Width of the (trace) arc</td></tr>
<tr><td>Layer</td><td>enumeration</td><td>Layer</td></tr>
</table>

<hr>

### Pad Descriptions.

All the pads of this footprint are listed in this section

(Many $PAD/$EndPAD sections follow here) ...

See $PAD description.

<hr>

### 3D shape informations.

The real shape description is a vrml file, build by Wings3d.

This shape can be scaled, moved and rotated.

This is because a single 3D shape can be used for many footprints (for instance, we use the shape resistor.wrl for several resistor 
footprints, by tuning the X, Y, Z scale of the 3D shape according to the different size of resistor footprints).

Some smd footprints are using this feature.

For the same reasons, the 3D shape can be moved (by the move factor) and/or rotated.

Real shape unit is 0.1 inch or 100 mil (1 unit vrml = 0.1 inch = 2.54 millimeter).

An other reason exists: when a footprint is very big (for example a big connector) or very small (a small SMD resistor) we must create a 3D shape small or bigger than real size, in order to use easily the 3D modeler.

<table border>
<tr><td>Field</td><td>Units</td><td>Meaning</td></tr>
<tr><td>$SHAPE3D</td><td>-</td><td>Start description</td></tr>
<tr><td>Na "device/bornier_6.wrl"</td><td>FileName</td><td>(default path is kicad/modules/packages3d/)</td></tr>
<tr><td>Sc 1.000000 1.000000 1.000000</td><td>-</td><td>X Y Z scale factor</td></tr>
<tr><td>Of 0.000000 0.000000 0.000000</td><td>3D units (0.1 inch)</td><td>X Y Z offset (move vector)</td></tr>
<tr><td>Ro 0.000000 0.000000 0.000000</td><td>Degree</td><td>X Y Z rotation</td></tr>
<tr><td>$EndSHAPE3D</td><td>-</td><td>End description</td></tr>
</table>

The 3D shape coordinates are relative to the footprint coordinates.

The 3D shape must be scale, moved and rotated according to the parameters Sc Of and Ro,
and after moved and rotated according to the footprint coordinates and rotation.

If the footprint is « inverted » (that is, located on copper side) the 3D shape must be « inverted » too.

Note:

A footprint may have several 3D shapes (for instance an integrated circuit and his socket).

<hr>

### $PAD

Pads have different shapes and attributes.

Pad shapes are: Circle, Oblong(or oval), Rectangular (Square is a special rectangle with equal length sides), Trapeze.

Pad attributes are:

Normal (usually has a hole)

Smd (used for Surface Mounted Devices), has no hole.

Connector (used for connectors like a PC Board Bus connector)

Mechanical (a hole for mechanical use)

And shape can be drawn with an offset related to the drilling hole. 

The hole shape is round or oblong

$PAD                                      ; Start description
Sh "2" C 1500 1500 0 0 2700      ; Shape: <pad name> shape Xsize Ysize Xdelta Ydelta Orientation
Dr 600 0 0                               ; Drill <Pad drill> Xoffset Yoffset (round hole)
                                              ; or 
Dr 600 0 0 O 600 650                ; Drill <Pad drill.x> Xoffset Yoffset <Hole shape> <Pad drill.x> <Pad drill.y> (oblong hole)
At STD N 00E0FFFF                ; Attributes: <Pad type> N <layer mask>
Ne 8 "GND"                             ; Net reference of the pad: <netnumber> <net name>
Po -3000 0                               ; X_pos Y_pos (relative to the module position)
$EndPAD                                 ; End description

Note:

<Pad type> is the Pad Attribute.

  It is one of: "STD" "SMD" "CONN" "HOLE" "MECA".

Shape is one of:

C (circle)

R (Rectangular).

O (Oblong)

T (Trapèze)

Hole shape = O (O for Oblong)

Example:

<pre>
$PAD
Sh "3" C 1500 1500 0 0 2700
Dr 600 0 0
At STD N 00E0FFFF
Ne 10 "TD0_1"
Po -1000 0
$EndPAD
</pre>

<hr>

### Graphic items.

There are drawing items like segments, circles, texts, targets and cotations.


$DRAWSEGMENT

Draw segments are :
- segments (straight line)
- circles
- arcs


Line:
$DRAWSEGMENT                           ; Start description
Po 0 67500 39000 65500 39000 120    ; Position shape Xstart Ystart Xend Yend width
De 28 0 900 0 0                               ; Description layer type angle timestamp status
$EndDRAWSEGMENT                      ; End description

Note:
shape = 0
Angle is used only for arc segments (unused for line, left for compatibility).


Circle:
$DRAWSEGMENT                                ; Start description
Po 1 67500 39000 65500 39000 120         ; Position shape Xcentre Ycentre Xend Yend width
De 28 0 900 0 0                                    ; Description layer type angle timestamp status
$EndDRAWSEGMENT                          ; End description

Note:
shape = 1
Angle is used only for arc segments (unused for circle, left for compatibility).
End is a point of this circle. (If Xend or Yend is 0, the other coordinate is the radius).


Arc:
$DRAWSEGMENT                                 ; Start description
Po 2 67500 39000 65500 39000 120          ; Position shape Xstart Ystart Xend Yend width
De 28 0 900 0 0                                     ; Description layer type angle timestamp status
$EndDRAWSEGMENT                           ; End description

Note:
shape = 2
start and end are the 2 points of the arc. angle is the arc angle (in 0.1 degree). Center coordinates are computed by pcbnew from start, end and angle.
Currently, only 90 degrees arcs are supported.(thereby, angle = 900)

Example:
$DRAWSEGMENT
Po 0 67500 34000 67500 39000 120
De 28 0 900 0
$EndDRAWSEGMENT

