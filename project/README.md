# DevOps 방명록 프로젝트

컴퓨터정보공학과 202507076 조서빈

## 1. 프로젝트 소개

수업용 Flask 방명록을 활용하여 컨테이너 빌드부터 Kubernetes 배포,
GitHub Actions와 Argo CD를 통한 CI/CD 파이프라인을 구성했다.

기준 소스는 OMORI-Aubrey/DevOps 저장소의 32e5007 커밋을 참고했으며,
이미지 주소와 저장소 주소를 내 계정으로 변경하고 직접 설치·배포했다.

## 2. 실행 환경

- WSL Ubuntu
- Docker, Docker Compose
- Kubernetes, minikube
- Flask, Redis
- GitHub Actions, GHCR
- Argo CD

## 3. 배포 흐름

코드 수정 → GitHub push → Actions 검사·테스트·이미지 빌드
→ GHCR 게시 → 배포 YAML의 이미지 태그 변경
→ GitHub push → Argo CD 동기화 → Kubernetes 배포

## 4. 설정 변경 및 결과

| 항목 | 변경 내용 | 확인 결과 |
|---|---|---|
| APP_TITLE | 202507076 조서빈 방명록 | 화면 제목 반영 |
| THEME_COLOR | 초록색에서 보라색 #7c3aed로 변경 | 화면 색상 반영 |
| replicas | 방명록 Pod 3개 운영 | 3개 모두 1/1 Running |
| 접속 포트 | 로컬 8081 사용, 충돌 시 8082로 변경 | 브라우저 접속 확인 |
| readinessProbe | /readyz를 /wrong-readyz로 변경 후 복구 | HTTP 404와 정상 복구 확인 |
| 화면 코드 | CI/CD 문구를 프로젝트 완성으로 변경 | 새 이미지 배포 후 화면 반영 |
| 배포 이미지 | ghcr.io/lime06-20/guestbook:5b94bff | 배포 후 변경 문구 확인 |

※ 로컬 접속 포트와 Kubernetes Service 포트는 서로 다른 설정이다.

## 5. 실패 사례

### 사례 1. 로컬 포트 중복

- 증상: 포트 포워딩 실행 시 address already in use 오류 발생
- 확인: kubectl port-forward 오류 메시지에서 8081 포트 바인딩 실패 확인
- 원인: 로컬 8081 포트가 이미 사용 중
- 조치: 로컬 포트를 8082로 변경하여 연결
- 결과: 방명록 정상 접속 확인

### 사례 2. readinessProbe 경로 오류 재현

- 증상: 새 Pod가 Running 상태지만 READY는 0/1로 유지
- 확인: kubectl describe pod로 Events 확인
- 원인: 존재하지 않는 /wrong-readyz 경로로 검사하여 HTTP 404 발생
- 조치: git revert로 오류 변경을 되돌리고 Argo CD로 반영
- 결과: 오류 Pod가 제거되고 정상 Pod 3개 및 Synced / Healthy 확인

## 6. 도구 사용 소감
- Docker/Compose: 앱과 Redis를 함께 실행할 수 있어 편리했다. 다만 처음에는 이미지와 컨테이너의 차이, 컨테이너 포트와 호스트 포트의 연결 방식이 헷갈렸다.
- Kubernetes: 설정 파일이 많아 복잡하게 느껴졌지만, Pod 수를 변경하고 실행 상태를 확인하면서 각 설정의 역할을 조금씩 이해할 수 있었다.
- GitHub Actions: 코드를 올리면 린트 검사와 테스트, 이미지 빌드가 자동으로 진행되어 편리했다. 빌드 성공과 실제 배포는 별도 단계라는 점도 알게 되었다.
- Argo CD: Git에 올린 설정이 실제 실행 환경에 자동으로 반영되는 것이 신기했다. 직접 바꾼 복제본 수가 Git에 적힌 값으로 되돌아오는 모습을 보며, Git을 기준으로 상태를 관리한다는 의미를 이해했다.
  
## 7. 어려웠던 점과 다음에 개선할 점
가장 헷갈렸던 부분은 포트였다. 컨테이너 포트, Service 포트, 로컬 접속 포트의 역할을 구분하는 데 시간이 걸렸다. 로컬 8081 포트가 이미 사용 중이라 port-forward 명령이 실패했지만, 로컬 포트를 8082로 바꿔 접속할 수 있었다. 이후 최종 접속 설정은 로컬 8081 → Service 8080 → 컨테이너 5000으로 구성했다.

또한 Pod가 Running이어도 READY가 0/1이면 요청을 받을 준비가 되지 않은 상태일 수 있다는 것을 Probe 오류를 통해 확인했다. Probe는 일정 주기로 반복해서 확인하므로 오류가 기록되기까지 시간이 걸릴 수 있었다. 잠시 기다린 뒤 kubectl describe pod의 Events에서 HTTP 404를 확인했다. 의도적으로 readinessProbe 경로를 /readyz에서 /wrong-readyz로 바꾼 것이 원인이었다. git revert로 변경을 되돌리고 Argo CD가 반영한 뒤, 방명록 Pod 3개의 READY가 모두 1/1이고 애플리케이션이 Synced / Healthy인 것을 확인했다.

이 과정에서 Argo CD는 Git의 설정을 자동으로 반영하지만, 설정 자체가 올바른지까지 보장하는 것은 아니라는 점을 확인했다. 따라서 변경 사항을 Git에 올리기 전에 검토하고, 배포 후에도 상태를 확인하는 과정이 필요하다고 생각했다.

이번에는 결과물을 완성하는 데 집중해서 각 명령의 의미를 충분히 이해하지 못한 부분도 있었다. 다음에는 설정을 하나씩 변경하고, 오류가 발생하면 describe와 logs로 상태를 확인하며 변경 전후 결과와 해결 과정을 바로 기록하고 싶다.
## 8. 결과 화면

project/images 폴더에 다음 증거 화면을 정리한다.

- 이름과 보라색 테마가 적용된 방명록
- 방명록 Pod 3개 및 Argo CD Synced / Healthy
- readinessProbe HTTP 404 오류
- 오류 복구 후 정상 상태
- GitHub Actions 빌드 성공
- 프로젝트 완성 문구가 적용된 최종 방명록

## 9. Service 포트 변경 결과

- Service 포트를 80에서 8080으로 변경했다.
- 컨테이너의 targetPort는 5000, nodePort는 30080으로 유지했다.
- 변경 사항을 GitHub에 push하고 Argo CD를 통해 반영했다.
- kubectl get service guestbook에서 8080:30080/TCP를 확인했다.
- kubectl port-forward service/guestbook 8081:8080으로 연결하여
  http://localhost:8081에서 정상 접속을 확인했다.
