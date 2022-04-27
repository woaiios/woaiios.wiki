```python
from queue import PriorityQueue as PQ

class Node(object):
    def __init__(self, val: int, row: int):
        self.val = val
        self.row = row

    def __repr__(self):
        return f'Node value: {self.val} row: {self.row}'

    def __lt__(self, other):
        return self.val < other.val

    def __eq__(self, other):
        return self.val == other.val

    def __le__(self, other):
        return self.val <= other.val
```