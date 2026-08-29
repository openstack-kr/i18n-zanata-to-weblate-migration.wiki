# Zanata → Weblate 마이그레이션 방법 소개

> 최종 수정일: 2026-08-29

이 문서는 Zanata에서 Weblate로 번역 데이터를 옮기는 작업에 함께 참여하는
사람을 위한 공유용 안내서입니다. 마이그레이션의 전체 구조, 실행 방법,
결과 확인 방법과 협업할 때 기록해야 할 내용을 설명합니다.

## 1. 마이그레이션 목표

이 작업의 목표는 Zanata의 번역 리소스를 Weblate로 옮기면서 다음 내용을
최대한 보존하는 것입니다.

- 프로젝트와 버전 구조
- POT에 정의된 원문
- 언어별 PO 번역문
- `msgctxt` 문맥 정보
- singular/plural 번역 구조
- fuzzy와 미번역 상태

파일을 Weblate에 올리는 것만으로 완료되는 작업은 아닙니다. 업로드 후
Weblate에서 다시 파일을 내려받아 Zanata 원본과 비교해야 합니다.

## 2. 기본 용어

| 용어 | 의미 |
|---|---|
| 프로젝트 | 번역 대상 OpenStack 프로젝트. 예: `horizon`, `neutron` |
| 버전 | Zanata 버전이자 Weblate 카테고리. 예: `master`, `stable/2025.2` |
| POT | 번역할 원문 항목이 들어 있는 템플릿 파일 |
| PO | POT 원문에 대한 언어별 번역이 들어 있는 파일 |
| 컴포넌트 | Weblate에서 하나의 POT/PO 묶음을 관리하는 단위 |
| 번역 객체 | 컴포넌트 안에서 특정 언어의 번역을 담는 공간 |
| 로케일(locale) | 언어 또는 언어·지역 코드. 예: `fr`, `en_GB`, `ko_KR` |
| 정확도 검사 | Zanata PO와 Weblate에서 받은 PO가 같은지 확인하는 단계 |

Weblate의 `fr` 번역 객체는 `fr.po` 파일 자체가 아닙니다. 먼저 프랑스어
번역을 담을 공간을 만들고, 준비가 끝나면 `fr.po` 내용을 그 공간에
업로드합니다.

## 3. Zanata와 Weblate 구조 대응

```text
Zanata                          Weblate

프로젝트                       프로젝트
└─ 버전                        └─ 카테고리
   └─ 문서/POT                    └─ 컴포넌트
      └─ 언어별 PO                   └─ 언어별 번역 객체
```

예를 들어 다음 입력이 있다면:

```text
프로젝트: example-project
버전: master
문서: releasenotes
언어: fr, de, ko_KR
```

Weblate에는 다음 구조가 생성됩니다.

```text
example-project
└─ master
   └─ releasenotes
      ├─ en_US 원문
      ├─ fr 번역
      ├─ de 번역
      └─ ko_KR 번역
```

## 4. 전체 처리 흐름

```text
프로젝트·버전 선택
        ↓
프로젝트 저장소 클론
        ↓
Zanata에서 POT와 PO 다운로드
        ↓
POT로 Weblate 컴포넌트 생성
        ↓
컴포넌트 원문 준비 확인
        ↓
언어별 번역 객체 생성 및 준비 확인
        ↓
언어별 PO 업로드
        ↓
Weblate 결과 다운로드
        ↓
Zanata PO와 정확도 비교
```

Weblate의 컴포넌트 생성은 백그라운드에서 계속 처리될 수 있습니다. 생성 API가
성공했다고 바로 PO를 올리면 번역 객체가 아직 없거나 원문이 준비되지 않아
실패할 수 있습니다. Weblate도 컴포넌트 응답의 `task_url`을 통해 백그라운드
작업을 추적하도록 안내합니다. 자세한 내용은
[Weblate REST API 문서](https://docs.weblate.org/en/latest/api.html)를
참고하세요.

## 5. 시작하기 전에 확인할 것

### 저장소 준비

저장소를 처음 받는 경우 원본 저장소를 클론하고 팀에서 사용할 브랜치로
이동합니다. 현재 기여 PR의 base 브랜치는 `develop`입니다. (2026.08.26 23:00)

```bash
git clone https://github.com/openstack-kr/i18n-zanata-to-weblate-migration.git

cd i18n-zanata-to-weblate-migration
git switch develop
```

### 공통 준비물과 시스템 패키지

오래된 Zanata CLI는 macOS 네이티브 환경에서 정상적으로
동작하지 않는 사례가 있으므로, macOS 사용자는 Ubuntu 가상 머신이나 원격
Ubuntu 환경에서 실행하는 편이 안전합니다. 아래 설치 명령도 Ubuntu 계열을
기준으로 작성했습니다.

- Python 3, pip, git, curl
- Java 8과 `zanata-cli`
- `$HOME/.config/zanata.ini`
- `gettext`, `jq`, `python3-venv`
- Weblate API URL과 토큰

Ubuntu와 WSL에서는 다음 명령으로 배포판 패키지를 준비할 수 있습니다.

```bash
sudo apt update
sudo apt install -y python3-pip python3-venv gettext jq curl
```

다음 명령이 정상적으로 실행되는지 확인합니다.

```bash
command -v python3
command -v git
command -v java
command -v zanata-cli
command -v msgfmt
command -v jq
command -v curl

python3 --version
test -f "$HOME/.config/zanata.ini" && echo "zanata.ini OK"
```

스크립트가 직접 확인하는 배포판 패키지는 `python3-pip`, `python3-venv`,
`gettext`, `jq`이며
`weblate-migration/01-setup-env/bindep.txt`에 정의되어 있습니다. 스크립트는
누락된 패키지가 있으면 `sudo apt install`을 시도합니다. 

### Java 8 준비

이 마이그레이션에서 사용하는 Zanata CLI 4.x 배포판은 Java 8 환경에서
실행합니다. Java 11부터 JDK에서 JAXB가 제거되었기 때문에 Java 11, 17,
21과 같은 최신 Java로 `pull`을 실행하면 다음 오류가 발생할 수 있습니다.

```text
ClassNotFoundException: com.sun.xml.internal.bind.v2.ContextFactory
```

운영체제 전체의 기본 Java를 변경할 필요는 없지만 Zanata CLI를 실행하는
셸에서는 Java 8을 선택해야 합니다.

```bash
# Ubuntu/Debian 계열
sudo apt install -y openjdk-8-jre-headless

# Fedora/RHEL 계열
sudo dnf install -y java-1.8.0-openjdk-headless
```

설치된 Java 후보는 다음처럼 확인할 수 있습니다.

```bash
# Ubuntu/Debian
update-alternatives --list java

# Fedora/RHEL 계열
alternatives --display java

# macOS
/usr/libexec/java_home -V
```

목록에서 Java 8 홈 디렉터리를 찾아 현재 셸에 설정합니다. 아래 경로는
예시이므로 그대로 복사하지 말고 실제 설치 경로로 바꿉니다. 지정한 디렉터리
아래에 `bin/java`가 있어야 합니다.

```bash
export JAVA_HOME="/실제/Java-8/홈/디렉터리"
export PATH="$JAVA_HOME/bin:$PATH"

"$JAVA_HOME/bin/java" -version
java -version
```

다른 Java 프로그램도 사용하는 환경이라면 전역 설정
대신 마이그레이션을 실행할 셸에서만 설정합니다.

Java 11에서 JAXB 라이브러리를 별도로 구성하는 방법도 있지만, 운영체제마다
클래스패스 구성이 달라 재현성이 낮습니다. 여러 작업자가 같은 조건으로
실행해야 하는 마이그레이션에서는 Java 8을 공통 실행 환경으로 사용하는 것을
권장합니다. 자세한 배경은 [OpenJDK JEP 320](https://openjdk.org/jeps/320)과
[Zanata Linux 설치 문서](https://docs.zanata.org/en/release/client/installation/linux-installation/)를
참고합니다.

### Zanata CLI 설치

Zanata CLI 배포 압축 파일을 준비한 뒤 사용자 홈 아래에 설치할 수 있습니다.
다음 예시는 실습에서 사용한 `4.3.3` 배포 파일 기준입니다.

```bash
mkdir -p "$HOME/.local/opt" "$HOME/.local/bin"

tar -xzf /tmp/zanata-cli-4.3.3-dist.tar.gz \
  -C "$HOME/.local/opt"

chmod u+x \
  "$HOME/.local/opt/zanata-cli-4.3.3/bin/zanata-cli"

ln -sfn \
  "$HOME/.local/opt/zanata-cli-4.3.3/bin/zanata-cli" \
  "$HOME/.local/bin/zanata-cli"

export PATH="$HOME/.local/bin:$PATH"
hash -r
zanata-cli --version
```

새 터미널에서도 사용할 경우에만 PATH 설정을 영구 적용합니다.
사용 중인 셸에 맞는 파일 하나만 수정합니다.

```bash
# zsh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.zshrc"
source "$HOME/.zshrc"

# bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.bashrc"
source "$HOME/.bashrc"
```

`zanata.ini`는 Zanata 서버 URL과 사용자 인증 정보를 담습니다. 먼저 설정
디렉터리를 만든 뒤 다음 내용을 `$HOME/.config/zanata.ini`로 저장합니다.
실제 값은 팀에서 발급받은 정보를 사용합니다.

```bash
mkdir -p "$HOME/.config"
chmod 700 "$HOME/.config"
```

```ini
[servers]
openstack.url=https://실제-Zanata-주소/
openstack.username=실제-사용자명
openstack.key=실제-API-키
```

```bash
chmod 600 "$HOME/.config/zanata.ini"
```

### Weblate 접속 정보

핵심 마이그레이션 스크립트는 환경 변수에서 Weblate 접속 정보를 읽습니다.
Weblate에 로그인한 뒤 **사용자 메뉴 → API Access → API key**에서
토큰을 발급받습니다. `실제-API-토큰` 자리에는 발급된 토큰 문자열을 그대로
넣으며, 안내 문구 자체를 입력하지 않습니다.

```bash
export WEBLATE_URL="https://실제-Weblate-주소/"
export WEBLATE_TOKEN="실제-API-토큰"

: "${WEBLATE_URL:?WEBLATE_URL이 설정되지 않음}"
: "${WEBLATE_TOKEN:?WEBLATE_TOKEN이 설정되지 않음}"
```

`export`는 현재 셸에서 실행한 하위 스크립트에 두 값을 전달하기 위해
필요합니다. 새 터미널을 열면 다시 설정해야 하며, 실제 토큰을 저장소에
커밋하면 안 됩니다.

TLS 인증서와 토큰을 함께 확인합니다.

```bash
curl -fsS \
  -H "Authorization: Token $WEBLATE_TOKEN" \
  "${WEBLATE_URL%/}/api/" | jq
```

`CERTIFICATE_VERIFY_FAILED`가 발생하면 실제 URL과 인증서 체인을 확인합니다.
사설 CA를 사용한다면 WSL 신뢰 저장소 또는 `REQUESTS_CA_BUNDLE`에 CA
인증서를 등록합니다. 인증서 검증을 끄는 방식은 사용하지 않습니다.

`language/` 디렉터리의 언어 관리 스크립트는 별도의 `weblate.ini`를
사용합니다. Weblate에 필요한 언어가 이미 있으면 언어 동기화는 생략합니다.
언어가 없거나 plural 정의를 맞춰야 할 때만
[`language/README.md`](../language/README.md)를 참고해 수행합니다.

## 6. 프로젝트 하나를 먼저 시험하는 방법

새로운 프로젝트 유형을 처음 옮길 때는 여러 프로젝트를 동시에 실행하지
않고 한 프로젝트와 한 버전만 먼저 시험합니다.

```bash
cd /path/to/i18n-zanata-to-weblate-migration/weblate-migration

MIGRATION_PROJECT="example-project"
MIGRATION_VERSION="master"
MIGRATION_WORKSPACE="workspace"

./migration_resources.sh \
  "$MIGRATION_PROJECT" \
  "$MIGRATION_VERSION" \
  "$MIGRATION_WORKSPACE"
```

예시:

```bash
./migration_resources.sh example-project master workspace
```

| 인자 | 설명 | 기본값 |
|---|---|---|
| `project_name` | OpenStack 프로젝트 이름 | 필수 |
| `version` | Zanata 버전/프로젝트 브랜치 | `master` |
| `workspace_name` | `$HOME` 아래 작업 공간 이름 | `workspace` |

한 조합만 실행할 때는 프로젝트 목록과 버전 목록 파일을 만들 필요가 없습니다.
이 실행에서 컴포넌트 감지와 정확도 검사를 먼저 확인한 뒤 배치 범위를
확대하는 것이 효율적입니다.

> **주의:** `migration_resources.sh`만 실행하면 `logs/` 폴더가 생성되지 않습니다.
> `logs/` 폴더는 `migration_projects.sh`를 실행할 때 생성됩니다.

## 7. 여러 프로젝트와 버전을 실행하는 방법

프로젝트 목록과 버전 목록을 한 줄에 하나씩 작성합니다.

`projects.txt`:

```text
example-project-a
example-project-b
```

`versions.txt`:

```text
master
stable/2025.2
```

다음 명령으로 실행합니다.

```bash
./migration_projects.sh projects.txt versions.txt
```

배치 스크립트는 두 목록의 모든 조합을 처리합니다. 위 예시는 다음 네 조합을
실행합니다.

```text
example-project-a / master
example-project-a / stable/2025.2
example-project-b / master
example-project-b / stable/2025.2
```

프로젝트 하나와 `master` 하나만 시험하면서 배치 출력까지 확인하려면
한 줄짜리 임시 파일을 사용할 수 있습니다.

```bash
printf 'example-project\n' > /tmp/migration-projects.txt
printf 'master\n' > /tmp/migration-versions.txt

./migration_projects.sh \
  /tmp/migration-projects.txt \
  /tmp/migration-versions.txt
```

이 임시 파일은 실행 범위를 전달하는 입력일 뿐 POT나 PO를 저장하지 않습니다.
버전 파일에 `master`만 있으면 Zanata의 `stable/*` 버전은 마이그레이션하지
않습니다.

## 8. 스크립트가 수행하는 단계

| 단계 | 하는 일 | 확인할 핵심 내용 |
|---|---|---|
| 환경설정 | venv와 의존성, 작업 공간 준비 | 필수 명령과 인증 설정 |
| 클론 | 대상 OpenStack 프로젝트 클론 | 올바른 브랜치인지 확인 |
| POT/PO 준비 | `zanata.xml` 구성 후 Zanata pull | POT, PO와 로케일 목록 |
| 컴포넌트 생성 | Weblate 프로젝트·카테고리·컴포넌트와 번역 생성 | 예상 컴포넌트 누락 여부 |
| 정확도 테스트 | Weblate 결과를 Zanata 원본과 비교 | 항목 수와 내용 차이 |

### POT와 컴포넌트

POT는 Weblate 컴포넌트의 원문을 만드는 데 사용합니다. 컴포넌트 생성 후
스크립트는 다음 관계가 성립할 때까지 기다립니다.

```text
Weblate en_US total == POT의 비폐기 항목 수
```

즉, POT 파일을 전송했다는 사실만 확인하는 것이 아니라 Weblate가 POT 원문을
실제로 모두 읽었는지 확인합니다.

### PO와 번역 객체

로컬에 PO가 있는 언어마다 Weblate 번역 객체를 생성합니다. 현재 스크립트는
해당 객체의 `total > 0`이 되면 PO 업로드를 진행합니다.

```text
번역 객체 생성
    ↓
원문 항목 준비 확인
    ↓
PO 번역 내용 업로드
```

여기서 `total`은 번역 완료 수가 아니라 그 언어가 가진 전체 원문 항목
수입니다. 번역 객체가 준비됐지만 아직 PO를 올리지 않았다면 `total > 0`,
`translated == 0`일 수 있습니다.

더 엄밀한 조건은 다음과 같으며 후속 개선 대상으로 볼 수 있습니다.

```text
대상 언어 total == en_US total == POT 항목 수
```

### 정확도 검사

PO 업로드가 끝나면 Weblate 프로젝트를 내려받아 언어별로 다음 항목을
검사합니다.

1. Zanata와 Weblate에 번역 파일이 모두 존재하는가
2. fuzzy와 미번역 수가 예상치 않게 증가하지 않았는가
3. 번역문의 placeholder가 보존됐는가
4. 전체 항목 수와 번역된 항목 수가 같은가
5. `msgid`, `msgctxt`, singular/plural `msgstr`이 같은가
6. `msgfmt --check` 형식 검사를 통과하는가

## 9. 결과 확인과 공유

### 콘솔과 로그

콘솔에서 `✓`, `✗`, `⏳`로 단계와 컴포넌트·언어별 진행 상태를 확인할 수
있습니다. 상세 로그는 다음 위치에 생성됩니다.

```text
weblate-migration/logs/<project>/
├── project.<timestamp>.log
└── error.<timestamp>.log
```

최신 오류 로그를 확인하는 예시는 다음과 같습니다.

```bash
MIGRATION_PROJECT="example-project"
less "$(ls -1t "logs/$MIGRATION_PROJECT"/error.*.log | head -1)"
```

구조화된 정확도 검사 결과는 작업 공간의 다음 파일에 누적됩니다.

```bash
MIGRATION_WORKSPACE="workspace"
less "$HOME/$MIGRATION_WORKSPACE/projects/$MIGRATION_PROJECT/result.jsonl"
```

현재 저장소에 `aggregate_report.py`가 없는 버전에서는 마지막 Migration
Report 생성만 실패할 수 있습니다. 이 경고는 앞선 마이그레이션 자체의
결과와 구분하고 `logs/`와 `result.jsonl`을 확인합니다.

### 팀 공유용 결과 표

각 담당자는 최소한 다음 내용을 같은 형식으로 공유합니다.

| 프로젝트 | 버전 | 컴포넌트 | 로케일 | 업로드 | 정확도 | 비고 |
|---|---|---|---|---|---|---|
| `example` | `master` | `releasenotes` | `fr` | 성공 | 실패 | 끝 공백 차이 1건 |

다음 정보도 함께 남깁니다.

- 실행 시각과 사용한 브랜치/커밋
- 사용한 Weblate 인스턴스와 버전
- 감지된 컴포넌트 전체 목록
- 대상 로케일 전체 목록
- `error.*.log`의 핵심 오류
- 재실행 또는 수동 API 요청 여부
- 별도로 생성한 이슈 번호

토큰과 인증 파일 내용은 공유하지 않습니다.

## 10. 자주 혼동하는 부분

### 언어 정의 동기화는 항상 필요한가?

아닙니다. Weblate에 필요한 로케일과 plural 정의가 이미 있으면 건너뜁니다.
언어 관리 스크립트는 관리자 권한이 필요한 별도 작업입니다.

### `WEBLATE_URL`과 `WEBLATE_TOKEN`은 왜 export하는가?

마이그레이션을 구성하는 여러 셸·Python 하위 프로세스가 같은 접속 정보를
읽어야 하기 때문입니다.

### POT/PO가 다운로드되지 않았는데 `POT 생성 완료`로 표시되는가?

현재 스크립트 버전에서는 `zanata-cli pull`이 실패해도 그 종료 상태가 다음
단계까지 전달되지 않아 `POT 생성 완료`가 표시될 수 있습니다. 이 메시지만
보고 다운로드 성공으로 판단하지 말고 프로젝트 로그와 실제 파일을 함께
확인합니다.

로그에 다음 예외가 있으면 Zanata 서버에 리소스가 없는 것이 아니라 Zanata
CLI가 호환되지 않는 Java로 실행된 것입니다.

```text
javax.xml.bind.JAXBException
Caused by: java.lang.ClassNotFoundException:
com.sun.xml.internal.bind.v2.ContextFactory
```

이 경우 [Java 8 준비](#java-8-준비)에 따라 `JAVA_HOME`과 `PATH`를 Java 8로
설정한 뒤 같은 마이그레이션 명령을 다시 실행합니다. 정상적인 pull 로그에는
최소한 다음 내용이 나타납니다.

```text
Pulling N of N docs for this module from the server
Writing source file for document ...
```

실제 POT 파일도 확인합니다. 변수 값은 실행에 사용한 작업 공간과 프로젝트로
바꿉니다.

```bash
MIGRATION_WORKSPACE="workspace"
MIGRATION_PROJECT="example-project"

find "$HOME/$MIGRATION_WORKSPACE/projects/$MIGRATION_PROJECT/pot" \
  -type f -name '*.pot' -print
```

Java 8인데도 `Pulling N of N docs`가 나타나지 않으면 로그의 첫 번째
`[ERROR]`를 기준으로 인증 설정, 프로젝트·버전 이름, 서버 연결을 차례로
확인합니다. `zanata-cli --version` 성공만으로는 실제 pull 성공을 보장하지
않습니다.

### HTTP `200`이면 PO 업로드 성공인가?

항상 그렇지는 않습니다. Weblate가 `200`과 함께 `result=false`,
`accepted=0`, `not_found>0`을 반환할 수 있습니다. 스크립트는 응답 본문의
`result`까지 확인합니다.

### 정확도 검사 실패는 모두 데이터 손실인가?

아닙니다. Weblate가 끝 공백이나 말줄임표를 정상화해서 엄격한 문자열 비교가
실패할 수도 있습니다. 원문과 번역문을 직접 확인해 다음 중 하나로
분류합니다.

- 실제 번역 누락 또는 변경
- fuzzy/plural 구조 손실
- Weblate 자동 정상화
- 문자 인코딩 손상

### 다시 시험하려면 항상 Weblate 프로젝트를 삭제해야 하는가?

아닙니다. 스크립트는 이미 존재하는 프로젝트·컴포넌트·번역을 확인하므로,
부분 실패는 먼저 같은 명령으로 재실행할 수 있습니다. 신규 생성 경로를
처음부터 검증해야 할 때만 개인 테스트 서버에서 프로젝트를 삭제합니다.

## 11. 현재 확인해야 할 제한사항

- `zanata-cli pull` 실패가 즉시 전체 실패로 처리되지 않을 수 있습니다.
  `POT 생성 완료` 메시지와 별도로 로그의 pull 결과와 `pot/` 아래 실제
  `*.pot` 파일을 확인합니다.
- 프로젝트 구조에 따라 자동 감지가 `releasenotes`만 찾고 `core`나 문서
  컴포넌트를 빠뜨릴 수 있습니다. `Components to migrate`를 반드시 예상
  목록과 비교합니다.
- 대상 번역 객체의 준비 조건은 현재 `total > 0`입니다. 대규모 컴포넌트에서
  부분 준비 가능성을 배제하려면 POT 수와의 정확한 일치를 확인하는 개선이
  필요합니다.
- Weblate의 자동 fixup으로 원본과 문장 표현이 달라질 수 있습니다. 허용할
  차이의 기준을 팀에서 정해야 합니다.
- 요약 보고서 생성 파일이 누락된 버전에서는 로그와 `result.jsonl`을 직접
  확인해야 합니다.

## 12. 협업 권장 방식

1. 프로젝트와 버전 조합을 담당자별로 나눕니다.
2. 새로운 프로젝트 유형은 한 조합만 먼저 시험합니다.
3. 예상 컴포넌트와 로케일 목록을 실행 전에 기록합니다.
4. 스크립트를 실행하고 공통 결과 표를 작성합니다.
5. 실패는 서버·컴포넌트·로케일·단계 단위로 분리합니다.
6. 재현 가능한 명령과 로그 일부를 포함해 GitHub 이슈를 만듭니다.
7. 공통 스크립트 수정은 별도 브랜치에서 테스트한 뒤 PR로 공유합니다.
8. 수정 후 같은 프로젝트 한 조합으로 재검증하고, 통과하면 배치를
   재개합니다.

수동으로 Weblate 데이터를 변경했다면 어떤 API 또는 UI 작업을 했는지 반드시
기록합니다. 그렇지 않으면 다음 실행 결과가 스크립트 수정 때문인지 수동 작업
때문인지 구분할 수 없습니다.

## 13. 시작 체크리스트

- [ ] 담당 프로젝트와 버전을 정했다.
- [ ] 예상 컴포넌트와 로케일 목록을 알고 있다.
- [ ] Zanata CLI를 실행할 Java가 8(`1.8`)인지 확인했다.
- [ ] `zanata-cli`와 `zanata.ini`를 확인했다.
- [ ] Weblate URL과 토큰을 현재 셸에 export했다.
- [ ] 필요한 Weblate 언어가 존재하는지 확인했다.
- [ ] 처음 다루는 프로젝트라면 한 조합만 먼저 실행한다.
- [ ] 실행 후 `error.*.log`와 `result.jsonl`을 확인한다.
- [ ] pull 로그와 `pot/` 아래 실제 POT 파일을 확인했다.
- [ ] 감지된 컴포넌트가 예상 목록과 일치하는지 확인한다.
- [ ] 업로드 성공과 정확도 검사 성공을 구분해서 기록한다.
- [ ] 실패 시 재현 명령, 로그와 이슈 번호를 공유한다.

## 참고 문서

- [`migration-guide.md`](migration-guide.md) — 설치와 실행을 포함한 초보자용
  상세 가이드
- [`horizon-test.md`](horizon-test.md) — 실제 프로젝트 검증 사례
- [`enhance-migration-accuracy.md`](enhance-migration-accuracy.md) — 정확도
  검사 개선 방향
- [Weblate REST API](https://docs.weblate.org/en/latest/api.html)
- [Weblate 파일 업로드 방식](https://docs.weblate.org/en/latest/user/files.html)
