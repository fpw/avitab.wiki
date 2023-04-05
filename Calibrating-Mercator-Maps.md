# Chart calibration
An image or PDF of a chart with Mercator projection can be used as a map source. The map must be calibrated before the current aircraft position can be overlayed. In Avitab, a chart is calibrated with a similarly named .json file alongside the chart file. This .json file provides the required georeferencing metadata.

The .json metadata file can be created by Avitab, with manual calibration. It can also be automatically provided by Little Navmap when exporting a map section to Avitab. It can also be derived from a .kml file if the chart has been georeferenced via image overlay in Google Earth and then  exported to KML.

Avitab can now handle arbitrary chart rotation, so charts no longer need to have grid north aligned with a horizontal or vertical axis. For users familiar with older versions of Avitab calibration, a third data entry is now required to  define the rotation, but this is pre-filled as default '0' (degrees), which just needs to be accepted if north is (usually) up on the chart.

Charts can also be pre-rotated (N * 90) during calibration to resolve portrait/landscape orientation, which is stored as part of the .json meta-data.

Avitab does not handle Lambert projection charts yet, but in some cases a useable approximation can be calibrated. This approximation is sufficient for flight simulation purposes where a sanity check / visualisation is required to back up navigation by instruments.

## Manual Avitab calibration

For manual calibration inside Avitab, you first have to indicate the position on the map of two reference points along with their lat/long position. A third data item is then required which may be either a third lat/long position or a rotation angle.

A Mercator chart can be loaded into Avitab without immediately needing calibration. But once the track icon is pressed to overlay aircraft position, Avitab will check for a .json or .kml metadata file. If neither of these are present, the user will be asked to calibrate the chart. Click OK to dismiss the pop-up.

Before selecting the first reference point, a rotate button can be used to rotate the chart with 90 degree steps in order to resolve portrait/landscape orientation. This button disappears after the first reference point is defined.

Avitab will show a red square first. Centre it above a known location on the chart and enter its lat/long coordinates, then click the tracking icon again. In some cases, it may be easier to enter coordinates first, then centre it. If the coordinates are correctly formatted, the square will turn blue. Move the square to a different location and enter its coordinates, then click the tracking icon again.

The square then turns green and can be similarly taken to a third lat/lon to define a third reference point. Alternatively, the third data entry may be a rotation angle, which is the north offset angle of the chart. For a chart with north pointing towards the right, this would be a positive value. North pointing towards the left of a chart would be a negative value. Once the third data item has been entered, the .json metadata file will be created alongside the chart file and a plane can be tracked on the now georeferenced chart.

During calibration, if the track icon is pressed when the coordinates field is empty, the coordinates field will be populated by the current aircraft position. Press the track icon again to submit these coordinates. This can help if there is a reference point where lat/long is unknown, but to which the user can fly/taxi/slew.

After calibration, verify the correctness and accuracy of calibration by enabling airport/nav/waypoint/POI/VRP overlays and/or flying/taxing/slewing the plane to known reference points.

### Coordinate format
Coordinates may be entered in decimal, DMS or DM format.

##### Decimal
Degrees only, with an optional decimal point. Use a comma (with optional space) to separate lat and long. Coordinates may be prefixed with a '-' sign to indicate S or W.

53.8019, 10.7017

51.469, -0.465

##### DMS
Degrees, minutes, seconds. e.g. 58&deg;12'13.18"N, 6&deg;19'43.68"W. This is sometimes seen in charts without separators. e.g. 581213.18N 0061943.68W. Note that the latitude has 2 digits for degrees while longitude has 3 digits for degrees. Minutes and seconds fields must be less than 60 and only the seconds field may contain a decimal point.

Enter DMS into Avitab using a comma (with optional space) to separate lat,long and use a single space as a separator between the DMS fields. Prefix '-' to indicate S or W. e.g.

58 12 13.18, -006 19 43.68

58 12 13,-6 19 43

##### DM
Similar to DMS, but there is no seconds field. The minutes field must be less than 60. DM format is typically used when reference points come from a grid on the chart, so a decimal point is not typically required. e.g.

58 12, -6 59

55 00, -005 00

##### ID
An airport ID or nav ID can be entered into the coordinates field. If matched, the coordinates field is re-populated by the associated lat/long. This lat/long then needs to be submitted by clicking the tracking icon.

For airports, this must be the unique 4 letter ICAO code : e.g.

EDHL

KORD

Navaid IDs may not be unique worldwide, so navaids and waypoints must be entered as "ICAO-region,id", with no space : e.g.

EG,TLA

K5,BENKY


## Little Navmap calibration
Those nice guys over at Little Navmap have added the ability to export a section of a map along with the required .json metadata file used by Avitab. In Little Navmap, enable required overlays such as airport diagrams, navaids and airspaces to get the view required. Then use File -> Save Map As Image for Avitab ... to get a .png file and the associated .json metadata file.

Little Navmap has the ability to overlay a Google Earth .kml onto its map. However, at the time of writing this overlay does not appear on the exported PNG.

## KML calibration
Google Earth Pro (free) has a feature that allows an image to be overlayed onto its map, adjusted to fit and the georeferencing metadata to be exported to a .kml file. When the Avitab plane sync icon is pressed and Avitab finds no .json file but just an associated .kml file, then that KML is used for calibration. An equivalent .json file is written out and takes priority next time the chart is loaded. 

Google Earth Pro does not accept PDF as an overlay, so a PDF chart will need to be converted to PNG first. Several free tools can convert from PDF to PNG - GIMP or Inkscape are both suitable. Ensure that the full page is exported to PNG and not just the drawing. 

In Google Earth, zoom in to the rough area for the chart then Add -> Image Overlay. Browse to the recently exported .png file and align it. Use the diamond to rotate, centre to move, corners to resize. When resizing, use the shift key to ensure aspect ratio does not change. Once aligned, close the Properties panel and right click on the item to export to a .kml file.

Although the subsequent KML will refer to the intermediate .png file, Avitab does not read this .png link. In order to render the higher quality of PDF, the .kml file should be named to associate with the original PDF file. e.g. 
 
    EGSS_Stansted_Parking.pdf  
    EGSS_Stansted_Parking.pdf.kml 
 
There is one special case for KML import. If a PDF chart has incorrect orientation, the first step in manual calibration would be to pre-rotate. This pre-rotate step is not represented in the .png related KML. So if an orientation fix is needed, then:
 
1. In GIMP/Inkscape, rotate to fix orientation before exporting to PNG  
2. Georeference the PNG with Google Earth Pro and export to a .kml file
3. Load the PDF into Avitab to create the .json file from the KML   
4. Edit the value of the "prerotate" tag in the .json file to fix orientation
5. Reload the chart
 
## Hash metadata

From Avitab 0.6.1 onwards, the calibration .json also includes the sha256 hash of the PDF chart file itself. This uniquely (4.3e-60 probability of collision) associates a .json calibration file with the contents of the source chart file, independently of the name of the chart file.

This means that calibration files can be decoupled from the charts themselves. It also means that sets of calibration files can be shared among the Avitab community without needing to distribute the charts themselves. Chart sets can be a large amount of data and distributing them may infringe copyright rules. 

When Avitab loads a PDF chart, it first looks for a similarly named .json file alongside the PDF chart. If found, it uses that for calibration. If not found, it then looks in the Avitab folder in MapTiles/Mercator/Calibration for a .json file with a hash that matches the sha256 of the PDF chart. MapTiles/Mercator/Calibration is scanned by Avitab at startup.

In conjunction with Avitab 0.6.1 release, a full set of calibration files for 1000 UK AIP aerodrome charts has been created - Aerodrome, Parking, Area, SID, STARS, Approaches. It is intended that this will be kept up to date with AIRAC cycles for a while. It is hoped that the Avitab community will be able to contribute and maintain sets of calibration files for other countries/aerodromes.

## Tips

Calibration inside VR can be awkward, both in terms of accurately placing the calibration cursor and entering coordinates. Calibration outside of VR, using the keyboard, may be easier.

### The calibration triangle

If possible, 3 reference points usually give better calibration than 2 points and an angle, even when North is up. 

The 3 items of data entered during calibration form a triangle. For 3 sets of lat/lon, the triangle formed is obvious. If entered as 2 lat/lon + angle, then   the triangle is formed AFTER a rotation has been applied to align chart north with grid north. The triangle is formed by the line between the 2 rotated points, a horizontal line and a vertical line. The 3rd derived point is on a right angle.

The calibration triangle needs to have a large enough area and be "fat". If the triangle is too small an area or too thin, then calibration may be inaccurate or maybe even impossible. The triangle area and fatness are checked against limits during calibration. If unsuitable, a warning/error is shown to the user and further details can be found in the Avitab.log. However, these limits are set fairly low and calibration can be OK with quite small or thin triangles.

### Show calibration message on load

Avitab always shows a pop-up after first manual calibration to inform the user of the result of the calibration. By default, this is also shown when a calibration metadata file is loaded. In the Avitab.prf preferences file, show\_calibration\_msg\_on\_load can be configured to show/hide the calibration result pop-up when a Mercator chart is loaded into Avitab e.g.:

    ...
    "general": {
        "prefs_version": 1,
        "show_calibration_msg_on_load": true,
        "show_fps": true,
    },
    ...

### Draw lat/long lines

A SID/STAR/Approach chart may have a sparse lat/long grid and not enough reference points to calibrate. Load the PDF into Gimp and manually draw additional horizontal/vertical lat/long lines between the sub-ticks that often run along the margins. Export to PNG and calibrate as normal. Rename the .json to associate with the original PDF.

### Calibrate SID/STARs by ID

A chart may use Lambert projection rather than Mercator. A hint for Lambert would be curved latitude lines and straight but diverging longitude lines. If the warp from Mercator is slight, approximating the calibration with Mercator is generally OK for flight simulation purposes. However, in this case, it is preferable to reference using the waypoints and navaids that are part of, or close to, the SID/STAR itself. This results in any Lambert/Mercator inaccuracies being minimised on the SID/STAR actually being flown.

### Use VRPs

For VFR area charts, there are often formal Visual Reference Points marked on the chart. A list of these VRPs, and their lat/long is typically published as part of the country AIP. Grab a searchable copy of this and keep it alongside Avitab while calibrating.

### Troubleshooting
Look in the Avitab.log file in the Xplane Resources/plugins/Avitab directory for hints as to why. If still confused, post the Avitab.log, the chart and any .json, .kml or intermediate .png files on the Avitab support forum. 