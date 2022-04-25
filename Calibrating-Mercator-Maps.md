# Chart calibration
An image or PDF of a chart with Mercator projection can be used as a map source. The map must be calibrated before the current aircraft position can be overlayed. In Avitab, a chart is calibrated with a similarly named .json file alongside the chart file. This .json file provides the required georeferencing metadata.

The .json metadata file can be created from inside Avitab, by manual calibration. It can also be automatically provided by Little Navmap when exporting a map section to Avitab.

Avitab does not handle chart or coordinate system rotation yet, so charts must be aligned with grid north. However, there is a workaround for this described later.

Avitab does not handle Lambert projection charts yet, but in some cases a useable approximation can be calibrated using the rotation workaround described later.

## Manual Avitab calibration

For manual calibration inside Avitab, you have to indicate the position on the map of two reference points along with their lat/long position. These points should be as diagonally far apart as possible.

A Mercator chart can be loaded into Avitab without immediately needing calibration. But once the track icon is pressed to overlay aircraft position, Avitab will check for the .json metadata file. If this is not present, the user will be asked to calibrate the chart. Click OK to dismiss the pop-up.

Avitab will show a red square first. Centre it above a known location and enter its coordinates, then click the tracking icon again. In some cases, it may be easier to enter coordinates first, then centre it. If the coordinates are correctly formatted, the square will then turn blue. Move the square to a different location and enter its coordinates, then click the tracking icon again. The .json metadata file will be created alongside the chart file and a plane can be tracked on the now georeferenced chart.

If the track icon is pressed when the coordinates field is empty, the coordinates field will be populated by the current aircraft position. Press the track icon again to submit these coordinates. This can help if there is a reference point where lat/long is unknown, but to which the user can fly/taxi/slew.

After calibration, verify the correctness and accuracy of calibration by enabling airport overlays and/or flying/taxing/slewing the plane to known reference points.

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
An airport ID or nav ID can also be entered into the coordinates field. If matched, the coordinates field is re-populated by the associated lat/long. This lat/long then needs to be submitted by clicking the tracking icon.

For airports, this must be the unique 4 letter ICAO code : e.g.

EDHL

KORD

Navaids may not be unique, so navaids and waypoints must be entered as "ICAO-region,id", with no space : e.g.

EG,TLA

K5,BENKY


## Little Navmap calibration
Those nice guys over at Little Navmap have added the ability to export a section of a map along with the required .json metadata file used by Avitab. In Little Navmap, enable required overlays such as airport diagrams, navaids and airspaces to get the view required. Then use File -> Save Map As Image for Avitab ... to get a PNG and the .json metadata file.

Little Navmap has the ability to overlay a Google Earth KML onto its map. However, at the time of writing this overlay does not appear on the exported PNG.

## Tips

Calibration inside VR can be awkward, both in terms of accurately placing the calibration cursor and entering coordinates. Calibration outside of VR, using the keyboard, may be easier.

### Handling rotation
If a chart requires rotation, the free open source tool Inkscape can import PDF, rotate it and export to a PNG image. In Inkscape, use File -> Import .. and open the PDF using default settings. Select the whole PDF object, then use Object -> Transform -> Rotate. Ensure "Apply to each object separately" is unchecked. Rotate to align to suitable grid lines. To save as PNG, use File -> Export PNG Image. Use Export As.. to specify the output filename and Export to then actually export it. Iteration may be required to get a resolution that both looks OK in VR and isn't too big to affect performance, but 300dpi is a good starting point. This PNG can then be loaded into Avitab as the Mercator image and can be calibrated.

If the amount of rotation required is unclear, but there are sufficient runway/taxiway/geographical features to correlate with satellite imagery, then the free Google Earth Pro application can help. Export a PNG from Inkscape without rotation and keep Inkscape open. In Google Earth, zoom in to the rough area for the chart then Add -> Image Overlay. Browse to the recently exported PNG from Inkscape and align it in Google Earth. Use the diamond to rotate, centre to move, corners to resize, though when resizing, use the shift key to ensure aspect ratio does not change. Once aligned, click the Location tab and note the rotation that was applied. Apply this rotation to the PDF in Inkscape and re-export the PNG. It is worth saving this overlay in Google Earth as a KML file, since it can be loaded into Little Navmap and overlayed.

### Troubleshooting
If the coordinates are not being accepted during calibration, look in the Avitab.log file in the Xplane Resources/plugins/Avitab directory for hints as to why.