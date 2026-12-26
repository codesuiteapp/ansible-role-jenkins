# 레지스트리와 외부 도구 연동

## 1. 이미지와 인증 계정 결정

기본 이미지는 `ghcr.io/codesuiteapp/jenkins-docker:latest`입니다. [환경 파일](../templates/.env.j2)은 `image_registry_server2`가 비어 있지 않으면 두 번째 태그를 사용합니다. 원본 이미지를 그대로 쓰려면 다음 값을 `site.yml`의 `vars`에 추가합니다.

```yaml
image_registry_server2: ""
tag_image: false
push_image: false
```

빈 문자열이라도 변수가 정의되어 있어 원본 이미지 pull 작업은 실행됩니다. 태그를 발행하려면 대상과 권한을 별도로 확인합니다. 기본 실습은 push하지 않습니다.

## 2. 필요한 인증 값만 등록

`ansible-vault create secrets.yml`로 암호화된 파일을 만들고 필요한 항목만 입력합니다. 아래 값은 실제 값으로 교체합니다. 기존 로그인 세션을 쓸 때는 레지스트리 변수 두 개를 생략합니다.

```yaml
dkr_username: "<registry-user>"
dkr_passwd: "<registry-token>"
enc_access_key: "<aws-access-key>"
enc_secret_access_key: "<aws-secret-key>"
```

`docker_type: ghcr.io`이면 GHCR에 로그인합니다. 그 외에는 로그인 모듈의 기본 레지스트리가 사용됩니다. 별도 레지스트리는 배포 작업을 실행하는 사용자로 미리 로그인하세요.

## 3. 연동 기능 선택

```yaml
use_aws: true
env_profile: dev
aws_profile: build
use_kubeconfig: false
use_argocd: false
use_ssh: false
use_flyway: false
```

| 옵션 | 호스트에서 준비할 내용 |
| --- | --- |
| `use_aws` | `jenkins_home/.aws`의 config와 credentials입니다. 두 키가 모두 있어야 credentials가 작성됩니다. |
| `use_kubeconfig` | `jenkins_home/kubeconfig`를 컨테이너의 `/root/.kube/config`로 연결합니다. |
| `use_argocd` | `jenkins_home/argocd/config`를 연결합니다. |
| `use_ssh` | `jenkins_home/.ssh` 아래의 id_rsa와 id_rsa.pub를 연결합니다. |
| `use_flyway` | 호스트의 `/data` 마운트 범위를 확인합니다. 이 옵션은 마이그레이션을 실행하지 않습니다. |

SSH, Kubernetes와 ArgoCD 작업은 파일을 준비할 뿐입니다. 유효한 인증 내용은 별도로 안전하게 공급해야 합니다. [Git 설정](../templates/gitconfig.j2)과 [Maven 설정](../templates/settings.xml.j2)은 각각 Git 사용자와 `nexus_data`를 확인하세요.

## 4. 적용과 확인

```bash
ansible-playbook -i inventory.ini site.yml --limit node1 -e @secrets.yml --ask-vault-pass
```

Traefik을 함께 쓰면 `use_traefik`, `traefik_domain`, `use_dkr_net`, `dkr_network`를 맞춥니다. `use_flame`만 켜는 경우 `jenkins_host`는 사용자가 접근 가능한 이름이어야 합니다. 이미지 갱신 전에는 `jenkins_data`와 설정을 백업하고 이전 이미지 태그를 기록합니다.

[README로 돌아가기](../README.md)
