Nonebot2 localstore py3.14 bug复现仓库

流程：

1. uv venv --python=3.14
2. uv sync
3. nb orm update 

出错信息:

```shell
(test-localstore) tomorrowdawn@Tomorrowdawn:~/project/qqbot/test-localstore$ nb orm update
Using python: /home/tomorrowdawn/project/qqbot/test-localstore/.venv/bin/python
01-13 13:38:03 [SUCCESS] nonebot | NoneBot is initializing...
01-13 13:38:03 [INFO] nonebot | Current Env: prod
01-13 13:38:04 [SUCCESS] nonebot | Succeeded to load plugin "nonebot_plugin_localstore"
Traceback (most recent call last):
  File "<string>", line 23, in <module>
    e.load()()
    ~~~~~~^^
  File "/home/tomorrowdawn/.local/share/uv/python/cpython-3.14.0-linux-x86_64-gnu/lib/python3.14/importlib/metadata/__init__.py", line 179, in load
    module = import_module(match.group('module'))
  File "/home/tomorrowdawn/.local/share/uv/python/cpython-3.14.0-linux-x86_64-gnu/lib/python3.14/importlib/__init__.py", line 88, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen importlib._bootstrap>", line 1398, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1371, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1314, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 491, in _call_with_frames_removed
  File "<frozen importlib._bootstrap>", line 1398, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1371, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1342, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 938, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 762, in exec_module
  File "<frozen importlib._bootstrap>", line 491, in _call_with_frames_removed
  File "/home/tomorrowdawn/project/qqbot/test-localstore/.venv/lib/python3.14/site-packages/nonebot_plugin_orm/__init__.py", line 66, in <module>
    _data_dir = get_plugin_data_dir()
  File "/home/tomorrowdawn/project/qqbot/test-localstore/.venv/lib/python3.14/site-packages/nonebot_plugin_localstore/__init__.py", line 74, in wrapper
    path = func(*args, **kwargs)
  File "/home/tomorrowdawn/project/qqbot/test-localstore/.venv/lib/python3.14/site-packages/nonebot_plugin_localstore/__init__.py", line 180, in get_plugin_data_dir
    plugin = _try_get_caller_plugin()
  File "/home/tomorrowdawn/project/qqbot/test-localstore/.venv/lib/python3.14/site-packages/nonebot_plugin_localstore/__init__.py", line 134, in _try_get_caller_plugin
    raise RuntimeError("Cannot detect caller plugin")
RuntimeError: Cannot detect caller plugin
```
