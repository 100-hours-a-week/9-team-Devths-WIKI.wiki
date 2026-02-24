### **0. DMS? 그게 뭔가요?**
<img width="1000" height="302" alt="image" src="https://github.com/user-attachments/assets/afede9f9-19de-40e1-8422-da550934e893" />

AWS DMS (Database Migration Service) 는 이름 그대로 데이터베이스를 마이그레이션 해주는 AWS 서비스 입니다.
아래서 설명드리겠지만 DMS는 Source와 Target 각각의 엔드포인트를 생성하기 때문에 각 엔드포인트가 같은 Cloud환경이 아니어도 됩니다.
즉, On-Premise 환경의 데이터베이스에서 Cloud로 이관 혹은 그 반대로 이관할 때 용이하게 사용될 수 있습니다.
또한 각 엔드포인트가 꼭 관계형 데이터베이스여야만 하는게 아니라 데이터 웨어하우스, NoSQL 데이터베이스 등 다양한 데이터 저장소를 마이그레이션 할 수 있는 서비스입니다.

### 1. VPC Peering
<img width="499" height="161" alt="image" src="https://github.com/user-attachments/assets/2b9ada17-9bd6-4bfc-b654-865880d56721" />

- 현재 상황은 소스EC2는 V1-nonprod-VPC로서 10.0.0.0/16에 존재한다. 하지만, 새로운 아키텍쳐를 구성함에 따라서 VPC 및 DB, 아키텍쳐를 이동해야하는 구조
- 새로운 V2-nonprod-VPC는 기존 V1과 다른 대역대를 사용해야했기에 192.168.10.0/16의 대역대를 사용함.

### 1. 왜 VPC Peering를 해야하는가?

1. 보안 (가장 큰 이유)

피어링을 맺으면 데이터가 **AWS 내부망**으로만 흐릅니다.

- **피어링 사용 시:** 소스 EC2의 DB 포트(5432)를 **V2 VPC의 내부 IP 대역**에만 열어주면 됩니다. 외부 해커는 접근조차 할 수 없습니다.
- **피어링 미사용 시:** DMS가 인터넷을 통해 EC2에 접속해야 하므로, EC2의 DB 포트를 **0.0.0.0/0(전체 공개)** 또는 DMS의 퍼블릭 IP에 열어줘야 합니다. 이는 보안상 매우 취약합니다.

2. 비용 절감 (Data Transfer)

- **인터넷 경유:** 데이터를 인터넷으로 내보낼 때 'Data Transfer Out' 비용이 꽤 비싸게 책정됩니다. (DB 용량이 수백 GB라면 무시 못 할 금액입니다.)
- **VPC 피어링:** 같은 리전 내 VPC 피어링 간 데이터 전송은 인터넷 전송보다 훨씬 저렴하거나 비용 효율적입니다.

3. 네트워크 안정성 및 속도 

- 인터넷망은 공용 도로와 같아서 네트워크 상황에 따라 속도가 들쭉날쭉할 수 있습니다. 마이그레이션 도중 연결이 끊기면 다시 시작해야 하는 불상사가 생기죠.
- VPC 피어링은 AWS 인프라 내부의 전용 대역폭을 사용하므로 **지연 시간(Latency)이 매우 낮고 전송 속도가 훨씬 빠릅니다.** 대용량 데이터를 옮길 때 필수적인 요소입니다.

### 2. DB 및 부하테스트

- 기존에 존재했던 DB 및 지속적으로 들어오는 트래픽의 양
    - MAU
    - DAU
    - TPS
    

### 3. 아키텍쳐의 효용성이 얼마나 증가

- 아키텍쳐를 변경함으로써 얻은 지표는 다음과 같음.

|  |  |  |
| --- | --- | --- |
|  |  |  |
|  |  |  |


### 4. 트래픽 및 부하테스트 진행 과정

#### 1. 부하 테스트 시나리오

부하 테스트에서 가장 중요한 것은 '현실성'입니다. 작성하신 '게시글'과 '챗봇'의 차이 존재

- **Read Intensive vs Write Intensive:** 게시글 위주의 트래픽은 주로 조회(Read) 위주이지만, 챗봇은 대화 기록 저장과 상태 유지가 필요하므로 쓰기(Write) 비중과 트랜잭션 유지 시간이 김.
- **Long-Lived Transactions:** 챗봇 트랜잭션이 길다는 점을 강조하며, 이로 인해 발생한 **DB 커넥션 풀(Connection Pool) 고갈 문제**나 **데드락(Deadlock) 해결 사례**를 넣으면 매우 효과적입니다.

#### 2. AWS DMS 활용 및 트래픽 주입 전략

AWS DMS(Database Migration Service)를 단순히 데이터 이동 수단이 아니라, "실 운영 환경과 유사한 데이터 볼륨을 확보하기 위한 도구"로 정의하세요.

### 포트폴리오에 넣을 핵심 포인트

| **항목** | **내용**  |
| --- | --- |
| **CDC 활용** | Change Data Capture(CDC)를 통해 실시간으로 변하는 데이터를 동기화하며 부하를 준 경험. |
| **성능 병목 지점** | DMS 복제 과정에서 소스 DB의 CPU 부하가 얼마나 상승했는지, 이를 해결하기 위해 인스턴스 사양을 어떻게 조절했는지. |

#### 3. 레디스 마이그레이션 진행 과정

### 레디스를 마이그레이션 할 필요가 없는 이유

- **휘발성 데이터:** 지금 Redis에 들어있는 `ratelimit` 데이터는 "오늘 몇 번 요청했나" 같은 하루가 지나면 사라지는 휘발성 기록임. 굳이 EC2에서 RDS(또는 ElastiCache)로 옮길 가치가 없는 데이터들임.
- **Pub/Sub의 특성:** 작성하신 코드는 통로(Channel)를 여는 설정이지, **저장된 데이터**를 다루는 게 아닙니다. 통로는 앱이 새로 켜지면 다시 열리는 것이라 이사(Migration)라는 개념이 적용되지 않음.

## 트러블 슈팅

### 1. 소스 엔드포인트에서 진행이 안되는 문제 발생

<img width="2048" height="817" alt="image" src="https://github.com/user-attachments/assets/468f8f7d-2a09-4dbd-bfc3-0eef3f666115" />

1. pg_hba.conf 수정하기

pg_hba.conf 이란? PostgreSQL의 '출입 명단'이라고 생각하면 아주 쉽습니다.

이 파일은 **HBA(Host-Based Authentication)**, 즉 "어떤 호스트(IP)가 어떤 방식으로 접속하는가"를 결정하는 설정 파일입니다. `postgresql.conf`가 서버의 귀를 여는 것이라면, `pg_hba.conf`는 **신분증을 검사**하는 보안 장치입니다.

```json
# DMS Connection 일반 데이터(복제 인스턴스 프라이빗IP만 허용. 해당 값은 수정됨)
host    all             all             192.168.20.205/32         scram-sha-256

# DMS Connection 실시간 변경분 추적용 (CDC용/복제 인스턴스 프라이빗IP만 허용. 해당 값은 수정됨)
host    replication     all             192.168.20.205/32         scram-sha-256
```

conf 아래에 해당 내용을 추가하여, 복제 인스턴스가 접근하는 것이 가능하도록 수정했습니다.

1. listen_addresses추가하기

/etc/postgresql/14/main/postgresql.conf 에서 

```json
listen_addresses = 'localhost, 프라이빗IP’
```

로 수정합니다.

결론적으로, 제1관문(`listen_addresses`)에서 외부 신호를 차단하고 있기 때문에 제2관문(`pg_hba.conf`)은 검사할 기회조차 얻지 못하는 것입니다.

```json
(Not all processes could be identified, non-owned process info
 will not be shown, you would have to be root to see it all.)
tcp        0      0 127.0.0.1:5432          0.0.0.0:*               LISTEN      -
tcp        0      0 10.0.0.201:5432         0.0.0.0:*               LISTEN      -
```

1. CDC가 가능하도록 수정하기

CDC는 DB의 로그를 보고 해당 내용을 다른 DB에도 마이그레이션 하는 구조로 진행되는 것이다. 하지만, 해당 기능을 수행하기 위해서는 기존의 replica레벨의 로그에서 logical로 상승시켜야한다.

하지만, pg_hba.conf 와 wal_level을 수행했을 때 발생하는 문제는 바로 DB를 재시작해야한다는 문제가 발생한다는 것이다. 특히, `wal_level` 변경은 PostgreSQL의 메모리 구조와 로그 기록 방식의 근간을 바꾸는 작업이라, 단순히 설정을 다시 읽어들이는 'Reload'만으로는 적용되지 않고 반드시 **프로세스를 완전히 껐다 켜야만** 합니다.

![image.png](attachment:e82cd538-3f13-4856-8b10-a873b194a644:image.png)

에서 wal_level을 수정한다.

1. DB 재시작에 대한 현실적인 대응 전략

전략 A: 점검 시간(Maintenance Window) 활용

사용자가 가장 적은 시간대(새벽)을 정해 **약 30초~1분 내외의 다운타임**을 감수하고 진행하는 방식입니다.

- **준비:** `postgresql.conf`와 `pg_hba.conf`를 미리 다 수정해 둡니다.
- **실행:** 약속된 시간에 `sudo systemctl restart postgresql` 실행.
- **장점:** 가장 깔끔하고 확실하게 적용됩니다.

전략 B: EC2 DB 블루-그린 마이그레이션 활용

1. **Green 서버 복제:** 현재 Blue EC2의 **EBS 스냅샷**을 찍어서 똑같은 사양의 **Green EC2**를 하나 더 띄웁니다.
2. **Green 설정 변경:** Green 서버는 운영 서비스와 연결되어 있지 않으니 마음껏 `wal_level = logical`로 바꾸고 **재시작**합니다. `pg_hba.conf` 설정도 마칩니다.
3. **DMS 시작:** DMS의 소스를 이 **Green 서버**로 지정하여 RDS(Target)로 데이터를 옮깁니다.
4. **데이터 갭(Gap) 메우기:** 스냅샷 시점부터 DMS가 시작된 시점 사이의 데이터 차이는 **논리적 복제(Logical Replication)** 등을 이용해 Blue와 Green을 먼저 동기화하여, 서비스를 전환합니다.

개발용은 전략 A를 택하고, 운영용에서는 전략 B를 택하여 진행함.

### 2. 타겟 엔드포인트에서 진행이 안되는 문제 발생

![image.png](attachment:d75a4209-f97d-4f3c-af6c-5772e794aef5:image.png)


보통 RDS는 기본적으로 모든 IP에 대해 `pg_hba.conf` 설정을 AWS가 자동으로 관리해주지만, **특정 파라미터(특히 SSL/보안 관련)**가 켜져 있거나 **커스텀 파라미터 그룹**을 사용할 때, 명시되지 않은 호스트의 접속을 막는 경우가 발생함.

파라미터 그룹에서 SSL가 필요하지만, 연결할 때 ssl이 꺼져있는 경우에 발생하기도 함.

![image.png](attachment:68145c0c-73df-4bcf-976b-4a01d8584367:image.png)

### 계속 유지되다가 500 에러가 발생함.

![image.png](attachment:0ad30927-3a28-491a-b9ff-3a062a0727a1:image.png)

```json
2026-02-21 16:50:09.399errorERROR: null value in column "id" of relation "posts" violates not-null constraint
  Detail: Failing row contains (null, 0, 스트레스 테스트 게시물입니다. 무시해 주세요., 2026-02-21 07:50:09.381085, null, f, 0, 0, [stress] 부하 테스트 1771660208557, 2026-02-21 07:50:09.381085, 41).
```

**`posts` 테이블에 데이터를 삽입하려는데, 기본키(PK) 혹은 필수 값인 `id` 컬럼에 `null`이 들어가서** 발생하는 전형적인 제약 조건 위반 오류가 발생함.

기존 EC2

![image.png](attachment:72f0a381-cd4d-4a9d-90bd-7b097599f695:image.png)

새로운 RDS

![image.png](attachment:5a7fede6-d1ae-45c4-a0bc-a40d139e4198:image.png)

1. **DMS/마이그레이션이 target에서 테이블을 자동 생성**
- DMS에서 target table을 자동 생성하는 설정이면, 컬럼 타입은 맞춰도 **identity/sequence default는 빠지는 경우**가 발생.

⇒ 

- **스키마 먼저 생성:** DMS를 실행하기 전에 **`pg_dump`을 이용해 스키마(구조만)를 먼저 대상 DB에 생성하세요.
- **DMS 설정 변경:** DMS Task 설정에서 `TargetTablePrepMode`를 `DO_NOTHING` 또는 `TRUNCATE`로 설정하면, 이미 만들어둔 (AUTO_INCREMENT가 포함된) 스키마를 건드리지 않고 데이터만 채워 넣습니다.