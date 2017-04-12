# This is a wiki for assignment #FP7 in CS821
## Weekly Progress 
### Week 1 (March 07 - 12, 2017)

- Decided to take Implementation of [TCP Jersey](http://ieeexplore.ieee.org/abstract/document/1295061/) as a part of course assignment. 
- Completed the setting up a GitHub repo for this project.
- Uploaded ns-3-dev source code to the GitHub repository.
- Added `tcp-jersey{.cc,.h}`

### Week 2 (March 13 - 19, 2017)

- Read TCP Jersey thoroughly

### Week 3 (March 20 - 26, 2017)
- Studied existing structure of `tcp-socket-base.{cc, h}` and `tcp-congestion-ops.{cc, h}`
- Created architecture for implementing TCP-Jersey

### Week 4 (March 27 - April 2, 2017)
- Started Implementing TCP-Jersey

### Week 5 (April 3 - 9, 2017)
- Applied [ECN Patch](https://codereview.appspot.com/314790043/) for ECN Support
- Reorganized TCP-Jersey

### Week 6 (April 10 - 16, 2017)
- Applied [ECN Patch](https://codereview.appspot.com/314790043/)
- Reorganized TCP-Jersey



### List of files modified:
- `src/internet/wscript`
- `src/internet/model/tcp-congestion-ops.cc`
- `src/internet/model/tcp-congestion-ops.h`
- `src/internet/model/tcp-socket-base.cc`
- `src/internet/model/tcp-socket-base.h`

### List of files newly added:
- `src/internet/model/tcp-jersey.cc`
- `src/internet/model/blue-queue-disc.h`