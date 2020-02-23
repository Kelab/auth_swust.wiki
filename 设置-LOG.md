
如果你想设置 log 等级，查看更细致的日志，可以通过 [loguru](https://github.com/Delgan/loguru) 设置：  
比如设置 Log 等级为 debug：  

```python
import sys
from loguru import logger
from auth_swust import default_logger
logger.remove(default_logger)
logger.add(sys.stdout, level="DEBUG")
```
