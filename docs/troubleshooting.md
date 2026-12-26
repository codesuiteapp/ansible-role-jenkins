# Jenkins 문제 해결

대상 VM에서 프로젝트 상태를 먼저 확인합니다. 로그에 인증 값이 있을 수 있으므로 외부에 공유하기 전에 가리세요.

```bash
cd /app/jenkins-docker
sudo docker compose config --quiet
sudo docker compose ps -a
sudo docker compose logs --tail 50
```

## 이미지 조회 실패

실행 계정의 인증과 원본·대상 이미지 태그를 대조합니다. `image_registry_server2`가 정의되면 pull 작업이 실행됩니다.

## 프록시에서 502

Nginx 호스트가 9876에 도달하는지와 `/jenkins` 경로를 확인합니다.

## AWS 인증 실패

두 키 변수와 선택한 프로필, `.aws` 마운트 및 파일 소유자를 확인합니다.

## 실행할 때마다 컨테이너가 바뀜

템플릿 작업이 변경으로 보고한 파일과 입력값을 비교합니다. 실행 중인 컨테이너를 먼저 내리지 말고 설정 변경과 중지 상태 복구를 구분하세요.

## codesuiteapp.user를 찾을 수 없음

플레이북 옆 `roles/codesuiteapp.user/tasks/main.yml`이 있는지 확인합니다. 디렉터리 이름을 저장소 이름과 혼동하지 마세요.

[README로 돌아가기](../README.md)
