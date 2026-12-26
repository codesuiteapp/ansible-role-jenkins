# Jenkins 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다. 서로 다른 서비스를 같은 호스트에 배포할 때는 이미지와 경로, 네트워크 변수를 role별로 분리하세요.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `jenkins_port` | 9876 | 호스트에 게시하는 포트입니다. |
| `jenkins_home` | /app/jenkins-docker | Compose 프로젝트 경로입니다. |
| `jenkins_image` / `jenkins_ver` | jenkins-docker / latest | 배포 전에 검증한 이미지 태그를 고정하세요. |
| `use_dkr_net` / `dkr_network` | false / devops_net | 활성화 시 기존 외부 네트워크에 연결합니다. |
| `jenkins_data` | /data/jenkins_home | 컨테이너 /var/jenkins_home에 연결합니다. |
| `image_registry_server` / `image_registry_server2` | ghcr.io/codesuiteapp / devops | 원본 이미지와 두 번째 태그의 레지스트리입니다. |
| `tag_image` / `push_image` | true / false | 로컬 재태깅과 원격 업로드를 구분합니다. |
| `env_profile` / `aws_profile` | dev / env_profile 값 | AWS 설정과 자격 증명에서 같은 프로필을 선택합니다. |
| `use_aws` / `use_kubeconfig` / `use_argocd` / `use_ssh` / `use_flyway` | 모두 false | 필요한 파일과 마운트만 선택합니다. |

외부 네트워크를 사용하려면 먼저 [Docker role](https://github.com/codesuiteapp/ansible-role-docker)에서 네트워크를 생성하세요. 대상 VM에서 `sudo docker network inspect devops_net`으로 확인합니다.

[레지스트리와 외부 도구 연동](integrations.md)에서 추가 설정을 확인합니다.

[기본 변수](../defaults/main.yml) · [경로 변수](../vars/main.yml) · [Compose 템플릿](../templates/docker-compose.yml.j2)

[README로 돌아가기](../README.md)
