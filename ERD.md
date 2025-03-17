```mermaid
erDiagram
    USER ||--|{ CONSULTATION : "opens"
    USER ||--|{ MESSAGE : "sends"
    CONSULTATION ||--|{ MESSAGE : "contains"
    MESSAGE ||--|{ TRANSLATIONREQUEST : "generates"

    CENTER ||--|{ USER : "has"

    USER {
        bigint id PK
        varchar email
        varchar password
        varchar name
        varchar role
        char(2) nationality
        bigint center_id FK
        datetime created_at
        datetime updated_at
    }

    CENTER {
        bigint id PK
        varchar name
        varchar address
        varchar phone
        datetime created_at
        datetime updated_at
    }

    CONSULTATION {
        bigint id PK
        bigint user_id FK
        bigint counselor_id FK
        datetime started_at
        datetime ended_at
        varchar status
    }

    MESSAGE {
        bigint id PK
        bigint consultation_id FK
        bigint sender_id FK
        text content
        datetime created_at
    }

    TRANSLATIONREQUEST {
        bigint id PK
        bigint message_id FK
        varchar source_lang
        varchar target_lang
        text translated_text
        datetime created_at
    }

    LAWDICTIONARY {
        bigint id PK
        varchar term
        text definition
        datetime created_at
        datetime updated_at
    }
```




1. 주요 구성 요소
* 사용자 관리 (USER, CENTER)
* 상담 및 메시지 처리 (CONSULTATION, MESSAGE, TRANSLATIONREQUEST)
* 법률 용어 (LAWDICTIONARY)

2. 엔터티 상세 설명
* USER: 사용자 정보 관리 테이블
    * 주요 필드
        * id: 사용자 식별자 (PK)
        * email, password, name, role
        * center_id: 소속 센터 (FK)
        * 생성 및 수정 시간 관리 필드
* CENTER: 상담사가 소속된 센터 정보를 담는 테이블
    * 주요 필드
        * id: 센터 식별자 (PK)
        * name, address, phone
        * 생성 및 수정 시간 관리 필드
* CONSULTATION: 상담 세션 정보를 저장하는 테이블입니다.
    * 주요 필드
        * id: 상담 식별자 (PK)
        * user_id, counselor_id: 상담 참여자 (FK)
        * 상담 시작 및 종료 시간, 상태 정보
* MESSAGE: 상담 내에서 주고받는 메시지를 저장하는 테이블
    * 주요 필드
        * id: 메시지 식별자 (PK)
        * consultation_id, sender_id: 상담 및 발신자 정보 (FK)
        * 메시지 내용과 생성 시간
* TRANSLATIONREQUEST: 메시지 번역 요청 정보 관리
    * 주요 필드
        * id: 상담 식별자 (PK)
        * message_id: 번역 대상 메시지 (FK)
        * 원본 및 번역 언어, 번역된 텍스트, 생성 시간
* LAWDICTIONARY: 법률 용어 사전
    * 주요 필드
        * id: 용어 식별자 (PK)
        * term: 법률 용어
        * definition: 용어 정의
        * 생성 및 수정 시간
