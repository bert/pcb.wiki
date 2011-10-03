# LP699514: Drill Report Dialog Blue Print.

## Where are we now (point A):

Todays drill report is basically a messag dialog.

In the GTK UI the dialog is created through calls in <code>ReportDrills()</code>
in report.c, which creates a stringlist containing all values in a
line per drill size, the columns are seperated with tabs which may
or may not lead to some alignment of columns like this:

<code>"Drill Diam. (%s)\t# of Pins\t# of Vias\t# of Elements\t# Unplated\n"
</code>

This tabulated stringlist is passed to <code>gui->report_dialog()</code> and here
the HID mechanism dispatches to the HID GUI of choice: GTK, Lesstif
or batch?.

a) In GTK in gtkhid-main.c the GTK HID finds <code>ghid_report_dialog()</code>
in it's list of HID entry points:

<code>ghid_hid.report_dialog            = ghid_report_dialog;</code>

This appears to be a placeholder, which redirects like this:

<pre>
void
ghid_report_dialog (char *title, char *msg)
{
  ghid_dialog_report (title, msg);
}
</pre>

In gui-utils.c the functi
***

***
on <code>ghid_dialog_report()</code> builds the actual
dialog and displays the stringlist with tabulated "values" into a label
with left justification (\todo RtoL locales ?)

b) In Lesstif a similar path evolves in the list of HID entry points
in main.c:

<code>lesstif_hid.report_dialog           = lesstif_report_dialog;</code>

Which leads to <code>lesstif_report_dialog()</code> in dialogs.c (no redirection here!).

In this function the actual dialog is constructed with default
(window manager settings ?) justifications.

c) In the Batch HID there is no entry for a report dialog in the list of
HID entry points in batch.c

## Where could we go (a possible point B):

1) We could create a new interactive drill report dialog (widget).

2) Hookup this new drill report dialog in the GTK and Lesstif UIs.

3) We could maintain a virtual toolset (struct) inside pcb as to assist
the G-code and other exporters who could make use of this toolset.

### About 1):

A new drill report dialog could consist of a (non modal) popup dialog widow
with OK, Cancel and other button controls.

The content area of the dialog could consist of an array of cells.

The column headings would consist of labels with (bold) texts such as Pins, Vias,
Elements and Unplated.

For the required drills in the pcb there would be one row per drill size. 
For each row the left most column entry (for LtoR locales, for RtoL locales
this would be mirrored) would consist of a button (with the drill sie as
button text).

The other cells would contain labels with the amount of drill holes for
Pins, Vias, Elements and Unplated.

Last edited: October 3rd, 2011.