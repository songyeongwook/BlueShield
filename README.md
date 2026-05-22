# 🛡️ BlueShield — 중소기업 모의환경 보안 취약점 분석 프로젝트

<div align="center">

![BlueShield Banner](https://img.shields.io/badge/BlueShield-Security%20Lab-1B3A6B?style=for-the-badge&logo=shield&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-2563EB?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-90.7%25-777BB4?style=flat-square&logo=php&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4.4%25-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Dockerfile](https://img.shields.io/badge/Dockerfile-2.5%25-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## 📌 프로젝트 개요

**BlueShield**는 국내 실제 침해사고 사례를 기반으로 중소기업(SME) 네트워크 환경을 모의 구축하고, 실전 수준의 취약점 분석과 방어 메커니즘을 연구하는 캡스톤 보안 프로젝트입니다.

단순한 CTF 풀이를 넘어, **실제 기업 환경에서 발생할 수 있는 공격 시나리오를 재현**하고 이를 방어하는 전 과정을 문서화합니다.

> "공격을 이해해야 방어할 수 있다" — Red Team과 Blue Team의 관점을 동시에 수행하는 하이브리드 보안 분석 프로젝트

---

## 🏗️ 네트워크 아키텍처

```
[ 외부 공격자 / Kali Linux ]
          │
          ▼
┌─────────────────────┐
│    DMZ 영역          │  172.17.96.0/24
│  ┌───────────────┐  │
│  │  Web Server   │  │  (OWASP / DVWA / bWAPP)
│  │  Mail Server  │  │
│  │  Admin Entry  │  │
│  └───────────────┘  │
└──────────┬──────────┘
           │  Firewall / Segmentation
           ▼
┌─────────────────────┐
│   INTERNAL 영역      │  192.168.20.0/24
│  ┌───────────────┐  │
│  │  Auth Server  │  │
│  │  DB Server    │  │
│  │  Key Vault    │  │
│  └───────────────┘  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    MGMT 관리망       │
└─────────────────────┘
```

| 영역 | 서브넷 | 주요 자산 |
|------|--------|----------|
| DMZ | 172.17.96.0/24 | 웹 서버, 메일 서버, 관리자 엔트리 |
| INTERNAL | 192.168.20.0/24 | 인증 서버, DB 서버, Key Vault |
| MGMT | 별도 관리망 | 관리자 접근 전용 |

---

## 📁 레포지토리 구조

```
BlueShield/
│
├── 📂 SME_ATTACK_LAB/          # 실습용 취약 환경 세팅
│   ├── 설정 방법/               # 환경 구축 가이드 문서
│   ├── client_a_OWASP/         # OWASP 기반 클라이언트 A (커스텀 제작)
│   ├── client_b_dvwa/          # DVWA 원본 파일
│   ├── client_c_bwapp/         # bWAPP 기반 클라이언트 C (커스텀 제작)
│   ├── key_vault_server/       # 키 저장소 서버 (원본)
│   ├── admin_entry/            # 관리자 진입점 (커스텀 제작)
│   ├── kali/                   # Kali Linux 공격자 환경
│   └── docker-compose.yml      # 전체 환경 오케스트레이션
│
├── 📂 Attack Scenario/         # 공격 시나리오 보고서 (작성 예정)
│
├── 📂 ETC/                     # 팀 공유 파일 및 기타 자료
│
└── 📄 README.md
```

> **Final_ATTACK_LAB** (최종 방어 구축 완성본) — 예정

---

## 🔬 분석 대상 취약점 (6대 핵심 공격 벡터)

| # | 취약점 | CVE / 분류 | 분석 도구 | 상태 |
|---|--------|------------|----------|------|
| 1 | **Bash Shellshock** | CVE-2014-6271 | Metasploit, Burp Suite | ✅ 완료 |
| 2 | **SQL Injection** | OWASP A03 | Burp Suite, sqlmap | ✅ 완료 |
| 3 | **XSS (Cross-Site Scripting)** | OWASP A03 | Burp Suite | ✅ 완료 |
| 4 | **CSRF** | OWASP A01 | Burp Suite | ✅ 완료 |
| 5 | **자격 증명 노출** | OWASP A07 | Wireshark | ✅ 완료 |
| 6 | **Lateral Movement** | Post-Exploitation | 수동 분석 | ✅ 완료 |

---

## ⚙️ 환경 구성 (Quick Start)

### 사전 요구사항

```bash
# Docker & Docker Compose 설치 확인
docker --version
docker compose version

# Git Clone
git clone https://github.com/songyeongwook/BlueShield.git
cd BlueShield
```

### SME 실습 환경 실행

```bash
# SME_ATTACK_LAB 디렉토리로 이동
cd SME_ATTACK_LAB

# 전체 컨테이너 빌드 및 실행
docker compose up -d --build

# 실행 중인 컨테이너 확인
docker ps

# 로그 확인
docker compose logs -f
```

### 서비스 접근 주소

| 서비스 | URL | 설명 |
|--------|-----|------|
| OWASP Client A | `http://localhost:8080` | 커스텀 취약 웹앱 |
| DVWA Client B | `http://localhost:8081` | Damn Vulnerable Web App |
| bWAPP Client C | `http://localhost:8082` | 취약 웹앱 플랫폼 |
| Admin Entry | `http://localhost:9090` | 관리자 진입점 |

> ⚠️ **주의**: 본 환경은 교육 및 연구 목적으로만 사용하십시오. 반드시 격리된 로컬 환경에서 실행하세요.

---

## 🗂️ 분석 방법론

```
1. 정찰 (Reconnaissance)
   └─ Nmap 포트 스캔, 서비스 버전 식별

2. 취약점 스캐닝 (Vulnerability Scanning)
   └─ Burp Suite 자동 스캔, 수동 파라미터 변조

3. 익스플로잇 (Exploitation)
   └─ Metasploit / 수동 페이로드 작성

4. 패킷 분석 (Traffic Analysis)
   └─ Wireshark 이상 트래픽 분석, eve.json 로그 분석

5. 포스트 익스플로잇 (Post-Exploitation)
   └─ Lateral Movement — DMZ → INTERNAL → MGMT

6. 보고서 작성 (Reporting)
   └─ 기술 보고서 전담 집필 (공격/방어 시나리오)
```

---

## 🛠️ 기술 스택

| 분류 | 도구 |
|------|------|
| **공격 도구** | Kali Linux, Metasploit, SEToolkit, Burp Suite |
| **분석 도구** | Wireshark, OllyDbg, IDA Pro |
| **인프라** | Docker, Docker Compose, VMware |
| **네트워크** | Netfilter/Iptables, Cisco L2, Suricata IDS |
| **웹 취약점 환경** | DVWA, bWAPP, OWASP WebGoat |
| **언어** | PHP, Shell Script, Dockerfile |

---

## 📊 프로젝트 진행 현황

- [x] 3-Tier 네트워크 아키텍처 설계
- [x] Docker 기반 취약 환경 구축 (SME_ATTACK_LAB)
- [x] 6대 취약점 분석 완료
- [x] Lateral Movement 시나리오 재현
- [ ] Final_ATTACK_LAB (방어 구축 최종본)
- [ ] Attack Scenario 공식 보고서
- [ ] Defense Scenario 방어 보고서

---

## 👤 기여자

| 이름 | 역할 | GitHub |
|------|------|--------|
| 송영욱 (Song Yeongwook) | 프로젝트 총괄 · 취약점 탐지 · 기술보고서 집필 | [@songyeongwook](https://github.com/songyeongwook) |

---

## ⚠️ 법적 고지 (Legal Disclaimer)

본 프로젝트는 **순수 교육 및 연구 목적**으로 제작되었습니다.  
모든 공격 시나리오는 **격리된 가상 환경 내에서만** 수행되었으며, 실제 시스템이나 네트워크에 대한 무단 접근을 시도하지 않았습니다.

본 레포지토리의 내용을 실제 시스템에 무단으로 적용하는 행위는 **정보통신망법 및 관련 법률에 의해 처벌**받을 수 있습니다.

---

<div align="center">

**BlueShield** — _공격을 이해하고, 방어를 설계한다_  
© 2025–2026 capstone25-blue-shield team

</div>
