Event detection using the I-DT algorithm.


```Python
import glob
import os

from pupilio import EventDetection

ed = EventDetection()

out_dir = 'output'
os.makedirs(out_dir, exist_ok=True)
for i in glob.glob('data/*.csv'):
    ed.detect(i, output_dir=out_dir, which_eye='right')
```
