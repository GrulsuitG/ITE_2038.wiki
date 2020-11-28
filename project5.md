# mutex

shared/ exclusive mutex를 만들기 위해 총 3가지 장치를 활용합니다.

1. mutex 2. condition variable 3. bool

먼저 lock_t struct에 bool 변수 get을 추가하여 mutex를 획득한 상태인지 아닌지 표시해줍니다.

다음 condition variable을 통해서 뮤텍스를 얻는 차례를 조정해줍니다.

mutex lock을 acquire할 때 이전에 달린 lock mode가 무엇인지와 mutex를 획득한 상태인지 마지막으로 자신의 lock mode가 무엇인지

3가지 조건의 경우에 따라서 행동을 달리합니다.

1) 본인의 lock mode가 exclusive 인 경우

앞의 lock의 상태에 상관없이 mutex를 lock하기 위해 대기합니다.

2) 본인의 lock mode가 shared인 경우
앞에 달린 lock mode가 shared이고 mutex를 get한 상태라면 mutex를 얻은 상태임을 표시해주고 다음 operation을 수행합니다.

만약 앞에 달린 lock mode가 shared이지만 mutex를 얻기 위해 대기 하고 있다면

앞에 달린 lock의 condition variable signal wait함으로써 mutex를 얻기 위해 대기합니다.

condition variable signal 이 왔다면 mutex lock을 시도하지않고 다음 operation을 수행합니다.

mutex lock을 시도하지 않는 이유는 shared이기 때문에 shared lock들의 가장 앞 lock이 mutex를 lock하기 때문에 

뒤에 다른 shared lock들이 mutex lock 을 시도하면 대기하게 되기 때문에 lock을 시도하지 않습니다.

만약 앞에 달린 lock mode가 exclusive 인 경우 역시

앞에 달린 lock의 condition variable signal wait함으로써 mutex를 얻기 위해 대기합니다.

다만 이때는 깨어났을 때 mutex lock을 시도합니다.

# deadlock detection

deadlock이 발생하는경우는 lock을 acquire할 때 앞에 lock이 다른 transaction인 경우에서 발생합니다.

따라서 그 경우에만 daedlock detection을 실행합니다.

기본적으로 detection은 wait for graph방식을 이용합니다.

graph를 위해서는 이차원 배열을 사용합니다.

먼저 active된 transaction에 달린 Lock을 돌면서 graph를 그립니다.

cycle을 탐색하기 위해서 DFS방식을 이용합니다.

그리고 추가될 예정인 lock의 trx_id와 그 lock이 기다리게될 trx_id를 변수로 전달하여 graph에 추가해줍니다.

# abort & rollback

abort를 수행하기 위해서 record를 변경할 때 lock에다가 기존에 record 를 기록해둡니다.

이후 abort를 수행할 때 해당 transaction에 달린 lock을 돌면서 lock을 release 해줍니다.

이때 lock mode가 exclusive라면 저장된 record를 다시 원래 page에 기록하여 줍니다.

