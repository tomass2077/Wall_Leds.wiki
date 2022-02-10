File: AnimGen.py 

Converts all the .mp4 files to .dat files for Main LED controller.

Takes 9 X 3 pixels. Every tenth with 5 pixel offset.
Example:
|     |     |     |     |     |     |     |     |     |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|
 |5,5| 15,5| 25,5| 35,5| 45,5| 55,5| 65,5| 75,5| 85,5|
 |5,15|15,15|25,15|35,15|45,15|55,15|65,15|75,15|85,15|
 |5,25|15,25|25,25|35,25|45,25|55,25|65,25|75,25|85,25|

## Files
### Input file

|Name|Parameters|
|-----|-----|
| Resolution | 90 X 30|
| Framerate | 10 fps|
| Length | 1-120 frames|
| Type | .mp4|

### Output file
Naming:
Frames_Name.dat

|Name|Parameters|
|-----|-----|
| Resolution | 90 X 30|
| Framerate | 10 fps|
| Length | 1-120 frames|
| Type | .mp4|