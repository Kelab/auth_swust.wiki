- 怎么样让 `requests` 不走系统代理？：  
  设置环境变量 `no_proxy` 为 `*`， 如`os.environ["no_proxy"] = "*"`
