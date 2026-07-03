# 🚕 ANY-WAY — 안양대 택시 합승 매칭 앱

> 안양대학교 학생들을 위한 택시 합승 매칭 모바일 애플리케이션

![Android](https://img.shields.io/badge/Android-APK-green) ![Django](https://img.shields.io/badge/Backend-Django-blue) ![AWS](https://img.shields.io/badge/Deploy-AWS_EC2-orange)

## 📱 다운로드

[▶ 최신 APK 다운로드 (Android)](https://github.com/joon1216/ANY-WAY/releases/tag/v1.0.0-demo)

> 백엔드 서버: AWS EC2 (서울 리전) 상시 가동 중

---

## 📌 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 프로젝트명 | ANY-WAY |
| 대상 | 안양대학교 재학생 |
| 기획 기간 | 2024.09 ~ 2024.12 |
| 개발 기간 | 2025.03 ~ 2025.06 |
| 팀 구성 | 기획 2명, 디자인 2명, 개발 3명 (총 7명) |

---

## 🎯 핵심 기능

- **공고 작성/참여** — 출발지·목적지·출발시간·모집인원 설정 후 합승 공고 등록
- **실시간 채팅** — 합승 확정 인원 간 소켓 기반 실시간 채팅방
- **정산 시스템** — 탑승 후 N분의1 정산 요청·입금 증빙 업로드·방장 확인 플로우
- **알림** — 참여 신청, 채팅, 정산 등 주요 이벤트 알림 (마스터 스위치 지원)
- **계정 관리** — 학교 이메일 인증 기반 회원가입, 계좌 정보 등록

> 📱 주요 화면 GIF는 [노션 포폴 페이지](https://app.notion.com/p/ANY-WAY-39125aac28ea81cd91e9d3c38e8463c6?source=copy_link)에서 확인하세요.

---

## 📱 주요 화면

| 로그인 | 공고 목록 | 공고 작성 |
|--------|-----------|-----------|
| 이미지 추가 예정 | 이미지 추가 예정 | 이미지 추가 예정 |

| 채팅방 | 정산 | 알림 설정 |
|--------|------|-----------|
| 이미지 추가 예정 | 이미지 추가 예정 | 이미지 추가 예정 |

---

## 🛠 기술 스택

### Frontend
| 기술 | 내용 |
|------|------|
| React Native | Expo SDK 54 |
| TypeScript | 정적 타입 |
| Expo Router | 파일 기반 라우팅 |
| Socket.IO Client | 실시간 채팅 |
| EAS Build | Android APK 빌드 |

### Backend
| 기술 | 내용 |
|------|------|
| Django 5 | REST API |
| PostgreSQL | 데이터베이스 |
| Node.js | Socket.IO 소켓 서버 |
| AWS EC2 | 서울 리전 배포 |

---

## 🏗 배포 구조
[Android APK] ──HTTP──▶ [AWS EC2 - Django :8000]
│                         │
└──WebSocket──▶ [AWS EC2 - Socket.IO :3001]
│
[PostgreSQL DB]

---

## 👤 본인 역할 (joon1216)

- **PM** — 기획·디자인·개발 3개 팀 일정 매니징 및 방향성 수립
- **기획팀장** — 기능명세서, 플로우차트, 화면 구조도 전체 작성 주도
- **QA / 버그픽스** — 전체 기능 QA 및 버그 수정
- **서버 배포** — AWS EC2 환경 구성, Django·Socket.IO 서버 배포, Android APK 빌드 및 배포

---

## 🔗 링크

- [팀 원본 레포](https://github.com/Youkwol/ANY-WAY)
- [APK 다운로드](https://github.com/joon1216/ANY-WAY/releases/tag/v1.0.0-demo)
- [📋 포트폴리오 (Notion)](https://app.notion.com/p/ANY-WAY-39125aac28ea81cd91e9d3c38e8463c6?source=copy_link)

---
