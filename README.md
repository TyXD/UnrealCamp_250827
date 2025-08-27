# [내일배움캠프] 스택, 큐, 트리 개념 및 탐색

## 학습 키워드

>## 스택

>## 큐

>## 트리

## 학습 내용

## 스택

스택은 가장 최근에 넣은 원소가 가장 먼저 나오는 LIFO(Last In First Out) 구조입니다.

즉, 스택을 활용하는 문제는 가장 최근에 넣은 원소를 사용하는 환경이 주어집니다.

### 스택의 예시

>### 뒤로 가기

인터넷 브라우저나 파일 탐색기의 뒤로가기 기능은 현재 위치를 방문하기 전

가장 최근에 방문한 위치로 이동하는 기능입니다.

이를 스택을 활용하면 쉽게 구현할 수 있습니다.

```cpp

#include <iostream>
#include <stack>
#include <string>
using namespace std;

int main() {
    stack<string> history;
    
    // 방문한 위치
    history.push("A");
    history.push("B");
    history.push("C");

    // 현재 위치
    cout << "현재 위치: " << history.top() << endl;
    
    // 뒤로 가기 (C → B)
    history.pop();
    cout << "뒤로 가기 후 현재 위치: " << history.top() << endl;

    return 0;
}

/*
출력결과
현재 위치: C
뒤로 가기 후 현재 위치: B
*/
```

>### 함수 호출

함수의 호출 과정도 스택으로 표현할 수 있습니다.

main 함수에서 A 함수를 호출하고, A 함수에서 B 함수를 호출하는 코드입니다.

스택은 후입선출(LIFO)의 방식이기에, B 함수가 종료되면 자신을 호출한 A함수로 돌아갑니다.

```cpp

// 목적: 함수 호출 구조 자체가 스택임을 보여줌
// 동작: 각 함수가 호출되면 "호출됨", 종료 시 "종료됨" 출력하여 LIFO 구조 학습

#include <iostream>
using namespace std;

void B() {
    cout << "B 함수 호출됨" << endl;
    // 실제 동작 없음
    cout << "B 함수 종료됨" << endl;
}

void A() {
    cout << "A 함수 호출됨" << endl;
    B();
    cout << "A 함수 종료됨" << endl;
}

int main() {
    cout << "main 함수 호출됨" << endl;
    A();
    cout << "main 함수 종료됨" << endl;
    return 0;
}

/*
출력결과
main 함수 호출됨
A 함수 호출됨
B 함수 호출됨
B 함수 종료됨
A 함수 종료됨
main 함수 종료됨
*/
```

### 스택의 ADT(Abstract Data Type)

자료형의 구조와 동작을 인터페이스 수준에서 정의한 추상적인 개념입니다.

ADT의 목적은 구체적인 구현보다는 스택의 전체적인 구조와 동작 방식을 

개발자가 파악하는데 중점을 두고 있습니다.

| 구분 | 정의 | 설명 |
| --- | --- | --- |
| 연산 | boolean isFull() | 스택에 들어 있는 데이터 개수가 maxsize인지 확인하여 boolean 값을 반환합니다. 가득 차 있으면 true, 아니면 false입니다. |
| 연산 | boolean isEmpty() | 스택에 들어 있는 데이터가 하나도 없는지 확인하여 boolean 값을 반환합니다. 데이터가 하나라도 있으면 false, 없으면 true입니다. |
| 연산 | void push(ItemType item) | 스택에 데이터를 추가합니다. |
| 연산 | ItemType pop() | 스택에서 최근에 추가된 데이터를 제거하고, 그 데이터를 반환합니다. |
| 상태 | int top | 스택에서 최근에 추가된 데이터의 위치를 기록합니다. |
| 상태 | ItemType data[maxsize] | 스택의 데이터를 관리하는 배열입니다. 최대 maxsize개의 데이터를 저장할 수 있습니다. |

### STL의 스택

C++에서는 이러한 스택의 동작을 <stack> 헤더를 통해 자료구조로 제공하고 잇습니다.

다만 C++스택은 pop 메서드가 값을 반환하지 않아, top 메서드를 통해 가장 최근의 원소값을 알 수 있습니다.

| **함수 이름** | **동작** | **간단한 예시(인자가 있으면 설명)** | **시간 복잡도(변수 설명 포함)** |
| --- | --- | --- | --- |
| stack::top() | top 요소 접근 | 해당 없음 | O(1) |
| stack::empty() | 스택이 비어 있는지 확인 | 해당 없음 | O(1) |
| stack::size() | 스택 내 요소 개수 반환 | 해당 없음 | O(1) |
| stack::push() | top에 요소 삽입 | s.push(value); | O(1) |
| stack::pop() | top 요소 제거 | 해당 없음 | O(1) |
| stack::push_range() | top에 범위 내 요소 삽입 | s.push_range(first, last); (반복자 first와 last로 정의된 범위) | O(N) (N은 삽입되는 요소 수) |

## 큐

큐는 대기열을 의미하며, 먼저 들어간 데이터가 먼저나오는

선입선출(FIFO, First In First Out) 방식의 자료구조입니다.

큐는 push로 데이터를 삽입하고, pop으로 데이터를 꺼내는데

이는 스택과 이름은 같지만 실제로 작용되는 방식은 반대에 가깝습니다.

### 큐의 예시

>### 공용 프린터

여러 PC가 하나의 프린터에 연결되어 있을 때, 프린터는 

먼저 작업을 요청한 순서대로 출력합니다.

```cpp

// 목적: 여러 대의 PC에서 프린터에 인쇄 요청이 들어오면, 요청한 순서대로 출력하는 시뮬레이션
#include <iostream>
#include <queue>
#include <string>
using namespace std;

int main() {
    queue<string> printQueue;

    // 인쇄 요청
    printQueue.push("PC-B");
    printQueue.push("PC-C");
    printQueue.push("PC-A");

    // 인쇄 작업 처리
    while (!printQueue.empty()) {
        cout << "Printing job from " << printQueue.front() << endl;
        printQueue.pop();
    }

    return 0;
}

/*
출력결과
Printing job from PC-B
Printing job from PC-C
Printing job from PC-A
*/
```

### 큐의 ADT(Abstract Data Type)

| 구분 | 정의 | 설명 |
| --- | --- | --- |
| 연산 | boolean isFull() | 큐에 들어 있는 데이터 개수가 maxsize인지 확인해 boolean값을 반환합니다. |
| 연산 | boolean isEmpty() | 큐에 들어 있는 데이터가 하나도 없는지 확인해 boolean값을 반환합니다. |
| 연산 | void push(ItemType item) | 큐에 데이터를 푸시합니다. |
| 연산 | ItemType pop() | 큐에서 처음에 푸시한 데이터를 삭제하고, 그 데이터를 반환합니다.(삭제하기전 백업이 필요) |
| 상태 | int front | 큐에서 가장 마지막에 팝한 위치를 기록합니다. |
| 상태 | int rear | 큐에서 최근에 푸시한 데이터의 위치를 기록합니다. |
| 상태 | ItemType data[maxsize] | 큐의 데이터를 관리하는 배열입니다. 최대 maxsize개의 데이터를 관리합니다. |


### STL의 큐

STL의 queeue는 front() 메서드를 통해 큐의 맨 앞 요소를 읽거나 수정할 수 있습니다.

| 함수 이름 | 동작 | 간단한 예시(인자가 있으면 설명) | 시간 복잡도(변수 설명 포함) |
| --- | --- | --- | --- |
| queue::front() | front 요소 접근 | 해당 없음 | O(1) |
| queue::empty() | 소트에 바이 있는지 확인 | 해당 없음 | O(1) |
| queue::size() | 큐 내 요소 개수 반환 | q.push(value); | O(1) |
| queue::push() | rear에 요소 삽입 | q.push(value); | O(1) |
| queue::pop() | 큐에 범위 내 요소 삽입 | q.push_range(first, last); | O(1) |
| queue::push_range() | 큐에 범위 내 요소 삽입 | q.push_range(first, last); | O(N) (N은 삽입되는 요소 수) |

## 트리

트리는 데이터를 계층적인 방식으로 조직하고 관리하는 비선형 자료구조입니다.

이는 배열, 스택, 큐와 같은 선형 자료구조가 데이터를 순차적으로 저장하는거와 달리

각 데이터(노드) 간에 부모-자식 관계를 기반으로 한 계층 구조를 형성합니다.

트리는 일반적으로 루트 노드에서 시작하여, 간선을 통해

자식 노드로 확장되는 구조이다. 이는 마치 나무를 거꾸로 뒤집은 형태와 유사합니다.

### 트리의 구성 요소

>### 노드

트리를 구성하는 요소 데이터 입니다.

>### 간선

노드와 노드 사이를 이어주는 선을 간선이나 에지라고 합니다.

트리의 겨우 모든 노드간 간선은 단방향 간선으로 연결되어 있고

루트 노트까지의 경로는 단 하나뿐입니다.

>### 레벨

루트 노드에서 특정 노드까지 거쳐가는 최소한의 간선의 수를 의미합니다.

>### 부모 / 자식 노드

하나의 간선으로 직접 연결된 노드들을 서로 부모-자식 관계라고 이야기합니다.

보통 아래에 있는 노드를 자식 노드라고 하고, 위에 있는 부분을 부모 노드라고 합니다.

>### 형제 노드

부모가 타은 노드를 형제 노드라고 합니다.

>### 루트 노드

노드 중 가장 최상위에 있는 노드를 루트 노드라고 합니다.

>### 리프 노드

자식 노드가 없는 노드를 리프 노드라고 합니다.

>### 차수

특정 노드에서 아래로 향하는 간선의 개수입니다.


### 트리의 구현

>### 배열로 구현

```cpp
// 배열로 구성된 이진 트리에서 부모-자식 관계를 출력하는 예제
// - 인덱스 1부터 시작
// - 왼쪽 자식: index * 2
// - 오른쪽 자식: index * 2 + 1

#include <iostream>
using namespace std;

int main() {
    const int SIZE = 16;
    int tree[SIZE] = {0};

    // 트리 구성
    tree[1] = 1;  // 루트
    tree[2] = 2;
    tree[3] = 3;
    tree[4] = 4;
    tree[5] = 5;
    tree[6] = 6;
    tree[7] = 7;

    // 부모-자식 관계 출력
    for (int i = 1; i < SIZE; ++i) {
        if (tree[i] != 0) {
            int left = i * 2;
            int right = i * 2 + 1;

            cout << "부모 노드 (" << tree[i] << "): ";
            if (left < SIZE && tree[left] != 0)
                cout << "왼쪽 자식 -> " << tree[left] << " ";
            if (right < SIZE && tree[right] != 0)
                cout << "오른쪽 자식 -> " << tree[right];
            cout << endl;
        }
    }

    return 0;
}

/*
출력결과:
부모 노드 (1): 왼쪽 자식 -> 2 오른쪽 자식 -> 3
부모 노드 (2): 왼쪽 자식 -> 4 오른쪽 자식 -> 5
부모 노드 (3): 왼쪽 자식 -> 6 오른쪽 자식 -> 7
부모 노드 (4): 
부모 노드 (5): 
부모 노드 (6): 
부모 노드 (7): 
*/
```
		- 루트 노드는 배열의 인덱스 1
		- 자식 노드는 왼쪽 부모 *2, 오른쪽 부모 *2 +1

>### 인접리스트로 구현

```cpp
// 목적: 인접 리스트 방식으로 트리를 표현하고 출력하는 예제 (노드 추가 버전)
// 동작: 각 노드는 자식 노드를 리스트로 저장하며, 출력 시 부모 -> 자식 관계를 보여줌

#include <iostream>
#include <vector>
using namespace std;

int main() {
    int n = 9; // 노드 개수 (0부터 8까지 총 9개 노드)
    vector<vector<int>> tree(n);

    // 트리 간선 정보 추가 (0을 루트로 가정)
    tree[0].push_back(1);
    tree[0].push_back(2);
    tree[1].push_back(3);
    tree[1].push_back(4);
    tree[2].push_back(5);
    tree[2].push_back(6);
    tree[3].push_back(7);
    tree[4].push_back(8);

    // 트리 출력
    for (int i = 0; i < n; ++i) {
        cout << i << " -> ";
        for (int child : tree[i]) {
            cout << child << " ";
        }
        cout << endl;
    }

    return 0;
}

/*
출력결과
0 -> 1 2 
1 -> 3 4 
2 -> 5 6 
3 -> 7 
4 -> 8 
5 -> 
6 -> 
7 -> 
8 -> 
*/
```

### 순회

트리 순회란 트리에 존재하는 모든 노드를 빠짐없이 한 번씩 방문하는 과정을 의미합니다.

트리 순회 방식에는 대표적으로 전위, 중위, 후위 순회가 있습니다.

이 세 가지 방식은 부모 노드를 언제 방문하느냐에 따라 구분됩니다.

>### 전위 순회

각 노드를 방문할때 부모 노드를 먼저 방문하면 전위 순회라고 합니다.

부모 -> 왼쪽 자식 -> 오른쪽 자식 순서대로 순회합니다.

```cpp

// 목적: 인접 리스트 방식으로 구성된 트리에서 전위 순회를 수행하는 예제
// 동작: 전위 순회 방식 (부모 → 왼쪽 자식 → 오른쪽 자식)으로 트리 노드를 출력

#include <iostream>
#include <vector>
using namespace std;

vector<vector<int>> tree(100);

void preorder(int node) {
    cout << node << " ";             // 1. 부모 방문
    for (int child : tree[node]) {   // 2. 자식들 순서대로 순회
        preorder(child);
    }
}

int main() {
    int n = 7;
    tree[0] = {1, 2};  // 0 -> 1, 2
    tree[1] = {3, 4};  // 1 -> 3, 4
    tree[2] = {5, 6};  // 2 -> 5, 6

    preorder(0); // 루트부터 시작

    return 0;
}

/*
출력결과:
0 1 3 4 2 5 6
*/

```

>### 중위 순회

중위 순회는 이진 탐색 트리에서 정렬된 순서대로 값을 추출할 때 사용됩니다.

각 노드를 방문할때 왼쪽 자식 노드 -> 부모 노드 -> 오른쪽 자식 노드 순으로 방문합니다.

```cpp

// 목적: 인접 리스트로 구성된 이진 트리에서 중위 순회를 수행하는 예제
// 동작: 왼쪽 자식 → 부모 → 오른쪽 자식 순서로 노드를 출력

#include <iostream>
#include <vector>
using namespace std;

// 인덱스 기준으로 왼쪽 자식은 [0], 오른쪽 자식은 [1]로 고정
vector<vector<int>> tree(100);

void inorder(int node) {
    if (tree[node].size() > 0)
        inorder(tree[node][0]); // 왼쪽 자식
    cout << node << " ";         // 부모 노드
    if (tree[node].size() > 1)
        inorder(tree[node][1]); // 오른쪽 자식
}

int main() {
    // 트리 구성
    //       0
    //      / \
    //     1   2
    //    / \
    //   3   4
    tree[0] = {1, 2};
    tree[1] = {3, 4};

    inorder(0);

    return 0;
}

/*
출력결과:
3 1 4 0 2
*/
```

>### 후위 순회

후위 순회는 트리를 삭제하거나 트리 구조의 메모리를 해제할 때 사용합니다.

각 노드를 방문할 때, 왼쪽 자식 노드 -> 오른쪽 자식 노드 -> 부모 노드 순으로 방문합니다.

```cpp
// 목적: 인접 리스트로 구성된 이진 트리에서 후위 순회를 수행하는 예제
// 동작: 왼쪽 자식 → 오른쪽 자식 → 부모 순서로 노드를 출력

#include <iostream>
#include <vector>
using namespace std;

vector<vector<int>> tree(100);

void postorder(int node) {
    if (tree[node].size() > 0)
        postorder(tree[node][0]); // 왼쪽 자식
    if (tree[node].size() > 1)
        postorder(tree[node][1]); // 오른쪽 자식
    cout << node << " ";          // 부모
}

int main() {
    // 트리 구성
    //       0
    //      / \
    //     1   2
    //    / \
    //   3   4
    tree[0] = {1, 2};
    tree[1] = {3, 4};

    postorder(0);

    return 0;
}

/*
출력결과:
3 4 1 2 0
*/
```

### 이진 탐색 트리

이진 탐색 트리는 원하는 값을 더 빠르게 찾기 위해

각 노드에 대해 왼쪽 서브 트리에는 더 작은 값,

오른쪽 서브 트리에는 더 큰 값을 저장하는 구조입니다.

### 이진 탐색 트리의 탐색

이진 탐색 트리의 검색도 이진 탐색의 생성과 동일한 규칙을 사용합니다.

즉 현재 노드보다 작은 값을 찾을려면 왼쪽, 큰 값을 찾을려면 오른쪽 노드를 탐색해야 합니다.

이러한 탐색은 전체 노드 중 절반 가까이를 탐색에서 제외할 수 있습니다.

이렇기에 순차 탐색보다 더 적은 평균 탐색 시간 복잡도 O(log n)을 가집니다.


