# 对抗性测试模式

用下列模式尽量搞坏功能。对你测试的每个可交互元素都应用它们。

### 表单 — 尽量搞坏

```bash
# 空提交
browse snapshot                          # 之前：记下表单字段
browse click @submit-ref                 # 动作：空表单提交
browse snapshot                          # 之后：应出现错误提示

# 长输入（500+ 字符）
browse fill "#name" "aaaa....(500 chars)"
browse snapshot                          # 检查：布局是否崩？文字是否截断？

# 特殊字符
browse fill "#name" "<script>alert('xss')</script>"
browse fill "#email" "'; DROP TABLE users;--"
browse snapshot                          # 检查：输入是否净化？是否未渲染原始 HTML？

# 快速连点提交
browse click @submit-ref
browse click @submit-ref                 # 立即连点两次
browse snapshot                          # 检查：是否只处理了一次提交？
```

### 模态框 — 测完整生命周期

```bash
browse snapshot                          # 之前：树中无对话框

# 打开
browse click @trigger-ref
browse snapshot                          # 之后：应出现 dialog 元素
# 断言：树中存在 dialog 角色

# Escape 关闭
browse press Escape
browse snapshot                          # 之后：对话框应消失
# 断言：树中移除 dialog 角色

# 再打开并取消
browse click @trigger-ref
browse snapshot                          # 对话框存在
browse click @cancel-ref
browse snapshot                          # 对话框消失

# 再打开并确认
browse click @trigger-ref
browse snapshot                          # 对话框存在
browse click @confirm-ref
browse snapshot                          # 对话框消失 + 副作用已发生
```

### 导航 — 验证路由

```bash
browse snapshot                          # 之前：记下当前 URL 与内容
browse click @nav-link-ref               # 动作：点导航链接
browse wait load
browse get url                           # 检查 URL 是否变化
browse snapshot                          # 之后：内容应对应目标页
# 对比：标题、页面内容不同

# 后退
browse back
browse get url                           # 应回到原 URL
browse snapshot                          # 内容应与原页一致
```

### 错误态 — 找缺失的设计

```bash
# 进入无数据页面
browse open http://localhost:3000/items
browse snapshot
# 检查：是否有设计的空状态（文案 + CTA）？还是一片空白？

# 不存在的路由
browse open http://localhost:3000/does-not-exist
browse snapshot
# 检查：404 页？还是空白/错误？

# 提交非法数据并看错误恢复
browse fill "#field" "invalid"
browse click @submit-ref
browse snapshot
# 检查：错误提示是否有用？是否说明问题？
# 检查：用户输入是否保留？表单是否被清空？
```

### 键盘无障碍 — 不用鼠标能用吗？

```bash
browse open http://localhost:3000/page
browse wait load

# Tab 遍历所有可聚焦元素
browse press Tab
browse eval "JSON.stringify({tag: document.activeElement?.tagName, text: document.activeElement?.textContent?.trim().slice(0,40), role: document.activeElement?.getAttribute('role')})"
# 重复 Tab + eval，直到 activeElement 回到 BODY
# 检查：每个可交互元素可达？焦点环可见？顺序合理？

# 用键盘激活元素
browse press Enter                       # 应激活当前聚焦按钮
browse snapshot                          # 验证动作已发生
```
