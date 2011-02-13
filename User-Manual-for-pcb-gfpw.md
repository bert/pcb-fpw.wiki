<h1>User Manual for pcb-gfpw</h1>

<h2>What is "pcb-fpw" ?</h2>

"pcb-fpw" is a FootPrintWizard for <b>"pcb"</b>.

"fpw" (<b>F</b>oot<b>P</b>rint<b>W</b>izard) is a Command Line Interface program 
for the (automated) creation of footprint files used by the pcb layout editor for the 
placement of parts in a pcb layout.

"pcb-gfpw" is a GTK GUI version for the interactive creation of footprint files 
used by the pcb layout application for the placement of parts in a pcb layout.

<hr>

<h2>What is "pcb" ?</h2>

"pcb" is an interactive <b>P</b>rinted <b>C</b>ircuit <b>B</b>oard editor for the
X11 window system (see <a href="http://pcb.gpleda.org">
http://pcb.gpleda.org</a>).

PCB includes a rats nest feature, design rule checking, and can provide
industry standard RS-274-X (Gerber), NC drill, and centroid data (X-Y data)
output for use in the board fabrication and assembly process.

PCB offers high end features such as an autorouter, topological router and trace optimizer which
can tremendously reduce layout time.

<hr>

<h2>Intended usage.</h2>

The "pcb-fpw" FootPrintWizard is what the name says it will be:
a footprint wizard (a.k.a. footprint generator).

pcb-fpw is not a footprint editor, therefor one can NOT load an existing 
footprint file into pcb-gfpw, make some changes and save it back to file, and 
subsequent load the edited footprint file into pcb.


In a nutshell, the usage of pcb-gfpw comes down to the following:<br>
<ul>
<li>Startup the application,
<li>Fill the apropriate entries in:
  <ul>
  <li>The <b>"Footprint"</b> tab,
  <li>The <b>"Pins/pads"</b> tab,
  <li>The <b>"Thermal pad"</b> tab,
  <li>The <b>"Silkscreen"</b> tab,
  <li>The <b>"Heel & Toe goals"</b> tab,
  </ul>
<li>Check the footprint in the preview widget (when and if this is implemented)
by pressing the <b>"Preview"</b> button,
<li>Save the footprint file by pressing the <b>"Footprint"</b> button.
<li>Save the footprintwizard file (for future reuse or debugging) by pressing 
the <b>"Save"</b> button.
</ul>

<hr>

<h2>Starting up the application.</h2>

During the  startup of the application an <b>"About pcb-gfpw"</b> dialog appears, 
shortly followed by the <b>"main window"</b>.

<img src="http://www.xs4all.nl/~ljh4timm/pcb-fpw/images/about_dialog.png">

The <b>"About pcb-gfpw"</b> dialog contains the following buttons:

<ul>
<li>The <b>"Credits"</b> button: clicking this button raises a 

<a href="http://www.xs4all.nl/~ljh4timm/pcb-fpw/images/credits_dialog.png">credits popup dialog</a> in which a message about the names of the authors or translators are given (select the tab of your 
choice).

<li>The <b>"License"</b> button: clicking this button raises a 
<a href="http://www.xs4all.nl/~ljh4timm/pcb-fpw/images/license_dialog.png">license popup dialog</a> in which a message about the license is given under which pcb-gfpw is distributed.

<li>The <b>"Close"</b> button: clicking this button closes the "About pcb-gfpw"
dialog.

</ul>

<hr>

<h2>The "main window".</h2>

The main window of the program consists of five tabs with entry fields and a 
preview drawing area (when and if implemented), and a button bar with five 
buttons on the lower part of the window.

The titlebar shows the name of a saved footprintwizard file or the text 
"Unsaved fpw file" if no file has been saved.

An asterisk between brackets "[*]" is shown when the contents of any entry or 
the state of any checkbutton are changed and no saving has occurred.

<hr>

<h2>The "Footprint" tab.</h2>

<img src="http://www.xs4all.nl/~ljh4timm/pcb-fpw/images/footprint_tab.png">

The first tab with entries is named <b>"Footprint"</b> and can be used for the 
input of general information about the footprint.

<ul>
<li>At the entry named <b>"Type"</b> the footprint type is entered by 
selecting a footprint type from a predefined list.

The program will use this as a prefix for the footprint name if no footprint 
name is entered yet, or an existing prefix is altered.

The pcb-fpw program will try to guess which entries are needed for this 
footprint type and "grey out" the entries and checkbuttons which it thinks are 
not needed.

Notes:

<ul>
<li>The footprint types follow a "well known and standard" footprint 
naming convention.<br>
<li>Entering no footprint type, that is a blank entry, will leave pcb-gfpw 
clueless on how to generate a footprint.<br.
</ul>


Disclaimers:

<ul>
<li>Only the prefix part of the "well known and standard" naming convention 
is used.<br>
<li>The actual data for creating footprints relies on vendor specific 
datasheets (both method and content).

</ul>

</ul>

<li>The entry named <b>"Name"</b> will contain the name that the actual 
footprint file will get when the footprint is saved to disk.

Add characters here to complete the footprint name.

Notes:
<ul>

<li>If the footprint name contains additional characters , changing the footprint 
type will not update the prefix from the <b>"Type"</b> entry.

<li>If the footpint name has a question mark as prefix, the program will try to 
lookup values for the indicated footprint.

<li>The footprint name should be entered without the ".fp" suffix.

<li>This is a mandatory entry, leaving this entry empty or filled with a non 
valid footprint name will <u>NOT</u> result in a footprint file when the 
<b>"Save"</b> button is clicked.

</ul>

<li>In the entry named <b>"Units"</b> the units for the footprint dimensions 
can be selected.

Currently only "mil/100", "mil" and "mm" are supported.

pcb-fpw will apply the chosen unit type for all dimensions entered in the 
following entries.

Changing the units type will not change the following entries 
automagickly, that is: if you switch the units type halfway the entries, you 
will have to do the math yourself.

Note: this is a mandatory field, leaving this entry empty or filled with a non 
valid unit type will <u>NOT</u> result in a footprint file when the 
<b>"Save"</b> button is clicked.

<li>The <b>"Refdes prefix"</b> entry can be used to add an optional reference 
designator prefix to the footprint.

Note: the prefix must be entered without the question mark "?".

Example: "R" for a resistor.

<li>The <b>"Value"</b> entry can be used to add an optional value to the 
footprint.

Example: "100k" for the resistor mentioned above.

<li>The <b>"Body length (X)"</b> entry is used for entering the length of the 
package in the X-direction.

Note: this dimension is used for the silkscreen artwork when this is 
checked on the fourth tab "Silkscreen".

<li>The <b>"Body width (Y)"</b> entry is used for entering the width of the 
package in the Y-direction.

Note: this dimension is used for the silkscreen artwork when this is 
checked on the fourth tab "Silkscreen".

<li>The <b>"Body heigth (Z)"</b> entry is used for entering the heigth of the 
package in the Z-direction.

Note: this dimension is <u>NOT</u> used for the silkscreen artwork when this is 
checked on the fourth tab "Silkscreen".

This dimension entry is here for future use of the height attribute of a 
package.

<li>The <b>"Radial package"</b> checkbutton can be used to indicate whether the 
package has a circular outline as opposed to a rectangular outline.

Note: the default value for a package outline is a rectagular package for any 
undefined package types entered in the <b>"Type"</b> entry and this checkbutton 
not to be checked.

In all cases defined package types entered in the <b>"Type"</b> entry, pcb-fpw 
follows the design rules for this package type.

<li>The <b>"Add license to footprint"</b> checkbutton can be used to include
a license text in the header of the footprint file.

For now this is a hard coded text resembling the 
<a href="http://www.gpleda.org/license.html">exception for symbols</a> as with 
gschem or fonts in general.

<li>The <b>"Add attributes to footprint"</b> checkbutton can be used to include
all values in the entries, and the state of all check and toggle buttons as 
attributes in the footprint file.

This is to allow for future reference, Design Rule Checking and whatever other 
future purpose you can think of.

</ul>

Now follow some entries about the <b>"Author"</b> and licensing of the 
footprint file.

<ul>

<li>The <b>"Author"</b> entry can optionally contain your name and/or e-mail 
address.

<li>The <b>"Distribution license"</b> entry can be used to refer to the license 
under which the footprint is released.

As pcb-fpw comes under the GPL this is a default value which can be changed as
required.

<li>The <b>"Use license"</b> entry can be used to specify the usage under which 
the footprint may be used.

The default value is "unlimited" which can be changed, as required, to whatever 
restrictions you want to impose on the usage.

Examples: "unlimited", "commercial", "non-commercial", "personal", ...

<li>The <b>"Status"</b> entry can be used to specify the status of 
the footprint.

Predefined choices are: "Experimental", "Private (not published)", 
"Public (released)", "Stable (confirmed by peers)", ... and whatever other 
status you can think of.

</ul>

<hr>

