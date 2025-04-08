<html><head></head><body><h1>프로젝트 이름 Cloud Wiki ☁️</h1>
<h3><a href="https://chatgpt.com/c/%EC%97%AC%EA%B8%B0%EC%97%90_%EC%84%9C%EB%B9%84%EC%8A%A4_URL_%EC%82%BD%EC%9E%85">서비스 바로가기</a></h3>
<p><a href="https://chatgpt.com/c/%EC%97%AC%EA%B8%B0%EC%97%90_%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C_%EB%A0%88%ED%8F%AC_URL_%EC%82%BD%EC%9E%85">Cloud Repository</a></p>
<h2>목차</h2>
<blockquote>
<ul>
<li>
<p><a href="https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B0%9C%EB%B0%9C-%EC%9D%BC%EC%A0%95">인프라 개발 일정</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%BD%98%EB%B2%A0%EC%85%98-%EB%A3%A8%EB%A5%B4">인프라 콘베션 루르</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85">트러블-슈팅</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1%EB%8F%84">인프라 구성도</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#cicd-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8">CI/CD 파이프라인</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#iac-%EB%B0%8F-%EB%B3%B4%EC%95%88-%EA%B4%80%EB%A6%AC-%EB%8F%84%EA%B5%AC">IaC 및 보안 관리 도구</a></p>
</li>
</ul>
</blockquote>
<h2>인프라 개발 일정</h2>

기간 | 주요 작업
-- | --
MM/DD ~ | VPC 구성, EC2, ALB 구성
MM/DD ~ | RDS 및 S3 연계, IAM 구성
MM/DD ~ | Terraform CI/CD 구성
MM/DD ~ | 모니터링, 오프스 타임그래픽 테스트


<p>최종적으로 Cloud Wiki는 하위 조치, 파이프라인, 정책 관리까지 한 구조의 IaC 활성화를 통해, 자본과도화 가능한 파이프라인 및 개발 환경을 가지고 입니다.</p></body></html># 프로젝트 이름 Cloud Wiki ☁️

### [[서비스 바로가기](https://chatgpt.com/c/%EC%97%AC%EA%B8%B0%EC%97%90_%EC%84%9C%EB%B9%84%EC%8A%A4_URL_%EC%82%BD%EC%9E%85)](여기에_서비스_URL_삽입)  
[[Cloud Repository](https://chatgpt.com/c/%EC%97%AC%EA%B8%B0%EC%97%90_%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C_%EB%A0%88%ED%8F%AC_URL_%EC%82%BD%EC%9E%85)](여기에_클라우드_레포_URL_삽입)

<br />

## 목차
> - [[인프라 개발 일정](https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B0%9C%EB%B0%9C-%EC%9D%BC%EC%A0%95)](#인프라-개발-일정)  
> - [[인프라 콘베션 루르](https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%BD%98%EB%B2%A0%EC%85%98-%EB%A3%A8%EB%A5%B4)](#인프라-콘베션-루르)  
> - [[트러블-슈팅](https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85)](#트러블-슈팅)  
> - [[인프라 구성도](https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%84%B1%EB%8F%84)](#인프라-구성도)  
> - [[CI/CD 파이프라인](https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#cicd-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)](#cicd-파이프라인)  
> - [[IaC 및 보안 관리 도구](https://chatgpt.com/c/67f317bc-a518-8000-8abb-0c6c475acf8e#iac-%EB%B0%8F-%EB%B3%B4%EC%95%88-%EA%B4%80%EB%A6%AC-%EB%8F%84%EA%B5%AC)](#iac-및-보안-관리-도구)

<br />

## 인프라 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | VPC 구성, EC2, ALB 구성 |
| MM/DD ~ | RDS 및 S3 연계, IAM 구성 |
| MM/DD ~ | Terraform CI/CD 구성 |
| MM/DD ~ | 모니터링, 오프스 타임그래픽 테스트 |

<br />

## 인프라 콘베션 루르

### 1. 테러폴 파일 구조 안
```
terraform/
  ├── environments/
  │   ├── dev/
  │   └── prod/
  └── modules/
      ├── network/
      ├── compute/
      ├── security/
      ├── storage/
      └── monitoring/
```
- environments: 현객별 terraform 구성
- modules: VPC, EC2, ALB, RDS, IAM 등 단위별 모듈 구현

### 2. 환경 변수 설정 자료
- 파일명: `terraform.tfvars`
- 변수명: snake_case

### 3. Git 코리아 설정
- 인프라 바위로그 또한 사용
- `.gitignore` 설정: `*.tfstate`, `.terraform/`, `*.backup` 등 제외

### 4. 파일/변수 명명 권칭
- main.tf, variables.tf, outputs.tf 등 버퍼티 시간 도움

<br />

## 트러블 슈팅
- [[1. Terraform backend state lock issue](https://chatgpt.com/c/%EB%A7%81%ED%81%AC)](링크)
- [[2. ALB routing 문제](https://chatgpt.com/c/%EB%A7%81%ED%81%AC)](링크)
- [[3. CloudWatch Metrics 누락 이슈](https://chatgpt.com/c/%EB%A7%81%ED%81%AC)](링크)

<br />

## 인프라 구성도
> 인프라 구성 이미지 (png/svg) 또는 Diagram 링크 삽입

<br />

## CI/CD 파이프라인
- GitHub Actions 기반 Terraform CI 구축
- PR 시 `terraform plan`, merge 시 `terraform apply`
- 환경별 워크플로우 분리 (dev/prod)
- 배포 전후 slack 알림 연계

<br />

## IaC 및 보안 관리 도구
| 도구 | 역할 | 목적 |
|--------|---------|---------|
| Terraform | IaC 구현 | AWS 및 자유 조절과 자본과도 관리 |
| tfsec | 보안 linter | 사용자 대응 전 보안 오류 사전 검증 |
| checkov | 정책 및 misconfiguration 검증 | 방지 가능한 이익 검증 |
| Terragrunt | Terraform wrapper | 복잡한 탐색 구조 및 DRY 구현 |
| AWS Config | 관리 도구 | AWS 자유 조절 검사 |

<br />

최종적으로 Cloud Wiki는 하위 조치, 파이프라인, 정책 관리까지 한 구조의 IaC 활성화를 통해, 자본과도화 가능한 파이프라인 및 개발 환경을 가지고 입니다.