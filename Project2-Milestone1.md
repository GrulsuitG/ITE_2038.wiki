# Call path insert/delete operation

## Insert flow

초기 호출 함수

`insert(root, key, value)`

>중복 검사
>
>1)Tree가 없는 경우
>
>`Start_new_tree(key, record)`
>
>2)Tree가 있는 경우
>
>    >2-A)Leaf의 공간 O -> `Insert_into_leaf(leaf, key, record)`
>    >
>    >2-B)Leaf의 공간 X -> `insert_into_leaf_after_split(root, leat, key ,record)`
>    >
>    > Split 시 Old leaf 가 왼쪽 new leaf가 오른쪽
>    >
>    >`Insert_into_parent (root, left_node, key ,right_node )`
>    > 
>    > 호출로 parent node 와 child node 간 관계 정리
>    >    > 2-B.1)New root 인 경우
>    >    >
>    >    > `Inert_into_new_root(left_node, key, right)`
>    >    >
>    >    > 2-B.2)Parent의 공간 O
>    >    >
>    >    > `Insert_into_node(root, node, left_index, key ,right_node)`
>    >    >
>    >    > 2-B.3)Parent의 공간 X
>    >    >
>    >    > `Insert_into_node_after_splitting(root, old_node, left_index, key, right)`
>    >    > 
>    >    > 역시 old node가 왼쪽 new node 가 오른쪽
>    >    > 
>    >    > `Insert_into_parent` 호출로 부모 만들기
>    >    >

## delete flow


초기 호출 함수

`delete(root, key)`

> 해당하는 key 와 record 탐색
>
> `delete_entry(root, node, key, record)`
>
>    > 먼저 `remove_entry_from_node(node, key, record)` 를 호출해
>    > 해당하는 키를 가진 노드에서 키를 삭제
>    >
>    > 1)root node에서 지워질 때 -> `adjust_root(root)`
>    >
>    >    >1-A) root가 empty가 아닌 경우 root 를 유지
>    >    >
>    >    >1-B) root가 empty인 경우
>    >    >    > 1-B.1) child가 있을 때 child에 제일 첫번째가 루트가 된다.
>    >    >    >
>    >    >    > 1-B.2) child가 없을 때 전체 tree가 empty
>    >
>    > 2)root node가 아닌 노드에서 지워질 때
>    >
>    > minimum 보다 많은 key를 가지면 현상유지
>    >
>    > minimum 보다 적은 key를 갖는다면
>    >
>    > `colaescence(root, node, neighbor, neighbor_index, k_prime)`//k_prime 은 부모 노드에 적절한 키
>    > 
>    > or 
>    >
>    > `redistribution(root, node, neighbor, neighbor_index, k_prime_index, k_prime)`

# Detail flow Split & Merge

먼저 삭제를 진행한 노드가 가지는 키의 최소 개수를 설정하는데

min_key = 

1) 리프노드인 경우 `ceiling((order-1)/2)`

2) 리프노드가 아닌 경우 `ceiling((order)/2) -1`

자신의 왼쪽 노드 (만약 제일 왼쪽인 경우라면 오른쪽 노드) -> neighbor 를 찾는 과정을 수행한다.

capacity =

1) 리프노드인 경우 order

2) 리프노드가 아닌 경우 order-1

이 때 삭제하는 노드의 키의 개수 < min_key 이면 

Coalescse 혹은 Redistribute를 결정한다.

## `Coalesce_nodes(root, node, neighbor, neighbor_index, k_prime)`

`neighbor->key_num + node->key_num < capacity` 인 경우에 수행 된다

가장 먼저  삭제를 수행한 노드와 이웃 노드의 순서를 정렬시킨다.
-> neighbor , node 순서가 되도록.

1) 삭제를 진행한 노드가 리프노드가 아닌 경우

neighbor 노드 빈칸에 삭제를 진행한 노드의 내용과 포인터를을 복사해 넣는다

삭제를 진행한 노드의 child 노드들의 parent를 nighbor 노드로 수정해준다.

2) 삭제를 진행한 노드가 리프토드인 경우

neighbor 노드 빈칸에 삭제를 진행한 노드의 내용과 포인터를을 복사해 넣는다

노드의 마지막 포인터를 삭제를 진행한 노드의 right sibling 을 가르킨다.

이후 삭제를 진행한 노드의 메모리를 해제해주면서 마무리.

## `redistribute_nodes(root, node, neighbor, neighbor_index, k_prime_index, k_prime)`

> 1) 삭제를 진행한 노드의 왼편에 neighbor 노드가 있는 경우
>
>  neighbor node 가장 오른쪽에 있는 key를 node의 가장 오른쪽으로 옮겨간다.
> 리프노드가 아니면 키보다 하나 많은 포인터가 child들을 가리키고 있으므로 해당 노드의 pointer[num_key]를 [num_key+1]로 옮겨준다
>    
>    > 1-A) 리프노드가 아닌경우
>    > nighbor node의 가장 오른쪽 key가 나타내는 포인터를 node 가장 왼쪽으로 옮긴 후
>    >
>    > 해당 key의 child->parent를 조정
>    > 해당 key를 가리키고 있던 parent의 key 주소를 node로 옮겨온다.
>    >
>    > 1-B) 리프노드인 경우
>    > nighbor node의 가장 오른쪽 key 를 node 가장 왼쪽으로 옮긴 후
>    > 해당 key를 가리키고 있던 parent의 key 주소를 node로 옮겨온다.
>
> 2) 삭제를 진행한 노드가 가장 왼편 노드인 경우
>    >
>    > 1-A) 리프노드인 경우
>    > neighbor node의 가장 왼쪽 key 를 node 가장 왼쪽으로 옮긴 후
>    > 해당 key를 가리키고 있던 parent의 index를 neighbor node의 두번째 값으로 옮겨준다.

>    > 1-B) 리프노드가 아닌 경우
>    > neighbor node의 가장 왼쪽 key 를 node 가장 오른쪽으로 옮긴 후
>    >
>    > 해당 key의 child->parent를 조정
>    > 해당 key를 가리키고 있던 parent의 pointer를 neighbor node의 두번째 값으로 바꿔준다.
>    > 다음 neighbor 노드를 compact하게 조정.
>    >
>  node 와 neighbor의 key 개수를 변경해준다.

# naive design or modification for on-disk b+tree

## open_table
open_table은 data를 담을 파일을 호출하거나 없다면 만드는 함수이다.
처음 파일을 만들었다면 헤더페이지를 초기화하는 부분을 만들고 unique_id를 부여해야 한다.
1) 0~7B free_page number 쓸 수 있는 다음 free_page주소를 가리켜야 한다. 
이 때 두 가지 방법을 사용할 수 있을 것 같다.
> 1-1) 파일크기를 400KB 혹은 4MB 정도로 고정해서 만들고 header_page를 제외한 나머지 부분을 free_page로 초기화 하는 방법.
>    > 장점 : 구현 및 초기화가 용이
>    > 단점 : 고정된 크기가 넘어가는 데이터를 담아야 하는 경우 파일을 변경해야하는 불편함 -> 전체적으로 b+tree구조가 깨질 수 있다.
> 1-2) 처음 초기화 할 때 free_page 의 개수를 정해놓고 free_page를 다쓰면 더 할당하는 방법
>    > 장점 : 한가지 자료에 관해서 크기 제한 없이 한 파일에 담을 수 있고 B+tree의 구조를 유지 가능.
>    > 단점 : 구현이 어려울 것 같다.

2) 8~15B root_page number 처음 만들었을 땐 leaf or internal page가 없으므로 NULL 값 or 0으로 초기화 후 이후 레코드가 생기면 할당해준다.

3) 16~23B number of pages Haeder page + free page 수를 할당해준다.

이후 나머지 24~4095B 까지는 빈공간으로 만들어준다.

## db_insert(key, value)

1) 사용 되는 record는 8B key 와 120B value로 이루어져있기 때문에
In-Memory상에서 읽어서 사용할 기존에 있던 struct record 를 
int64_t key와
char value[30](char 4B * 30 = 120B)
으로 변경 해준다.

2)처음 insert를 하면 leaf page가 만들어지고 이를 header page의 root page num 부분에 입력해주어야 한다.

3)insert를 계속하다보면 leaf page 의 order(32)를 넘어가면 split을 해주고 internal page 를 만들어야 한다.
이 때 internal page의 order는 249로 기존의 bpt 소스코드에서는 internal node 와 leaf node 의 order가 같았다.
따라서 insert_into_leaf로 가는 함수와 insert_into_node or insert_into_parent 의 함수를 적절히 변형하여 페이지 종류의 따라 order를 다르게 활용하는 시스템을 만들어야한다.


  