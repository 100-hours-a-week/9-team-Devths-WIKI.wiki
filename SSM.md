<details open>
<summary><b>목차</b> (펼치기/접기)</summary>

* [1. 도입 배경](https://www.google.com/search?q=%231-%EB%8F%84%EC%9E%85-%EB%B0%B0%EA%B2%BD)
* [2. 인프라 접속 구조 다이어그램](https://www.google.com/search?q=%232-%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%A0%91%EC%86%8D-%EA%B5%AC%EC%A1%B0-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8)
* [2-1. VPN vs SSM 접속 아키텍처 비교](https://www.google.com/search?q=%232-1-vpn-vs-ssm-%EC%A0%91%EC%86%8D-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%B9%84%EA%B5%90)


* [3. 접속 방식 설계 및 비교 전략](https://www.google.com/search?q=%233-%EC%A0%91%EC%86%8D-%EB%B0%A9%EC%8B%9D-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EB%B9%84%EA%B5%90-%EC%A0%84%EB%9E%B5)
* [3-1. 접근 제어 개요](https://www.google.com/search?q=%233-1-%EC%A0%91%EA%B7%BC-%EC%A0%9C%EC%96%B4-%EA%B0%9C%EC%9A%94)
* [3-2. 핵심 기술 비교 (VPN vs SSM)](https://www.google.com/search?q=%233-2-%ED%95%B5%EC%8B%AC-%EA%B8%B0%EC%88%A0-%EB%B9%84%EA%B5%90-vpn-vs-ssm)
* [3-3. 보안 및 감사 전략](https://www.google.com/search?q=%233-3-%EB%B3%B4%EC%95%88-%EB%B0%8F-%EA%B0%90%EC%82%AC-%EC%A0%84%EB%9E%B5)
* [3-4. 비용 최적화 분석](https://www.google.com/search?q=%233-4-%EB%B9%84%EC%9A%A9-%EC%B5%9C%EC%A0%81%ED%99%94-%EB%B6%84%EC%84%9D)


* [4. 구성 및 설정 명세](https://www.google.com/search?q=%234-%EA%B5%AC%EC%84%B1-%EB%B0%8F-%EC%84%A4%EC%A0%95-%EB%AA%85%EC%84%B8)
* [4-1. SSM 세션 매니저 도입 설계](https://www.google.com/search?q=%234-1-ssm-%EC%84%B8%EC%85%98-%EB%A7%A4%EB%8B%88%EC%A0%80-%EB%8F%84%EC%9E%85-%EC%84%A4%EA%B3%84)
* [4-2. 감사 로그 통합 구성](https://www.google.com/search?q=%234-2-%EA%B0%90%EC%82%AC-%EB%A1%9C%EA%B7%B8-%ED%86%B5%ED%95%A9-%EA%B5%AC%EC%84%B1)


* [5. 결론 및 선택안](https://www.google.com/search?q=%235-%EA%B2%B0%EB%A1%A0-%EB%B0%8F-%EC%84%A0%ED%83%9D%EC%95%88)
* [5-1. 최종 선택 결과](https://www.google.com/search?q=%235-1-%EC%B5%9C%EC%A2%85-%EC%84%A0%ED%83%9D-%EA%B2%B0%EA%B3%BC)



</details>

## **인프라 접근 제어 방식 분석 (VPN vs SSM)**

> 💡 **원격 접속 보안이란?** 개발자나 운영자가 사설 네트워크(VPC) 내부에 있는 서버에 안전하게 접근하기 위한 기술적 수단입니다.

---

## **✨ 1. 도입 배경**

**1. 보안 위협의 증가 (공격 표면 최소화)**

* 기존의 SSH 포트(22)를 직접 개방하는 방식은 무차별 대입 공격(Brute-force)의 타겟이 됨.
* 관리되지 않은 Bastion Host는 단일 장애점(SPOF)이자 보안 취약점이 될 위험이 큼.

**2. 철저한 감사(Audit) 체계 필요**

* "누가, 언제, 어떤 명령어를 실행했는지"에 대한 기록이 남지 않으면 사고 발생 시 원인 파악이 불가능함.
* 금융권 수준의 보안 준수(Compliance)를 위해 모든 세션의 기록화가 요구됨.

**3. 관리 오버헤드 및 비용 절감**

* VPN 서버 유지보수나 Bastion Host 운영에 들어가는 인프라 비용과 인적 리소스를 최소화해야 함.

---

## **2. 인프라 접속 구조 다이어그램**

### **2-1. VPN vs SSM 접속 아키텍처 비교**

* **VPN 방식**: 가상 터널을 생성하여 내부 네트워크에 진입. 인바운드 포트(UDP/TCP) 개방이 필수적임.
* **SSM 방식**: 에이전트 기반 통신으로 **인바운드 포트 개방 없이(0.0.0.0/0 폐쇄)** HTTPS(443) 아웃바운드만으로 접속.

---

## **3. 접속 방식 설계 및 비교 전략**

### **3-1. 접근 제어 개요**

* **비교 대상**: Client VPN vs AWS Systems Manager (SSM) Session Manager
* **선택 기준**: 보안성(공격 표면), 감사 편의성(로그 기록), 운영 비용

### **3-2. 핵심 기술 비교**

| **항목** | **Client VPN** | **AWS SSM (선택)** |
| --- | --- | --- |
| **접속 방식** | VPN 터널링 (IP 할당) | 에이전트 기반 세션 (IAM 인증) |
| **인바운드 포트** | 개방 필요 (UDP 1194 등) | **완전 폐쇄 가능 (포트리스)** |
| **인증 방식** | 인증서, AD 연동 | **IAM Policy, MFA 연동** |
| **사용자 경험** | 전용 클라이언트 앱 실행 필요 | 브라우저 또는 CLI (aws ssm) |
| **네트워크 가시성** | VPC 전체 접근 권한 획득 위험 | 특정 인스턴스 단위 권한 제어 용이 |

### **3-3. 보안 및 감사 전략 (Audit)**

> 우리 서비스의 핵심 요구사항인 '누가 무엇을 했는가'에 대한 비교입니다.

* **VPN**: 접속/해제 시간 로그는 남지만, 서버 내부에서 수행한 **명령어 이력(History)은 별도의 로깅 시스템을 직접 구축**해야 함.
* **SSM (선택)**:
* **CloudWatch Logs / S3 통합**: 모든 입력 명령어와 출력 결과가 실시간으로 기록됨.
* **세션 녹화**: 텍스트 기반 로그뿐만 아니라 필요시 전체 세션 흐름 저장 가능.
* **IAM 감사**: CloudTrail을 통해 '누가 세션을 시작했는지' 완벽히 추적.



### **3-4. 비용 최적화 분석**

| **구분** | **AWS Client VPN** | **AWS SSM** |
| --- | --- | --- |
| **엔드포인트 비용** | 약 $72/월 (시간당 $0.10) | **$0 (무료)** |
| **연결 시간 비용** | 시간당 $0.05 (인원별) | **$0 (무료)** |
| **인프라 비용** | Bastion 호스트 운영비 발생 가능 | 에이전트 방식이므로 추가 서버 불필요 |

⇒ **SSM 선정 이유**: VPN은 접속 인원이 늘어날수록 비용이 선형적으로 증가하며, 최소 유지 비용($72+)이 발생합니다. 반면 **SSM은 서비스 자체 이용료가 무료**이며, 로그 저장 비용(S3/CloudWatch)만 발생하여 매우 경제적입니다.

---

## **4. 구성 및 설정 명세**

### **4-1. SSM 세션 매니저 도입 설계**

1. **에이전트 설치**: Amazon Linux 2/3 등 최신 AMI에는 기본 탑재됨.
2. **IAM Role 할당**: 대상 EC2에 `AmazonSSMManagedInstanceCore` 정책 부여.
3. **Security Group**: 모든 인바운드 SSH(22) 포트 제거. 443(HTTPS) 아웃바운드 허용 확인.

### **4-2. 감사 로그 통합 구성**

* **CloudWatch Logs**: 실시간 명령어 모니터링 및 특정 위험 명령어 실행 시 알람 생성.
* **S3 Bucket**: 법적 증빙을 위한 로그 장기 보관 (Glacier 연동으로 비용 절감).

---

## **5. 결론 및 선택안**

### **5-1. 최종 선택 결과**

> **최종 선택: AWS Systems Manager (SSM) Session Manager**

* **보안**: 인바운드 포트 22번을 닫음으로써 외부 공격을 원천 차단함.
* **감사**: 별도 솔루션 없이 명령어 단위 로깅이 가능하여 관리 투명성 확보.
* **비용**: 고정적인 VPN 유지비 없이 사용한 로그 저장량만큼만 지불하여 **최소 90% 이상 비용 절감**.
