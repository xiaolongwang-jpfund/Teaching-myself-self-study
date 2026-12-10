# 为什么从函数开始？

**从小入手，从细微处着眼**，从来都是最好的自学方法。
因此，从函数开始的原因，就是函数能够满足**从细微处着眼，从小入手**的要求，理由是：

- 函数完成一个功能；
- 函数只完成一个功能；
- 函数没有任何错误地只完成一个功能……

## 养成看代码、抄代码的习惯

[这是一个看代码、抄代码的好网站，我要全部看完、抄完](https://github.com/python/cpython/tree/3.6/Tools/demo)，以下的代码是必须完成的作业:

1. `beer.py` Well-known programming example: Bottles of beer.
2. `eiffel.py` Python advanced magic: A metaclass for Eiffel post/preconditions.
3. `hanoi.py` Well-known programming example: Towers of Hanoi.
4. `life.py` Curses programming: Simple game-of-life.
5. markov.py Algorithms: Markov chain simulation( /ˌsɪm.jəˈleɪ.ʃən/，模拟、模仿)
6. `queens.py` Well-known programming example: N-Queens problem.

```python
#!/usr/bin/env python3

"""
A Python version of the classic "bottles of beer on the wall" programming example.

By Guido van Rossum, demystified after a version by Fredrik Lundh.
"""

import sys

n = 100
if sys.argv[1:]:
    n = int(sys.argv[1])

def bottle(n):
    if n == 0: return "no more bottles of beer"
    if n == 1: return "one bottle of beer"
    return str(n) + " bottles of beer"

for i in range(n, 0, -1):
    print(bottle(i), "on the wall,")
    print(bottle(i) + ".")
    print("Take one down, pass it around,")
    print(bottle(i-1), "on the wall.")  # 2026年12月10日，看完抄完。
```