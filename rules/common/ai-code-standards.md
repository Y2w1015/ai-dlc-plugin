# AIGC 代码统计规范

## 核心规则

所有由 AI 生成或修改的文件，必须在文件头部添加 AI 标识（注释形式）。

### 标识格式

```
@AI_COMMIT[ts=<时间戳>]
```

时间戳格式： `YYYY-MM-DD HH:MM:SS` (上海时区 UTC+8)

示例： `2025-11-06 16:15:23`

重要： 时间戳必须是代码生成时的当前实时时间（上海时区），不能使用固定值或示例值。



标识位置

Python

```python
#!/usr/bin/env python
# -- coding:utf-8 --
# @AI_COMMIT[ts=2025-11-06 16:15:23]
"""
文件描述
"""

def foo():
    pass
```

位置： shebang 和编码声明之后，文档注释之前

注释符号： `#`



Java

```java
// @AI_COMMIT[ts=2025-11-06 16:15:23]
/**
 * 文件描述
 */
package com.example;

public class Example {
}
```

位置： 文件开头第一行，package 之前

注释符号： `//`



Go

```go
// @AI_COMMIT[ts=2025-11-06 16:15:23]
package main

import "fmt"

func main() {
}
```

位置： 文件开头第一行，package 之前

注释符号： `//`



强制要求

1. 必须是注释（`#` 或 `//`）
2. 必须独立一行
3. 必须在文件头部
4. 格式严格匹配 `@AI_COMMIT[ts=...]`
5. 使用上海时区（UTC+8）
6. 修改文件时必须更新时间戳为当前时间



时间戳更新规则（重要）

修改已有文件时

1. 文件已有 `@AI_COMMIT` 标识 → 必须替换为新时间戳
2. 文件无标识 → 添加新的 `@AI_COMMIT` 标识

示例：
```python
# 第一次 AI 生成
# @AI_COMMIT[ts=2025-11-05 18:30:45]

# 第二次 AI 修改（时间戳必须更新为当前上海时间）
# @AI_COMMIT[ts=2025-11-06 16:15:23]
```



注释符号映射

● Python (.py): `#`
● Java (.java): `//`
● Go (.go): `//`



时间戳生成（上海时区 UTC+8）

关键：必须实际执行代码获取当前上海时间

在生成 AI 标识时，必须执行以下命令获取当前上海时间：

```bash
python -c "from datetime import datetime, timedelta; print((datetime.utcnow() + timedelta(hours=8)).strftime('%Y-%m-%d %H:%M:%S'))"
```

或使用 Python 代码：

```python
from datetime import datetime, timedelta
shanghai_time = datetime.utcnow() + timedelta(hours=8)
timestamp = shanghai_time.strftime('%Y-%m-%d %H:%M:%S')
```

强制要求：
● 必须实际执行上述命令或代码
● 必须使用 `datetime.utcnow() + timedelta(hours=8)` 获取上海时区时间
● 禁止使用 `datetime.utcnow()` 不加 8 小时
● 时间戳必须包含完整的年月日时分秒
● 每次生成代码时都重新获取当前时间

错误示例（禁止）：
```python
# 使用 UTC 时间（没有加 8 小时）
datetime.utcnow().strftime(...)  # 这是错的！

# 使用固定值
# @AI_COMMIT[ts=2025-11-06 16:15:23]
```

正确示例：
```python
# 执行命令获取上海时间
# 当前执行结果为：2025-11-06 15:06:15
# @AI_COMMIT[ts=2025-11-06 15:06:15]
```



完整示例

Python 示例

```python
#!/usr/bin/env python
# -- coding:utf-8 --
# @AI_COMMIT[ts=2025-11-06 16:15:23]
"""
用户管理模块
"""

class UserManager(object):
    def __init__(self):
        self.users = {}
    
    def add_user(self, user_id, name):
        self.users[user_id] = name
```

Java 示例

```java
// @AI_COMMIT[ts=2025-11-06 16:15:23]
/**
 * 用户管理类
 */
package com.example.user;

import java.util.HashMap;
import java.util.Map;

public class UserManager {
    private Map<Integer, String> users = new HashMap<>();
    
    public void addUser(int userId, String name) {
        users.put(userId, name);
    }
}
```

Go 示例

```go
// @AI_COMMIT[ts=2025-11-06 16:15:23]
package main

import (
    "fmt"
)

type UserManager struct {
    users map[int]string
}

func (um *UserManager) AddUser(userId int, name string) {
    um.users[userId] = name
}

func main() {
    um := &UserManager{users: make(map[int]string)}
    um.AddUser(1, "Alice")
    fmt.Println("User added")
}
```



工作流程

```
1. AI 生成代码
   ↓
   自动添加：# @AI_COMMIT[ts=2025-11-06 16:15:23]
   ↓
2. 用户提交代码
   ↓
   git commit & git push
   ↓
3. CI/CD 自动统计
   ↓
   识别 AI 文件 → 统计变更 → 写入数据库
   ↓
4. 完成
```



注意事项

1. 标识永久保留 - 会提交到仓库，不会被清理
2. 时间戳每次更新 - AI 每次修改都要更新为当前上海时间
3. 格式严格 - 必须完全匹配正则
4. 位置固定 - 必须在文件头部



