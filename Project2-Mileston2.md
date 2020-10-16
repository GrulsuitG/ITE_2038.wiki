# 1.프로그램 레이어

[project2.pdf](uploads/da45230a83c42e2d9ab0a729d17b0302/project2.pdf)

# 2. 레이어 역할

BPT의 node와 FILE 에 page_t는 1:1 대응 관계입니다.

>DB 
>
>    > table을 열고 각 테이블의 unique_id를 관리하는 레이어
>    >
>    > BPT로부터 받은 정보를 FILE에 필요한 형식으로 가공 
>    >
>    > FILE로부터 받은 정보를 BPT에 필요한 형식으로 가공 
>
>BPT
>
>    > 데이터 인덱스를 in memory에서 B+tree구조로 구현하는 역할
>  
>FILE
>    >
>    > 실질적으로 데이터를 파일에 쓰고 읽는 역할
>    >

# 3. 구현 함수

## DB

BPT로부터 변경점이 있는 페이지들을 queue구조로 전달받습니다.

queue 구조를 선택한 이유

이미 BPT내에 print를 위해 구현되어 있는 queue를 활용하면 좋을 것이라고 생각했기때문입니다.


1. open_table()

열어야할 테이블 명을 설정해주고 각각에 테이을 연 순서대로 unique id 를 부여해준다.

기존에 파일에 데이터가 있는 경우 데이터를 읽어들여 메모리상에 B+TREE 구조를 만들어 줍니다.
메모리상에 B+TREE 구조를 만드는 이유
B+TREE가 search, insert, delete시간을 줄여주지만 매 연산 수행마다 파일의 B+TREE구조를 다 열어가며 적절한 인덱스를 찾기에는 시간이 많이 들기 때문에 테이블을 처음 열 때 파일의 B+TREE 구조를 메모리상에 올려놓고 이후 변경점이 있는 파일만 찾아가 데이터를 수정해주는 것이 더 빠른 방법이라고 생각했기 때문입니다.

또 이미 테이블이 열려있는 경우 close_table() 함수를 열고 파일 내에 B+TREE구조 와 FREE PAGE LIST에 없는 PAGE들을 FREE PAGE LIST 에 넣어줍니다.

파일 내에 B+TREE구조 와 FREE PAGE LIST에 없는 PAGE가 있는 이유

BPT에서 데이터를 지울 때 노드들이 합쳐지거나 없어지면서, 또 recursive하게 지우는 함수들이 호출되면서 노드 정보가 전달되지 못하는 경우(혹은 제가 완전히 이해하지 못해 생기는 논리적 결함)가 생겼습니다.

일정 크기 이상에 테이블을 만든뒤 랜덤한 키들을 지워가면서 테스트를 해본 결과 그 빈도가 낮은것으로 보아 전체적인 메커니즘을 수정하는 것 보다 close_table()을 이용해 붕 떠버린 페이지들을 다시 FREE PAGE LIST에 넣는 것이 좋은 방향이라고 생각했습니다.

이는 향후 보완할 점 및 제 코드의 한계점 입니다.

2. db_insert, db_delete

BPT에서 변경점이 있는 노드(페이지)들을 queue의 형태로 전달받습니다.

이 후 node->page_t 로 변환해주고 file_write_page() 함수를 호출 해 변경점이 있는 페이지들을 파일에 기록합니다.

insert 할 때 새로 만들어져 page number가 없는 노드 들에게 file_alloc_page()를 통해 page number를 부여합니다. 

delete 할 때 key의 갯수가 0인 노드(페이지)들은 file_free_page()를 통해 FREE PAGE LIST에 넣어줍니다.

3. db_find

insert와 delete와 마찬가지로 BPT를 통해 만들어진 메모리상에 B+TREE 구조에서 해당하는 키에 위치를 찾고 가지고 있는 record를 반환해줍니다.

4. page_to_node, node_to_page

각각 page 와 node를 1:1대응이 되게 변환해줍니다.

5. syncFileAndTree

파일에 있는 정보를 읽어와 인메모리상에 B+TREE를 구현하는 함수.

queue를 이용하여 root page 부터 leaf page까지 차례대로 읽어서 B+TREE구조를 만듭니다.

6. close_table()

프로그램이 종료되기 전에 실행해 파일 내에 B+TREE구조 와 FREE PAGE LIST에 없는 PAGE들을 FREE PAGE LIST에 넣어줍니다.
   
## BPT

기존에 잘만들어진 bpt를 최대한 바꾸지 않는 선에서 disk-based b+tree를 구현하는 것이 저의 목표였습니다.

### insert

insert는 크게 바뀐점 없이 변경사항이 있는 노드들을 큐에 넣고 그 정보를 DB 레이어에 전달합니다.

### delete

delete 역시 변경사항이 있는 노드들을 큐에 넣고 그 정보를 DB 레이어에 전달합니다.

delayed merge를 위해 key의 갯수가 1개 이상 있으면 merge나 redistribute를 하지 않고 놔둡니다.

key의 갯수가 0이 되었을 때는 2가지 경우가 있습니다.

1. 리프노드인경우 or 인터널노드이고 이웃 노드의 키의 갯수가 order미만인 경우

이 경우에는 coalesce_node함수를 호출해 이웃노드와 merge 합니다.

2. 인터널노드이고 이웃 노드의 키가 가득 차있는 경우

이 경우에는 redistribute 함수를 호출해 이웃 노드의 키를 분배합니다.

## FILE

1. file_alloc_page()

free page list 가장 앞에 있는 page number를 리턴해줍니다.

그리고 다음 free page number를 적어줍니다.

이 때 다음 free page number가 0인 경우 파일크기를 확장시켜서 새로운 free page list를 만듭니다.

2.file_free_page()

전달반은 page number를 free page list가장 앞에 놓습니다.

3.file_read_page, file_write_page

정해진 offset에 가서 차례대로 정보를 읽어옵니다.


 