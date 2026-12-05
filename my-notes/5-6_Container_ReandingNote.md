# 第5章第6节：数据容器

## 迭代（Iterate）

**迭代**，简单说就是：**按顺序把一组东西里的元素一个一个取出来处理**。

比如 `names` 里有三个名字：

```python
names = ["Xiaolong", "Frade", "Harry"]
for name in names:
  print(name)
```

这段代码会**迭代**`names`：

1. 第一次取出`"Xiaolong"`，放进`name`，然后显示它。
2. 第二次取出`"Frade"`，放进`name`，显示它。
3. 第三次取出`"Harry"`，放进`"name"`，显示它。
4. 元素取完后，循环结束。
   这里的 `for`循环负责逐个取值；`names`是被迭代的对象，`name`每轮临时代表当前取出的元素。

## 列表（List）

列表是一种**有序**、**可变**的数据容器，可以存放多个元素。
例如：`source = [88, 92, 75]`

- **有序**：列表中的元素有位置，可以用索引访问。
- **可变**：列表创建后可以增加、删除或替换元素。
- **元素可以是不同类型**，但实际使用中，通常让一个列表里的元素类型相近，这样比较容易处理。因此，**数据清洗（data cleaning）**，就是把数据整理成更准确、统一、方便使用的样子。

### 创建列表

`empty = []`
`numbers = [1, 2, 3]`
`letters = list("猫狗")`  # \['猫'，'狗']
`sequence = list(range(1, 4))`  # \[1, 2, 3,]
`range()`产生一个可迭代对象；用`list()`可以把它转换成列表。

### 读取和修改列表中的元素

索引从`0`开始：

`fruits = ['苹果', "香蕉", """橙子"""]`
`fruits[0]`  # '苹果'
`fruits[-1]`  # '橙子'，fruit列表的最后一个元素
`fruits[1]` = "橘子"  # 把索引 1 的元素改成了‘橘子’，也就是将“香蕉”替换成了“橘子”

切片可以取得一部分元素。**切片的结束位置不包含在结果中**：

`fruits[0:2]`  # 从索引 0 到索引 2 之前（不包含索引2）
`fruits[:2]`  # 从开头（索引0含）到索引 2 之前（不包含索引2）
`fruits[1:]`  # 从索引 1（含索引1）到末尾（不含最后一个索引）
`fruits[:]`  # 取得整个列表的浅拷贝

用`del`删除指定索引或切片

```Python
del fruits[0]
del fruits[1:3]
```

### 常用操作

```Python
a = [1, 2]
b = [3, 4]

a + b  # 拼接列表，得到[1, 2, 3, 4]
a * 3  # 重复列表，得到[1, 2, 1, 2, 1, 2]
2 in a  # 检查永胜是否在列表中，返回布尔值 True
len(a)  # 列表长度
min(a)  # 最小值
max(a)  # 最大值
```

列表之间也可以比较。比较时从第一个元素开始，依次比较，直到分出大小或比较完毕。

### 常用方法（Methods）

| 方法              | 用途                      |
| --------------- | ----------------------- |
| a.append(x)     | 在末尾添加一个元素x              |
| a.extend(items) | 把另一组元素逐个添加到末尾           |
| a.insert(i, x)  | 在索引i处插入元素x              |
| a.remove(x)     | 删除第一个值为x的元素             |
| a.pop(i)        | 删除并返回索引为i的元素；省略i时处理末尾元素 |
| a.clear()       | 清空列表                    |
| a.copy()        | 复制列表                    |
| a.reverse()     | 原地反转列表                  |
| a.sort()        | 原地排序列表                  |

`sort()`会直接修改列表，**返回值是 `None`**，所以不要写 `a = a.sort()`。如果要得到排序后的新列表，可以用`sorted(a)`。

## 别名与复制

```Python
a = [1, 2, 3]
b = a
```

`b = a`不会创建新的列表；`a`和`b`指向同一个列表，改其中一个，另一个看到的内容也会变。

`b = a.copy()`
`.copy()`会创建一个新的外层列表，修改`b`的列表元素不会直接改变`a`。

### 列表生成器（List Comprehension）

**列表生成器、列表生成式、列表推导式（List Comprehension）**，可以用一行代码，从一组数据中逐个取出元素、按需处理，再把结果收集成一个新列表。

列表生成器可以用简洁的写法生成新列表：
`squares = [x ** 2 for x in range(5)]`，读作“对`range(5)`中对每个`x`，计算`x ** 2`，把结果收集到新列表`squares`中。

也可以筛选元素：

```Python
evens = [x for x in range(10) if x % 2 == 0]
```

读作：逐个检查`range(10)`中到数，只把偶数放入新列表。

一个实例：

```Python
import random

n = 10

# 生成一个 n 个元素的序列，每个元素是 1～100 之间的随机数

a_list = [random.randrange(1, 100) for i in range(n)]
# for i in range(n)，重复 n 次；random.randrange(1, 100)，每次生成一个随机数；把这些随机数，全部放进 a_list 列表中
print(f'a_list comprehends {len(a_list)} random numbers: {a_list}')

# 从 a_list 里把偶数都挑出来
b_list = [x for x in a_list if x % 2 == 0]
print(f'... and it has {len(b_list)} even numbers: {b_list}')
```

### 用`for`逐个处理列表

```Python
for item in ['苹果', '香蕉', '橙子']:
  print(item)
```

循环每执行一轮，就从列表中取出一个元素，放进`item`，再执行循环体。

**一句话记忆：**

> **列表有顺序、能修改；可以按索引操作，也可以用`for`循环逐个处理。**

## 元组（Tuple)

“**元组**”是*tuple*(/ˈtuːpəl/,a srtucture of data that has sevral parts)在计算机科学里的约定译名。可以把它拆成两层理解：

1. 元组是指一个有固定顺序、通常包含若干项的数据组合。例如：`Python`里的`(1, "a")`。
2. **元**在中文里可表示“项”或“成员”，所以“元组”大致就是“由若干项组成的一组数据”。

### 创建元组

创建一个元组，用圆括号`()`，多个元素之间用逗号`,`隔开；建议**永远不省略圆括号；即便创建单个元素的元组，唯一的元素后面一定要补上一个逗号`,`**。

### 元组的使用

不需要更改元素时，创建Tuple。

## 集合（Set）

集合（Set），**不包含重合元素，无序**。集合分两种：*可变的，Set*；*不可变的，Frozen Set*。

### 创建集合

创建一个集合，用**花括号（brace）`{}`**，把元素括起来，用`,`把元素隔开。创建**空集合**的时候，必须用`set()`函数。

```Python
set1 = {3, 5, 7, 9, 9, 11}  # 集合中有一个相同的元素“9”，因此集合会“自动”去重，只打印一个“9”
print(set1)
```

`{3, 5, 7, 9, 11}`

Set可以用集合推导式（set comprehension）：

```Python
a = "abcdefabcacbdabc"
b = {x for x in a if x not in 'abc'}
b
```

`{'d', 'e', 'f'}`
对集合推导式的解释，可以按顺序读：

1. `for x in a`：逐个取出字符串`a`中的字符，依次赋值给`x`；
2. `if x not in 'abc'`：只保留不属于`'abc'`当中任何一个元素的字符；
3. `b = {x …}`：把保留下来的字符放进集合`b`；同时，**集合会自动去重**。

### 对集合进行操作

数据结构和容器，是对同一事物的两种叫法。也就是说，Data structures 与 Container 同义。

对集合的操作可以用下表进行概括：

| 意义   | 操作符  | Methods                           | Methods相当于          |
| ---- | ---- | --------------------------------- | ------------------- |
| 并集   | `\|` | `set.union(*others)`              | `set \| other \| …` |
| 交集   | `&`  | `set.intersection(*others)`       | `set & other & …`   |
| 差集   | `-`  | `set.difference(*others)`         | `set - other - …`   |
| 对称差集 | `^`  | `set.symmetric_difference(other)` | `set ^ other`       |

主意，并集、交集、差集的 Methods，可以接收多个集合作为参数`(*other)`，但对称差集 Method 只接收一个参数`(other)`。对于集合，推荐更多使用 Methods 让人更易读也更容易被人维护。

### 对集合的逻辑运算

两个集合之间可以进行逻辑比较，返回布尔值。

**set** `==` **other**

> `Ture`: set 与 other 相同

**set `!=` other**

> `True`: set 与 other 不相同

**isdisjoint**(other)

> `True`: set 与 other 非重合；即，`set & other == None`

**is subset**(other), **set `<=` other**

> `True`: set 是 other 的子集

**set `<` other**

> `True`: set 是 other 的真子集，相当于 `set <= other && set != other`

**issuperset(other), set `>=` other**

> `True`: set 是 other 的超集

**set `>` other**

> `True`: set 是 other 的真超集，相当于`set >= other && set != other`

**关于子集、真子集、超集、真超集**

设两个集合 A = {1, 2} 和 B = {1, 2, 3}。

1. **子集（subset）**：A 的两个元素都在 B 中，记作**A ⊆ B**。集合也是自己的子集，所以**A ⊆ A**。
2. **真子集（proper/ˈprɑː.pɚ/ subset)**: A 的每个元素都在 B 中，而且 **A 不等于 B**，记作 **A ⊂ B**。
3. **超集（superset）**：如果 B 包含 A 的每个元素，B 就是 A 的超集，记作 **B ⊇ A**。
4. **真超集（proper superset）**：B 包含 A 的每个元素，而且 **B 不等于 A**，记作 **B ⊃ A**。

   记忆时可以看，“**子**”表示**被包含的一方**：“A 是 B 的子集”；“B 是 A 的超集”。Python 集合里对应的判断方法是 `issubset()` 和 `issuperset()`。

   ### 对集合的更新

   对于集合，有以下更新它自身的 Method：

   **add**(elem)

   > 把 elem 加入集合

**remove**(elem)

> 从集合中删除 elem；如果集合中不包含该 elem，会产生 KeyError 错误。

**discard**(elem)

> 如果该元素存在于集合中，删除它。

**pop**()

> 从集合中随机删除一个元素，并返回删除的元素的值；
> 针对空集合做此操作会产生 KeyError 错误。

**clear**()

> 从集合中删除所有元素。

**set.update**(\*others)，相当于 `set |= other | …`

> 更新 set，加入 others 中的所有元素。

**set.intersection\_update**(\*others)，相当于 `set &= other & …`

> 更新 set，保留同时存在于 set 和所有 others 之中的元素。

**set.difference\_update**(\*others)，相当于 `set -= other | …`

> 更新 set，删除所有在 others 中存在的元素。

**set.symmetric\_difference\_update**(other)，相当于 `set ^= other`

> 更新 set，只保留存在于 set 或 other 中的元素，但不保留同时存在于 set 和 other 中的元素；
> 注意，**该 Method 只接收一个参数**

### 冻结集合

冻结集合（Frozen Set）是**不可变容器**，为节省内存使用而设计。

## 字典（Dictionary）

**映射**（Map）是容器中的单独一类，并且该容器只有一种：**字典**（Dictionary）。

字典里的每个元素，由两部分组成，*key*（键）和 *value*（值），二者由一个`:`冒号组成。
例如：`'Xiaolong:7111'`，这个字典元素，*key*是`Xiaolong`；*value*是`7111`。

字典直接用 *key* 作为索引，并映射与它匹配的 *value*。例如：

```Python
name_and_number = {'Xiaolong':7111}
name_and_number['Xiaolong']

7111
```

### 字典的操作

字典可以生成；元素可以更新、添加、删除；元素可以进行逻辑操作符运算，可以用内建函数操作，也可以用Methods。

## 迭代各种容器中的元素

`for`循环是主要的迭代“工具”。