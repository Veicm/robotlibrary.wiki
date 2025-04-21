Here you can see an example to run the default program of the crawly robot.
```python
from robotlibrary.crawly import Crawly

crawly = Crawly(True)


crawly.auto_pilot()
```
This will make the robot go forward until he detected an object, then he will react.
