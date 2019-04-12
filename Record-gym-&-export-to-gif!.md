Ok here's what we do.

This will create an environment that saves video to a specified folder every 100th iteration starting from iteration 1. Change the lambda function to change when it will save video of a rollout.

```python3

import gym
import gym.wrappers

env = gym.make(...)
env = gym.wrappers.Monitor(env, 'folder/to/store/videos', lambda x: x % 100 == 1)
```

That's literally it. No need to ever call env.render(). It will do it automatically based on the lambda.

How can we convert the videos to GIFs? Either with an online converter or FFMPEG.

FFMPEG:

```
ffmpeg -i video.mp4 output.gif
```

If you're getting a static GIF, use instead

```
ffmpeg -ss 0 -t X -i video.mp4 output.gif
```

where X is greater than the number of seconds in the video.