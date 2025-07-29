## 7. Monitoring & Logging

### 1) 정의 및 사용 목적

Monitoring & Logging은 조직의 AWS 환경에서 발생하는 보안 이벤트와 운영 상태를 실시간으로 감지하고 시각화하기 위한 인프라 구성입니다.

본 프로젝트에서는 수집한 로그를 기반으로 자동 탐지 → 실시간 알림 → 시각화 대시보드 제공까지 아우르는 보안 관제 체계를 구축하였습니다.

**주요 목적**

- 보안 로그의 수집 및 저장
- 의심스러운 행동 탐지 및 자동 알림
- 운영 지표 수집 및 시스템 상태 가시화
- Slack 기반 실시간 대응 체계 수립

### 2) 수집 대상 및 로그 종류

본 모니터링 아키텍처는 아래와 같이 두 가지 종류의 로그를 수집합니다 :

- CloudTrail
    - AWS API 호출 감시 및 계정 활동 추적
    - 권한 상승 시도, 계정 생성/삭제, MFA 해제 등
- AWS WAF
    - 웹 공격 탐지 차단
    - SQL Injection, XSS 등 OWASP Top 10 기반 공격 방어
    - 비정상 트래픽 자동 제어 등

→ 이 두 로그를 통합 분석함으로써 내·외부 위협을 동시에 탐지할 수 있는 체계를 구현했습니다.

### 3) 아키텍처 구성 및 동작 흐름

로그 수집 → 로그 저장 → 이벤트 감지 → 로그 처리 및 Opensearch 구성 자동화 → 로그 분석 및 알림 → 대시보드 시각화로 이어지는 파이프라인을 따릅니다.

### 아키텍처 흐름:

1. **로그 수집**
    - CloudTrail: Management Account에서 AWS Organization 전체 계정의 API 로그 수집
    - WAF: Prod Account에서 웹 요청 로그 수집
2. **로그 저장**
    - 모든 로그는 Operation Account 내 S3 버킷으로 전송 및 저장
3. **이벤트 감지 (EventBridge)**
    - S3에 로그가 업로드될 때마다 이벤트 감지
    - EventBridge가 자동으로 Lambda를 트리거
4. **로그 처리 (Lambda) 및 Opensearch 구성 자동화**
    - 1. **s3-to-opensearch-delivery** 함수: S3 로그를 OpenSearch로 전송
    - 2. **opensearch-alerting-setup** 함수: OpenSearch 구성 자동화 (인덱스, 탐지 룰, Slack 연동 등)
5. **로그 분석 및 알림 (OpenSearch + Slack)**
    - 로그 인덱싱 및 룰셋 기반 탐지
    - 보안 이벤트 발생 시 Slack 채널로 실시간 알림 전송
6. **대시보드 시각화**
    - OpenSearch 대시보드를 통해 전체 로그 흐름 및 이벤트 분석 가능

### 4) Monitoring 코드 사용법

1. operation-account 부분을 먼저 terraform apply 완료한 뒤, management-account 부분을 terraform apply 합니다.
2. apply가 완료된 후, operation account 의 Lambda에서 **opensearch-alerting-setup** 함수를 최초 1회 실행시켜야 합니다. 
    a. 최초 1회 실행시키기 위해, lambda의 테스트 기능을 사용하면 되며, json에는 {}로 아무 값도 넣지 않고 테스트 버튼을 누르면 됩니다.(사진 참고)
    b. 테스트가 완료되면, opensearch의 모든 설정 자동화 작업이 완료됩니다.

<img width="820" height="832" alt="image" src="https://github.com/user-attachments/assets/4a6e9d01-bb51-4df8-bfac-312cd8314c7f" />


3. Opensearch의 모든 구성은 자동화되어 있으니, 원하는 형태의 그래프를 선택하여 대시보드를 설정하면 됩니다.
4. Opensearch 도메인의 접속은 특정 ip만 가능하도록 설정되어 있습니다. 본인 환경에 맞는 ip를 추가하면 됩니다.