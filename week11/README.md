# 11주차 - 쿠버네티스 설정과 상태 점검

## 주요 내용
- ConfigMap은 일반 설정을, Secret은 비밀번호 등의 민감한 설정을 분리한다.
- livenessProbe는 앱의 생존 상태를, readinessProbe는 요청 처리 준비 상태를 확인한다.
- requests와 limits로 컨테이너의 자원 요청량과 상한을 설정한다.

## 진행 결과
- ConfigMap과 Secret을 적용하고 방명록을 Redis에 연결했다.
- 상태 점검과 자원 설정이 포함된 Deployment를 적용했다.
- 방명록 화면의 Redis 표시와 글 등록을 확인했다.
