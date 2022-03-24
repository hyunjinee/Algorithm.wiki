# Breadth First Search
- 너비 우선 탐색은 시작 노드로부터 가까운 노드를 먼저 탐색하는 방법이다. 
- 깊게(deep) 탐색하기 전에 넓게(wide) 탐색한다.
- 두 노드사이의 `최단경로` 혹은 임의의 경로를 찾고 싶을 때 이 방법을 선택한다.
- BFS는 방문한 노드를 차례로 저장한 후 꺼낼 수 있는 queue(큐) 자료 구조를 이용한다.

## BFS Flow
```
1. 시작노드를 방문 (아래 예에서는 0을 방문)
2. 시작 노드와 인접한 노드를 큐에 삽입 
3. 큐는 First in First out 구조이므로 시작노드에 인접한 노드 모두 방문
4. 방문하면서 그 노드와 인접한 다음 노드를 큐에 삽입 (방문하지 않은 노드만)
5. 모든 노드 방문시 탐색 종료
```
![image](https://user-images.githubusercontent.com/63354527/159880137-91402060-7355-4a92-8333-685933fa712b.png)

![image](https://user-images.githubusercontent.com/63354527/159880727-8206cb90-8c27-47c5-9da4-7d3a4a69e501.png)

## JavaScript 구현

```js
const graph = {
  A: ["B", "C"],
  B: ["A", "D"],
  C: ["A", "G", "H", "I"],
  D: ["B", "E", "F"],
  E: ["D"],
  F: ["D"],
  G: ["C"],
  H: ["C"],
  I: ["C", "J"],
  J: ["I"]
};

const BFS = (graph, startNode) => {
  const visited = []; // 탐색을 마친 노드들
  let needVisit = []; // 탐색해야할 노드들

  needVisit.push(startNode); // 노드 탐색 시작

  while (needVisit.length !== 0) { // 탐색해야할 노드가 남아있다면
    const node = needVisit.shift(); // queue이기 때문에 선입선출, shift()를 사용한다.
    if (!visited.includes(node)) { // 해당 노드가 탐색된 적 없다면
      visited.push(node); 
      needVisit = [...needVisit, ...graph[node]];
    }
  }
  return visited;
};

console.log(BFS(graph, "A"));
// ["A", "B", "C", "D", "G", "H", "I", "E", "F", "J"]
```

