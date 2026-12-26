# Jenkins

Jenkins 컨테이너, Git·Maven 설정과 선택한 배포 도구의 파일을 준비합니다.

`use_aws`가 꺼져 있으면 AWS 파일을 만들지 않습니다. 활성화할 때 `aws_profile`의 기본값은 `env_profile`입니다.

[전체 Ansible Role 목록과 사용 가이드](https://github.com/codesuiteapp/ansible-roles/blob/main/docs/roles.md)

## 사용 가이드

1. [설치와 첫 실행](docs/getting-started.md)
2. [주요 설정과 기본값](docs/configuration.md)
3. [업그레이드와 복구](docs/upgrade.md)
4. [문제 해결](docs/troubleshooting.md)
5. [레지스트리와 외부 도구 연동](docs/integrations.md)

[기본값](defaults/main.yml) · [실행 작업](tasks/main.yml) · [이슈](https://github.com/codesuiteapp/ansible-role-jenkins/issues) · [라이선스](LICENSE)
