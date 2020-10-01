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
>    > minimum 보다 적은 key를 갖는다면
>    >
>    > `colaescence(root, node, neighbor, neighbor_index, k_prime)`//k_prime 은 부모 노드에 적절한 키
>    > 
>    > or 
>    >
>    > `redistribution(root, node, neighbor, neighbor_index, k_prime_index, k_prime)`

# Detail flow Split & Merge

## Merge

coalesce_nodes 함수가 호출 되는 경우

먼저 기준인 노드가 가지는 키의 최소 개수를 설정하는데

min_key = 

1) 리프노드인 경우 `ceiling((order-1)/2)`

2) 리프노드가 아닌 경우 `ceiling((order)/2) -1`

이 때 삭제하는 노드의 키의 개수 < min_key 이고

자신의 왼쪽 노드 (만약 제일 왼쪽인 경우라면 오른쪽 노드) -> neighbor

`neighbor->key_num + node->key_num < capacity` 인 경우에 수행 된다

이 때 capacity =

1) 리프노드인 경우 order

2) 리프노드가 아닌 경우 order-1

