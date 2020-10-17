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


### 1. open_table()

열어야할 테이블 명을 설정해주고 각각에 테이을 연 순서대로 unique id 를 부여해준다.

기존에 파일에 데이터가 있는 경우 데이터를 읽어들여 메모리상에 B+TREE 구조를 만들어 줍니다.

메모리상에 B+TREE 구조를 만드는 이유

B+TREE가 search, insert, delete시간을 줄여주지만 매 연산 수행마다 파일의 B+TREE구조를 다 열어가며 적절한 인덱스를 찾기에는 시간이 많이 들기 때문에 테이블을 처음 열 때 파일의 B+TREE 구조를 메모리상에 올려놓고 이후 변경점이 있는 파일만 찾아가 데이터를 수정해주는 것이 더 빠른 방법이라고 생각했기 때문입니다. 또한 테이블을 연다라는 의미는 테이블안에 있는 파일의 정보를 메모리가 갖고있는 것 이라고 생각하기 때문입니다.

또 이미 테이블이 열려있는 경우 close_table() 함수를 열고 열려있는 테이블을 정리합니다.

### 2. db_insert, db_delete

BPT에서 변경점이 있는 노드(페이지)들을 queue의 형태로 전달받습니다.

전달받은 노드들을 하나씩 꺼내가면서 node -> page_t 로 변환해주고 file_write_page() 함수를 호출 해 변경점이 있는 페이지들을 파일에 기록합니다.

insert 할 때 새로 만들어져 page number가 없는 노드 들에게 file_alloc_page()를 통해 page number를 부여합니다. 

delete 할 때 key의 갯수가 0인 노드(페이지)들은 file_free_page()를 통해 FREE PAGE LIST에 넣어줍니다.

마지막으로 root node가 달라졌다면 헤더페이지에 root page number를 업데이트 합니다. 

### 3. db_find

insert와 delete와 마찬가지로 BPT를 통해 만들어진 메모리상에 B+TREE 구조에서 해당하는 키에 위치를 찾고 가지고 있는 record를 반환해줍니다.

### 4. page_to_node, node_to_page

각각 page 와 node를 1:1대응이 되게 변환해줍니다.

### 5. syncFileAndTree

파일에 있는 정보를 읽어와 인메모리상에 B+TREE를 구현하는 함수.

queue를 이용하여 root page 부터 leaf page까지 차례대로 읽어서 B+TREE구조를 만듭니다.

### 6. close_table()

프로그램이 종료되기 전에 실행해 파일 내에 B+TREE구조 와 FREE PAGE LIST에 없는 PAGE들을 FREE PAGE LIST에 넣어줍니다.

close_table 함수를 만든 이유

여러번에 시행착오와 다양한 경우를 생각해보면서 올바르게 잘 작동하는지 확인해 보았지만 혹시 모를 제가 생각치 못한 경우로 인해 데이터가 삭제되면서 B+TREE 안에 없지만 FREE PAGE LIST에 없는 페이지가 생길 수 있다고 생각합니다.

그래서 데이터 공간을 낭비하지 않기 위해 예방차원에서 만든 함수입니다.  
   
## BPT

기존에 잘만들어진 bpt를 최대한 바꾸지 않는 선에서 disk-based b+tree를 구현하는 것이 저의 목표였습니다.

그래서 활용한 점이 node 구조체에 있는 next를 활용한 queue 구조를 이용한 것입니다.

이 queue 구조는 진짜 queue 구조가 아니기 때문에 노드들이 중복으로 들어갈 수 없었고 이점이 disk based b+tree를 구현하는데는 큰 이점으로 작용하였습니다.

이 queue 구조를 활용한것이 제 disk-based b+tree 디자인의 큰 장점이라고 생각합니다. 

### insert

insert는 크게 바뀐점 없이 변경사항이 있는 노드들을 큐에 넣고 그 정보를 DB 레이어에 전달합니다.

### delete

delete 역시 변경사항이 있는 노드들을 큐에 넣고 그 정보를 DB 레이어에 전달합니다.

delayed merge를 위해 key의 갯수가 1개 이상 있으면 merge나 redistribute를 하지 않고 놔둡니다.

key의 갯수가 0이 되었을 때는 2가지 경우가 있습니다.

1. leaf node or internal node 이고 이웃 노드의 키의 갯수가 order미만인 경우

--> 이 경우에는 coalesce_node함수를 호출해 이웃노드와 merge 합니다.

2. 인터널노드이고 이웃 노드의 키가 가득 차있는 경우

--> 이 경우에는 redistribute 함수를 호출해 이웃 노드의 키를 분배합니다.

## FILE

### 1. file_alloc_page()

free page list 가장 앞에 있는 page number를 리턴해줍니다.

그리고 다음 free page number를 적어줍니다.

이 때 다음 free page number가 0인 경우 파일크기를 확장시켜서 새로운 free page list를 만듭니다.

### 2.file_free_page()

전달반은 page number를 free page list가장 앞에 놓습니다.

### 3.file_read_page, file_write_page

정해진 offset에 가서 차례대로 정보를 읽어옵니다.

### 4.get_freelist()

데이터파일 안에 free page list 에 있는 page number를 확인합니다.


 