# project hierachy
db.c

bpt.c

buffer.c

file.c

# db.c

## init_db(int num_buf)

조건 1) 입력받은 num_buf가 1이상 인가.

조건 2) init이 되어있지 않은가

두가지 조건을 확인하고 실행됩니다.

전달받은 num_buf를 버퍼 매니저 관리자에게 전달하고 make_buf(num_buf)를 통해 버퍼풀을 초기화시킵니다.

table을 관리하는 struct(이하 tableList)에서 전체 테이블의 오픈 상태를 false로 초기화합니다.

db가 초기화 됐음을 보여주는 init 변수에 true값을 넣어줍니다.

## open_table(char *pathname)

조건1) init_db가 사전에 실행되었는가

조건2) 테이블 이름의 길이가 20글자 이하인가

조건3) 서로 다른 열린 테이블의 갯수가 10개 이하인가

조건 3개를 확인하고 조건 3개를 통과하면 테이블리스트에 파일명과 unique_id를 추가합니다.

tableList에서 해당unique_id를 가진 테이블의 오픈상태를 true값으로 변경해줍니다.

## db_insert, db_delete, db_find

조건1) init_db가 실행되었는가

조건2) 해당 table_id 가 오픈 상태인가

조건 2개를 확인하고 조건 2개를 통과하면 각각의 오퍼레이션을 실행합니다.

## close_table(int table_id)

조건 1) 입력받은 table_id가 1에서 10 사이인가

조건 2) 해당 table_id가 open되어 있는가

두 가지 조건을 만족하면 buf_cloes_table(table_id)함수를 실행합니다

buf_close_table이 성공하면 해당 테이블의 오픈상태를 close로 변경합니다.

## shutdown_db()

전체 테이블을 돌면서 buf_close_table(table_id)를 실행해줍니다.

buf_close_table이 성공하면 해당 테이블의 오픈상태를 close로 변경합니다.

전체 테이블이 다 close가 되면 buf_destroy()함수를 실행해 버퍼풀의 메모리를 해제해주고

init상태를 false로 변경해줍니다.

# bpt.c

기존 porject2에서 잘못된 layer설계를 했고 이번 project3에서 올바른 layer 디자인으로 변경되었습니다.

bpt layer 에서 buffer 계층에서는 필요한 정보를 읽고쓰기 위해 buffer layer에 있는 함수 4가지 buf_read_page, buf_return_page, buf_alloc_page, buf_free_page 를 각각의 상황에 맞게 호출합니다.

# buffer.c

## make_buf(int size)

db layer에서 init_db를 실행할때 불러오는 함수입니다.

저는 buf_ctrl_block 이라는 struct에 페이지를 저장할 수있는 프레임과 해당 프레임에 관한 정보를 같이 저장하였습니다.

입력받은 size만큼 ctrl_block 을 만들고 프레임을 초기화해줍니다.

LRU policy를 위한 next, prev변수를 이용해 각각의 block 들을 circular doubly linked list 로 연결해줍니다.

성공시 0을 리턴해줍니다.

##find_place(int table_id, pagenum_t pagenum)

이 함수는 버퍼에서 해당 table_id와 pagenum을 가진 index를 리턴해주는 함수입니다.

저는 간단한 hash로 (table_id + pagenum) % buf_size 로 index를 구하고 만약 해당 index가 맞지 않을경우 linear하게 index 전체를 탐색하도록 구현하였습니다.

버퍼에 해당하는 페이지가 있을경우 해당 index를 return 하고

없을 경우 -1을 return 합니다.

## find_empty(int iable_id, pagenum_t pagenum)

버퍼에서 해당 table_id와 pagenum이 들어갈 빈 index를 구합니다.

빈 index의 기준은 table_id 가 0으로 저장되어있으면 빈 buffer로 간주합니다.

find_place와 마찬가지로 똑같은 hash를 통해 우선적으로 index를 탐색하고 해당 index에 다른 table이 있을경우 역시 linear하게 탐색합니다.

만약 모든 버퍼에 페이지가 있을 경우 eviction()함수를 호출해 버퍼를 비워주고 해당 index를 return 해줍니다.

## eviction()

LRU Policy에 따라서 버퍼에 페이지를 비우는 함수입니다.

head->next 를 tail로 정하고 ref_bit 과 pin_count가 0인 페이지를 찾습니다.

만약 pin_count가 0이고 ref_bit 이 true 라면 ref_bit을 false로 바꿔주고 다음페이지를 탐색합니다.

찾은 페이지 번호가 0 이라면 fire_write_root를 호출해서 rootPageNumber만 파일에 써줍니다.

buffer layer 에서 pagenumber 를 alloc해주거나 pagenumber를 free해줄 때 이를 buffer layer상에서만 해결하려면 freePage List를 따로 메모리에 관리하면서 alloc하거나 free할 때마다 연산을 수행해줘야하는것이 불필요 하다고 느꼇고 이 역할은 buffer layer의 역할이 아니라고 생각하였습니다.

그렇다면 file layer에서 이를 수행해줘야 하는데 alloc과 free를 수행할 때마다 헤더페이지를 버퍼에 갱신하는 것 또한 page_read를 한번 더 수행해 file_io 횟수를 늘리는 행위라고 생각하였습니다.

만약 이를 갱신하지 않는다면 file과 buffer 사이에 일시적인 correctness가 깨지게 되는데 이는 buffer layer를 사용함으로써 header page 뿐만 아니라 다른 page들도 일시적인 correctness가 깨지기 때문에 상관없다고 생각하였습니다.

따라서 alloc과 free를 수행할 때는 file layer에서만 이를 수행하고 buffer에는 반영하지 않으며 buffer에는 변경된 rootPage number만 가지고 있는게 적절하다고 생각했습니다.

따라서 eviction 이 실행될 때 rootPageNumber만 파일에 적어주면 된다고 생각한게 저의 디자인에 결론입니다.

만약 페이지 번호가 0 이 아니라면 file_write_page함수를 호출해 페이지 정보를 파일에 적습니다.

 이후buf_clear함수를 호출해 버퍼를 초기화해줍니다.
 
그리고 해당 인덱스를 리턴해줍니다.

## page_t* buf_read_page(int table_id, pagenum_t pagenum) 

해당하는 table_id와 pagenum을 가진 page를 읽고 해당 페이지를 return 해주는 함수

먼저 find_place로 해당 페이지가 버퍼에 있는지 탐색하고 없다면 find_empty로 빈공간을 탐색합니다.

index를 찾은 후 해당 인덱스 frame 에 file_read_page함수를 호출해 frame에 페이지를 저장한 후

table_id 와 pagenum을 ctrl_block 에 저장해줍니다.

pin_count를 1올려주고 ref_bit 도 true로 바꿔줍니다. 그리고 LRU Policy를 위한 head값을 해당 인덱스로 저장하고 페이지를 return 해줍니다.

## void buf_return_page(int table_id, pagenum_t pagenum, bool is_dirty)

다 사용한 페이지를 리턴받는 함수입니다.

역시 find place를 통해 해당 index를 찾고 해당 index에 pin_count 를 -1해줍니다.

그리고 입력받은 is_dirty가 true라면 ctrl_block에 is_dirty변수를 true로 바꿔줍니다.

ref_bit도 true로 변환한 후 head를 해당 index로 변경합니다.

## page_t* buf_alloc_page(int table_id)

table_id에 해당하는 파일에 제일 처음 freePageNumber의 페이지를 리턴해줍니다.

먼저 file_alloc_page함수를 호출해 페이지 번호를 받고

find_empty 함수를 호출해 빈 공간을 찾습니다.

이후 ctrl_block 에 table_id와 pagenum을 적고 ref_bit, pin_count을 변경해줍니다.

또한 head의 값도 해당 인덱스로 변경해주고

페이지를 리턴해줍니다.

## void buf_free_page(int table_id, pagenum_t pagenum)

사용 용도가 없어진 page를 freePageList에 넣어줍니다.

가장 먼저 file_free_page함수를 호출해 해당 page 번호를 freePage List에 넣어주고

find_place함수를 통해 해당 페이지의 index를 찾고
ctrl_block의 pin_count를 -1해줍니다.

그리고 해당 block의 table_id를 0으로 변경해주어 해당 index가 비어있음을 알려줍니다.

## int buf_close_table(int table_id)

버퍼풀에서 입력받은 table_id를 갖고있는 페이지들을 파일에저장합니다.

이때 pin_count 가 0이 아니라면 0이 될때까지 기다린후 저장해줍니다.

해당 ctrl_block index의 table_id = 0 으로 변경해줍니다. 
 
# file.c

file layer 에서는 fdList라는 array를 두어 각각의 table_id 마다의 fd를 저장할 수 있도록 하였습니다.

따라서 기존에 있었던 모든 api의 parameter에 table_id 변수를 추가해주어 해당하는 table_id에 맞추어 파일을 열도록 설계하였습니다.