Welcome to the vtt-basic wiki!

FAQ

* Where are the raw video files?  

```
We are not going to release the video files due to copyright. 
Instead, we provide pre-computed video features, see the FeatureData folder per dataset.
```

* How to load the visual features for a given video or for a given set of videos?

```python
import os
from bigfile import BigFile
from constant import ROOT_PATH as rootpath

feat_dir = os.path.join(rootpath, 'msrvtt10k', 'FeatureData', 'resnext101')
feat_file = BigFile(feat_dir)
renamed, vecs = feat_file.read(['video0', 'video5', 'video2'])
for _id, _vec in zip(renamed, vecs):
    print (_id, len(_vec))
```
