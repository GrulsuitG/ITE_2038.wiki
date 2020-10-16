#1.프로그램 레이어[project2.pdf](uploads/b5320638da2fc7416ab5d0961848d397/project2.pdf)

terminal

main

DB    BPT

FILE

DATA

#2. 레이어 역할

>DB 
>
>    > table을 열고 record를 insert , delete, find 허는 레이어
>    >
>    > BPT로 부터 변경점이 있는 노드를 전달받아 page 형식에 맞춰 file 레이어로 전달합니다..
>    >
>    > 키의 갯수가 0개가 된 노드(페이지)는 free page list에 넣어줍니다.
>
>BPT
>
>    > 데이터 인덱스를 in memory에서 B+tree구조로 구현하는 역할
>    >
>    >새로 만들어진 노드는 file 레이어 로부터 페이지번호를 할당받는다.
>
>FILE
>
>    > 실질적으로 데이터를 파일에 쓰고 읽는 역할
>   >
>    > BPT에서 새로운 노드가 만들어질 때 그 노드에게 페이지 번호를 부여합니다.

#3. 구현 함수

##DB

BPT로부터 변경점이 있는 페이지들을 queue구조로 전달받는다.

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

delete 할 때 key의 갯수가 0인 노드(페이지)들은 file_free_page()를 통해 FREE PAGE LIST에 넣어줍니다.

3. db_find

insert와 delete와 마찬가지로 BPT를 통해 만들어진 메모리상에 B+TREE 구조에서 해당하는 키에 위치를 찾고 가지고 있는 record를 반환해줍니다.

  
 