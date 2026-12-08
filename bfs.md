# bfs
## bfs(너비 우선 탐색)는 시작 노드에서 가까운 노드부터 차례대로 탐색하는 알고리즘이다
## 파이썬에서는 보통 큐(Queue)를 구현해 사용한다
# dfs 와의 순서차이

## dfs
<img width="2000" height="2000" alt="image" src="https://github.com/user-attachments/assets/735f0ef8-e209-4bd3-9b68-4d439fb606af" />

## bfs
<img width="2000" height="2000" alt="image" src="https://github.com/user-attachments/assets/2ea0f8de-a490-43d7-a38e-fbfda02fd3c9" />

# 기본 문법
from collections import deque : 함수 로드
q = deque() : 큐 생성
q.append(x) : 끝에 데이터 추가
q.popleft() : 맨 앞 데이터 빼기
