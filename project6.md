# recovery

저는 start offset을 이용하여 recovery 프로그램을 작성하였습니다.

Prev LSN을 위하여 트랜잭션을 관리하는 구조체에 LSN 변수를 추가하여 마지막 LSN을 저장할 수 있도록 하였습니다.

또 Compensate Log를 위해서 lock에도 LSN을 추가하였고

트랜잭션의 마지막 LSN을 lock에 저장한다음 로그를 작성하면서 트랜잭션의 마지막 LSN을 업데이트 해줍니다.

저는 Log list를 linked list로 구현하여 log 버퍼가 가득참에 따른 log flush를 구현하지 않았습니다.

linked list에 head와 tail을 접근할 수 있는 변수를 두어 

log flush는 앞에서부터 log 추가는 뒤에서부터 할 수 있도록 구현하였습니다.

또한 LSN durability를 위해 flush한 후 맨 마지막 로그를 head의 저장해서 durability를 유지합니다.

이 때 중복으로 log가 flush되면 안되기 때문에 항상 head의 다음 log부터 flush 합니다.

## analysis

로그 파일을 처음부터 읽어갑니다.

이 때 중요한 타입과 사이즈만을 읽습니다.

타입이 begin이면 winner list에 추가합니다.

타입이 commit 이나 rollback이면 임시 list에 추가합니다.

파일을 끝까지 읽은후 winner list와 임시 list를 비교하면서

임시 list에 없는 트랜잭션 id를 winner list에서 지우고

loser list에 추가하여 줍니다.

또한 lsn의 durability를 위해서 마지막으로 읽은 LSN과 size를 log linked list head의 저장합니다.

## redo

다시 로그 파일을 처음부터 읽어갑니다.

type이 begin, commit, rollback 이면

해당하는 log message를 출력합니다.

type이 update나 compensate라면

로그에 적힌 table_id 를 통해서 테이블을 열고 페이지 번호를 통해 page를 읽어옵니다.

이 때 consider redo를 위해 page의 적힌 LSN과 log의 LSN을 비교합니다.

만약 page의 적힌 LSN이 log의 LSN보다 크거나 같다면 consider redo 입니다.

아니라면 log의 적힌 new data를 offset을 통헤서 해당 page위치에 적어줍니다.

그리고 만약 update를 한 트랜잭션이 loser라면 undo를 위해서 log를 만들고

undo를 위한 log list에 달아줍니다.

log를 만드는 이유는 compensate log를 발급하기 위함입니다.

redo crash flag가 설정되어있다면 해당 log_num에서 redo를 그만하고

아니라면 파일의 끝까지 읽어가면서 redo를 진행합니다.

## undo

redo에서 만든 log list를 통하여 undo를 진행합니다.

트랜잭션의 id가 큰 것부터 작은 순으로 진행합니다.

list의 log가 update라면 

compensate log를 log의 정보들을 이용해 log를 발급합니다.

이 때 next undo LSN은 prev_LSN 이 됩니다.

log의 table id와 페이지번호를 이용해 page를 읽어온다음

log의 old data를 page에 적어줍니다.

type 이 compensate라면

next undo LSN을 이용해서 log list를 이동하여 LSN이 next undo LSN과 같아지는 지점까지 이동합니다.

undo crash flag가 되어있다면 해당하는 log num에서 멈추고

아니라면 모든 loser list를 다 돌면서 undo를 진행합니다.