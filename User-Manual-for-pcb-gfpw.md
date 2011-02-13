<h1>User Manual for pcb-gfpw</h1>

<h2>What is "pcb-fpw" ?</h2>

"pcb-fpw" is a FootPrintWizard for <b>"pcb"</b>.

"fpw" (<b>F</b>oot<b>P</b>rint<b>W</b>izard) is a Command Line Interface program 
for the (automated) creation of footprint files used by the pcb layout editor for the 
placement of parts in a pcb layout.

"pcb-gfpw" is a GTK GUI version for the interactive creation of footprint files 
used by the pcb layout application for the placement of parts in a pcb layout.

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

