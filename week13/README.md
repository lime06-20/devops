# 13주차 - GitOps와 Argo CD

## 주요 내용
- GitOps는 Git에 저장된 설정을 기준으로 배포 상태를 관리하는 방식이다.
- Argo CD는 Git과 Kubernetes의 상태를 비교하고 동기화한다.
- selfHeal은 클러스터에서 수동으로 변경한 상태를 Git 기준으로 복구한다.
- prune은 Git에서 제거된 관리 대상 리소스를 클러스터에서도 삭제하는 기능이다.

## 진행 결과
- Argo CD를 설치하고 lime06-20/devops 저장소를 연결했다.
- guestbook/k8s 경로를 배포 대상으로 등록했다.
- 애플리케이션의 Synced / Healthy 상태를 확인했다.
- 복제본 수를 수동 변경한 뒤 Git에 선언된 2개로 복구되는 selfHeal을 확인했다.
