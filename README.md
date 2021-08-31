## Cleword Blackboard 编写内容语法

内容的整体语法遵循 [YAML](https://learnxinyminutes.com/docs/yaml/)，如果你对 `YAML` 还不是很清楚，建议学习相关知识

## 基础用法

1. 文件开头需要申明该文件使用哪个交互形式，例如课堂: `$schema: Lesson`

### Lesson

main 序列(必须) 是课堂入口

```yaml
$schema: Lesson

main:
  - 写: # 在黑板上写字
  # 这里编写内容...
```

内容可用的语法:

```yaml
- 说: # 要说的话
```

```yaml
- 写:
    文本: # 要写的内容
    标号: # 可选
```

```yaml
- 画:
    地址: # 图片地址
    标号: # 可选
```

```yaml
- 视频:
    地址: # 视频地址
    标号: # 可选
```

```yaml
- 内嵌:
    地址: # 链接
    标号: # 可选
```

```yaml
- 单选:
    标号: # 必填
    问题: # 问题
    选项:
    - case: #选项A
      then： # 可选 选中后执行的语句
        - 写: ...
        - ....

    - case: #选项B
    ....
```

```yaml
- 回答:
    标号: # 必填
    问题: # 问题
    选项:
    - case: #选项A
      then： # 可选 选中后执行的语句
        - 写: ...
        - ....

    - case: #选项B
    ....
```

```yaml
- 同时:
   # 同时做的语句
    - 写: xxxxx
    - 说: xxxxx
    ...
```

```yaml
- 语音:
  地址: # 语音地址
  文本: # 对应的文本
```

```yaml
- 修改:
    标号: # 需要修改的标号
    # 需要修改的项
```

```yaml
- 高亮: # 需要高亮的标号
```

```yaml
- 移除: # 需要移除的项的标号
```

```yaml
- 清除: # left 清除左侧黑板， right 清除右侧黑板， all 清除全部
```

```yaml
- 标题: # 设置标题
```

```yaml
- 左边:
    - 写: xxxx
    ....
# 在黑板左边书写

```

```yaml
- 右边:
    - 写: xxxx
    ....
# 在黑板右边书写
```

```yaml
- 调整: # 左侧黑板的大小
```

### Catalog

课程目录

```yaml
$schema: Catalog

book_name: # 书名

chapter:
  -  # 第一节课
  -  # 第二节课
```

## 高级用法

### Lesson

```yaml
- 匹配:
    - case: #选项A
      then： # 可选 选中后执行的语句
        - 写: ...
        - ....

    - case: #选项B
    ....
```

```yaml
- 标签: #标签名
```

```yaml
- 跳转: #跳转到的标签名
```

```yaml
- 调用: #要调用的序列
```

```yaml
# 将一个值压到栈上
- Push: #要压栈的值
```

```yaml
# 将栈顶的值出栈，放到变量上
- Pop: #变量名
```

可以用 ${} 语法引用变量, 例如

```yaml
- Push: 5
- Pop: n
- 写:
    文本: ${n}
```

会写出 5

可以在文本开头加 $Katex 写公式，例如

```yaml
- 写:
    文本: $Katex 1 的一半是 \frac{1}{2}
```

写公式用 Katex 语法，语法参考 https://katex.org/docs/supported.html
