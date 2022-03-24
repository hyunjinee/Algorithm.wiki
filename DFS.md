## Depth First Search

- 깊이 우선 탐색은 루트 노드 (혹은 다른 임의의 노드)에서 시작해서 다음 분기(branch)로 넘어가기 전에 해당 분기를 완벽하게 탐색하는 방법
- 미로를 탐색할 때 한 방향으로 갈 수 있을 때까지 계속 가다가 더 이상 갈 수 없게 되면 다시 가장 가까운 갈림길로 돌아와서 이곳으로부터 다른 방향으로 다시 탐색을 진행하는 방법과 유사
- 넓게(wide)하게 탐색하기 전에 깊게(deep) 탐색
- 전위, 중위, 후위 순회는 모두 DFS의 한 종류
- 어떤 노드를 방문 했는지 방문 여부를 반드시 검사해야한다. -> 검사하지 않으면 무한루프에 빠질 수 있다.
- 순환 호출을 이용해서 구현
- 명시적인 스택을 사용해 구현

## DFS Flow
```
1. 시작노드에서 출발시 시작노드를 방문처리
2. 0(시작노드)에 인접한 노드들 중 방문하지 않은 노드를 선택
3. 노드가 존재하지 않으면 탐색 종료
4. 방문하지 않은 노드가 있다면 그 노드를 시작 노드로 해서 다시 DFS.
5. 탐색이 끝나면 다시 시작노드에 인접한 노드들 중 방문하지 않는 노드를 찾는다.
6. 방문하지 않은 노드가 없다면 종료하고 있다면 그 노드를 시작 노드로 하여 다시 DFS를 진행한다.
```

![image](https://user-images.githubusercontent.com/63354527/159882492-47bce41d-2883-4c32-b3a8-427e41b2d796.png)

## JavaScript stack을 이용한 구현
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

const DFS = (graph, startNode) => {
  const visited = []; // 탐색을 마친 노드들
  let needVisit = []; // 탐색해야할 노드들

  needVisit.push(startNode); // 노드 탐색 시작

  while (needVisit.length !== 0) { // 탐색해야할 노드가 남아있다면
    const node = needVisit.shift(); // queue이기 때문에 선입선출, shift()를 사용한다.
    if (!visited.includes(node)) { // 해당 노드가 탐색된 적 없다면
      visited.push(node); 
      needVisit = [...graph[node], ...needVisit];
    }
  }
  return visited;
};

console.log(DFS(graph, "A"));
// ["A", "B", "D", "E", "F", "C", "G", "H", "I", "J"]
```
