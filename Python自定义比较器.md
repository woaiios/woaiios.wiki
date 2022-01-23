```python
from queue import PriorityQueue as PQ

class Node(object):
    def __init__(self, val: int, row: int, col: int, dis: int):
        self.val = val
        self.row = row
        self.col = col
        self.dis = dis

    def __repr__(self):
        return f'Node value: {self.val}'

    def __lt__(self, other):
        if self.dis != other.dis:
            return self.dis < other.dis
        else:
            if self.val != other.val:
                return self.val < other.val
            else:
                if self.row != other.row:
                    return self.row < other.row
                else:
                    return self.col < other.col
```