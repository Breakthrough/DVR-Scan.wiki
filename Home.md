Welcome to the DVR-Scan wiki, used for development specific book-keeping and idea management.

------------------------------------------------

## Roadmap: Features Under Development & Consideration

### Features Under Development for Upcoming v1.1 Release
| Type | Description | Complete | Issue |
| :---         | :--- |    :---:      |          :---: |
|       |   |     |     |
| bug-fix | fix case where motion events were not detected if `-st` / `--start-time` option was set |  Y     |  N/A  |
| enhance | displays progress bar and estimated time remaining if Python `tqdm` module is installed |  Y     |  N/A  |
|       |   |     |     |
| bug-fix | flag to manually set framerate if not properly detected from video/camera  |  N     |  N/A  |
| feature | downscaling for faster detection and encoding |  N     |  N/A  |
| feature | allow rectangular mask to be specified by CLI |  N     |  #3   |
|       |   |     |     |


### Tasks & Features for Subsequent v1.2 Release

| Type | Description | Complete | Issue |
| :---         | :--- |    :---:      |          :---: |
|       |   |     |     |
| feature | image masking with a transparent .PNG to determine which parts of the frame should be excluded from motion detection |  N     |  N/A  |
|       |   |     |     |

### Ideas Under Consideration for Future Releases

| Type | Description | Complete | Issue |
| :---         | :--- |    :---:      |          :---: |
|       |   |     |     |
| enhancement | support for live videos via video cameras / webcams |  N     |  N/A  |
| feature | integration with `mkvmerge`, run directly from DVR-Scan (and/or provide the command string to run) |  N     |  N/A  |
| other | find/create test footage with various events, e.g. static scene ([example](https://www.youtube.com/watch?v=atQ7sWIjS74)), scene with vehicles in background ([example 1](https://www.youtube.com/watch?v=NT1_uo2aBUA), [example 2](https://www.youtube.com/watch?v=OliMW6PqrQc)) to test masking and motion threshold/magnitude |  N     |  N/A  |
|       |   |     |     |
