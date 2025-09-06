# Django AI Project Refactoring

Django 기반 AI 프로젝트의 대규모 리팩토링 프로젝트입니다.

## 🚀 리팩토링 목표

레거시 코드를 유지보수 가능한 구조로 전환하여 확장성과 안정성을 향상시킵니다.

## 📋 리팩토링 계획

### Phase 1: 기반 환경 구축
- [x] GitHub 연동 및 버전 관리 시작
- [ ] Django 버전 업그레이드 (3.2.9 → 4.2 LTS)
- [ ] 가상환경 재구성
- [ ] Settings 분리 (개발/운영 환경)
- [ ] .env 파일을 통한 환경변수 관리

### Phase 2: 아키텍처 개선
- [ ] 앱 구조 재설계
- [ ] JWT 기반 인증 시스템 도입
- [ ] API 버저닝 체계 구축

### Phase 3: 개발 품질 향상
- [ ] 테스트 코드 도입
- [ ] Swagger API 문서화
- [ ] 로깅 시스템 구축
- [ ] 코드 품질 도구 (Black, isort, flake8, ruff)

### Phase 4: 인프라 및 운영
- [ ] Docker 컨테이너화
- [ ] CI/CD 파이프라인 (GitHub Actions)
- [ ] Redis 캐싱 전략
- [ ] 보안 강화 (CORS, CSRF, 레이트 리미팅)
- [ ] 정적 파일 관리 최적화

## 🛠 기술 스택

### Current
- Django 3.2.9
- Django REST Framework 3.14.0
- Celery 5.3.1
- APScheduler 3.10.1
...

### Target
- Django 4.2 LTS
- JWT Authentication
- Redis Caching
- Docker
- GitHub Actions
- Comprehensive Testing
...


---

**리팩토링 진행률**: 🟩⬜⬜⬜⬜⬜⬜⬜⬜⬜ 10% (GitHub 연동 완료)