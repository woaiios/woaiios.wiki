### 标准模板

```python3
import heapq
from collections import defaultdict


def dijkstra(num_of_vertex, start_vertex, graph):
    D = [float('INF') for _ in range(num_of_vertex + 1)]
    D[start_vertex] = 0
    visited = [0] * (num_of_vertex + 1)
    min_heap = []
    heapq.heappush(min_heap, (0, start_vertex))

    while min_heap:
        (dist, current_vertex) = heapq.heappop(min_heap)
        visited[current_vertex] = 1
        for neighbor, distance in graph[current_vertex]:
            if visited[neighbor] == 0:
                old_cost = D[neighbor]
                new_cost = D[current_vertex] + distance
                if new_cost < old_cost:
                    heapq.heappush(min_heap, (new_cost, neighbor))
                    D[neighbor] = new_cost
    return D


def to_str(e):
    if e == float('INF'):
        return 'INF'
    else:
        return str(e)


n, m, s = list(map(int, input().split()))
graph = defaultdict(list)
for _ in range(m):
    u, v, w = list(map(int, input().split()))
    graph[u].append((v, w))
    # graph[v].append((u, w)) 如果是无向图， 打开注释。

D = dijkstra(n, s, graph)
print(" ".join(map(to_str, D[:-1])))
```

### 题目
https://leetcode-cn.com/problems/DFPeFJ/
```swift
class Solution {
    func electricCarPlan(_ paths: [[Int]], _ cnt: Int, _ start: Int, _ end: Int, _ charge: [Int]) -> Int {
        // 充电。。。
        let n = charge.count
        // 起点到每个点的最短距离
        var dist = [[Int]](repeating:[Int](repeating:Int(1e9), count:cnt+1), count: n)
        // 图
        var g = [[(Int,Int)]](repeating: [(Int,Int)](), count: n)
        for p in paths {
            // 出发地，     目的地，   距离
            g[p[0]].append((p[1], p[2]))
            g[p[1]].append((p[0], p[2]))
        }
        //最小堆
        let pq = Pq<(Int, Int, Int)>()
        //       （权重， （时间， 出发地， C））
        pq.insert(0, (0, start, 0))
        while pq.count > 0 {
            let n = pq.pop()!
            // 时间， 出发地， 目的地
            let t = n.0, u = n.1, c = n.2
            if t > dist[u][c] {
                continue
            }
            if u == end {
                return t
            }
            // 如果 c 
            if c < cnt {
                let nt = t + charge[u]
                if nt < dist[u][c+1] {
                    dist[u][c+1] = nt
                    pq.insert(nt, (nt, u, c+1))
                }
            }
            // （目的地， 距离） in 出发地
            for (v, w) in g[u] {
                // 更新 u 到 v 的最短距离
                if c >= w && t + w < dist[v][c - w] {
                    dist[v][c - w] = t + w
                    pq.insert((t + w), (t + w, v, c - w))
                }
            }
        }
        return -1  
    }
}

class Pq<E> {
    class PqN<E>: Comparable {
        let p: Int
        let v: E
        init(_ p: Int, _ v: E) {
            self.p = p
            self.v = v
        }
        
        public static func == (_ l: PqN, _ r: PqN) -> Bool {
            return l.p == r.p
        }
        
        public static func < (_ l: PqN, _ r:PqN) -> Bool {
            return l.p < r.p
        }
    }
    
    var pq = [PqN<E>]()
    
    var count:Int {
        pq.count
    }
    
    func insert(_ p:Int, _ o:E) {
        pq.append(PqN(p, o))
        shiftUp(pq.count - 1)
    }
    
    func pop() -> E? {
        if pq.count == 0 {
            return nil
        }
        let ret = pq[0]
        pq.swapAt(0, pq.count - 1)
        pq.removeLast()
        shiftDown(0)
        return ret.v
    }
    
    func shiftDown(_ idx:Int) {
        if idx == pq.count {
            return
        }
        let leftChild = (idx << 1) | 1
        let rightChild = (idx << 1) + 2
        if rightChild < pq.count {
            if pq[leftChild] <= pq[rightChild] && pq[idx] > pq[leftChild] {
                pq.swapAt(leftChild, idx)
                shiftDown(leftChild)
            } else if pq[leftChild] > pq[rightChild] && pq[idx] > pq[rightChild] {
                pq.swapAt(rightChild, idx)
                shiftDown(rightChild)
            }
        } else if leftChild < pq.count {
            if pq[idx] > pq[leftChild] {
                pq.swapAt(leftChild, idx)
                shiftDown(leftChild)
            }
        }
    }
    
    func shiftUp(_ idx: Int) {
        if idx == 0 {
            return
        }
        let p = (idx - 1) >> 1
        if pq[p] > pq[idx] {
            pq.swapAt(p, idx)
            shiftUp(p)
        }
    }
}
```