# project hierachy
db.c

bpt.c

buffer.c

file.c

# db.c

## init_db(int num_buf)

전달받은 num_buf를 버퍼 매니저 관리자에게 전달하고 make_buf(num_buf)를 통해 버퍼풀을 초기화시킵니다.

table을 관리하는 struct(이하 tableList)에서 전체 테이블의 오픈 상태를 false로 초기화합니다.

db가 초기화 됐음을 보여주는 init 변수에 true값을 넣어줍니다.

## open_table(char *pathname)

조건1) init_db가 사전에 실행되었는가

조건2) 테이블 이름의 길이가 20글자 이하인가

조건3) 서로 다른 열린 테이블의 갯수가 10개 이하인가

조건 3개를 확인하고 조건 3개를 통과하면 테이블리스트에 파일명과 unique_id를 추가합니다.

tableList에서 해당unique_id를 가진 테이블의 오픈상태를 true값으로 변경해줍니다.

##db_insert, db_delete, db_find

조건1) init_db가 실행되었는가

조건2) 해당 table_id 가 오픈 상태인가

조건 2개를 확인하고 조건 2개를 통과하면 각각의 오퍼레이션을 실행합니다.

## close_table(int table_id)

조건 1) 입력받은 table_id가 1에서 10 사이인가

조건 2) 해당 table_id가 open되어 있는가