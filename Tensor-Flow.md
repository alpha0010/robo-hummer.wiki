
**To run tensor flow i.e.**
$ python3
 
# Python
```python
import tensorflow as tf
hello = tf.constant('Hello, TensorFlow!')
sess = tf.Session()
print(sess.run(hello))
```

Way to organize file structure for audio data:
-files should be of a consistent length and put into sub-folders 

```
my_wavs >
  up >
    audio_0.wav
    audio_1.wav
  down >
    audio_2.wav
    audio_3.wav
  other>
    audio_4.wav
    audio_5.wav
```

Tensorboard:
 In order to see visualization of your data you can use tensorboard.
```
tensorboard --logdir /tmp/retrain_logs
```

@@
 http://localhost:6006