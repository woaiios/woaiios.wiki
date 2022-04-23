https://leetcode-cn.com/problems/min-cost-to-connect-all-points
```python3
class Solution:
    def __init__(self):
        # 初始化 root 節點，自己的 root 結點是自己。
        self.parents = list(range(10001))
    
    # 并查集之找root結點
    def find(self, x: int):
        if x == self.parents[x]:
            return x
        else:
            # 壓縮路徑，*重要優化，否則超時。*
            self.parents[x] = self.find(self.parents[x])
            return self.parents[x]
    
    # 并查集之合并兩個結點
    def union(self, u: int, v: int):
        # 把 u 合并到 v 的 root 結點上。
        self.parents[u] = self.find(v)

    def minCostToSupplyWater(self, n: int, wells: List[int], pipes: List[List[int]]) -> int:
        cost = 0
        
        # 無中生有一個水庫
        #for i in range(len(wells)):
            #pipes.append([0, i+1, wells[i]])
        
        # 最小生成樹，克魯斯算法（按邊的重量從小到大排列）
        pipes = sorted(pipes, key=lambda x: x[2])
        for i in range(len(pipes)):
            p = pipes[i]
            up = self.find(p[0])
            vp = self.find(p[1])
            
            # 如果兩個結點的 root 結點相同，則表示這兩個結點已經合并了。
            if up == vp:
                continue
            self.union(up, vp)
            cost += p[2]
        return cost

    def minCostConnectPoints(self, points: List[List[int]]) -> int:
        pipes = []
        for i in range(len(points) - 1):
            for j in range(i + 1, len(points)):
                # xi - xj| + |yi - yj|
                val = abs(points[i][0] - points[j][0]) + abs(points[i][1] - points[j][1])
                pipes.append([i, j, val])
        #wells = [1e9] * len(points)
        # 不用打打井
        return int(self.minCostToSupplyWater(0, [], pipes))
```