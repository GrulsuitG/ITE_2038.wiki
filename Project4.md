# design

가장 먼저 전역변수 `pthread_mutex_t lock_table_latch` 변수를 설정하여 

lock_acquire나 lock_release의 critical section을 보호하게 만듭니다.

lock table list를 담당하는 구조체 list에서 각각의 record당 mutex를 관리합니다.

또한 mutex를 순서대로 획득하기 위해서 lock_t 구조체의 conditon variable을 두어 

하나의 lock_obj는 mutex를 얻기 위해 기다리고 있는 한개의 lock_obj만을 깨울 수 있도록 합니다.

# struct

hash list에 사용되는 구조체 list는 다음과 같은 변수를 가지고 있습니다.

`int table_id;`

`int key;`

`pthread mutex_t *mutex;`

`list *link;`

`lock_t *head;`

`lock_t *tail;`

이때 mutex는 서로 다른 쓰레드에서 mutex를 얻거나 해제하기 위해 접근하므로 포인터로 설정해 heap 메모리 영역에 할당할 수 있도록 하였습니다.

link 변수는 hash collison을 해소하기 위한 chaining 을 위한 변수 입니다.

head와 tail은 mutex를 얻기위해 기다리고 있는 lock_obj들 순서의 처음과 끝을 가리킵니다.

다음으로 레코드당 mutex를 얻거나 해제할 때 쓰이는 구조체 lock_t는 다음과 같은 변수를 가지고 있습니다.

`pthread_cond_t *cond;`

`list *pointer;`

`lock_t *next;`

`lock_t *prev;`

cond 변수 역시 서로 다른 쓰레드에서 signal 을 보내거나 wait하고 있으므로 포인터로 설정해 heap 메모리 영역에 할당하여 공유될 수 있도록 하였습니다.

pointer 변수는 자신의 lock table list에 해당하는 list구조체를 가리킵니다.

next와 prev는 mutex를 얻기위해 기다리고 있는 lock_obj들을 doubly linked list로 연결하는 역할을 합니다.

# hash

먼저 TABLE_SIZE는 431로 설정해 두었습니다. 이는 어느정도 큰 size의 table과 record에도 hash의 성능을 유지하기 위해 적당히 큰 수로 설정하였습니다.

또한 modular alogorithm 으로 hash function을 만들었기 때문에 소수로 설정하였습니다.

제일 중요한 hash function은 
` (table_id + 5*key) % TABLE_SIZE `입니다.

이렇게 설정한 이유는 제 테스트 환경에서 table범위를 0-5 로 설정하였고 이 범위를 record의 곱해주어야 hash index를 최대한 중복없이 1/m으로 배정할수 있습니다.

따라서 이 값을 table의 갯수에 따라 변경해준다면 효과적으로 hash를 사용할 수 있습니다.

# APIS for lock table

## init_lock_table

제 알고리즘의 경우 따로 초기화 해줄 것이 없어서 함수의 critical section을 보호하는 mutex lock_table_latch 변수만 초기화 해줍니다.

## lock_acquire

가장 먼저 make_node 함수를 이용하여 lock_t object를 위한 공간을 할당합니다.

이후 lock_table_latch를 이용해 mutex_lock을 하고 해쉬를 수행합니다.

hash_find를 이용해 해당하는 table_id와 key에 맞는 list가 있는지 를 확인하고 없다면

hash_add를 이용해 list 를 만듭니다.

만든 object의 pointer 변수를 설정해주고

list에 달려있는 lock object가 있다면 리스트 맨뒤에 연결해주고 바로 앞 conditon varible의 signal을 기다립니다.

만약 없다면 list맨처음에 연결해줍니다.

그리고 해당 list의 mutex를 lock해주고

해당 obj를 return 해줍니다.

## lock_release

lock_t의 pointer 변수를 통해 list를 설정합니다.

list->head == list->tail 인 경우

달려있는 lock_obj가 하나이므로 head 와 tail을 NULL로 설정해줍니다.

아닌 경우

head를 next 로 옮긴후

기다리고 있는 obj에게 condition variable signal을 보냅니다.

이후 mutex를 unlock하고 함수를 종료합니다.


 
