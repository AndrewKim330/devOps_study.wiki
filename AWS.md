## AWS 로그인
<!--
AWS management console에 로그인. 루트 사용자로 로그인

우상단에 region 서울로 정하자.

좌상단 서비스 메뉴 팝업 내려보면 모든 서비스 볼 수 있음. 개많네 ㄷㄷ..

어떤 개별 서비스 좌측에 별 있는데 즐겨찾기 기능. 별 체크해놓으면 왼쪽 즐겨찾기에 뜸

-->

## AWS free-tier
<!--

사용량에 따라 과금되는 시스템.

saving plan. 약정해서 종량과금제보다 싸게 쓰는거. 특정 서비스에 적용 가능

규모의 경제. 특정 서비스 많이 사용할 수록 더 적은 단위비용 지불

프리티어에서도 서비스 별로 정책이 다름. 그냥 무료도 있고 12개월 무료도 있고 평가판도 있고.

프리티어 에서는 한도 조심해야지.

평소 리소스 사용량 모니터링 하면 좋음.


EC2. 대표적인 프리 티어 서비스
12개월 무료.
t2.micro 타입 인스턴스? 뭔말이여...
윈도우, 리눅스 지원하며 각각 계산. 각각 월별 750시간씩
보통 EBS 저장소 같이 만듬. 이것도 독자적인 서비스라서 과금. 한달 30기가 제한 체크해보기.
공인 IP를 위해 사용한 Elastic IP는 모두 EC2 인스턴스에 연결되어 있는가? 미사용중인 Elastic IP는 과금? 아직 모르겠다...
EC2 인스턴스가 수신하는 트래픽 무료. 송신 트래픽 1기가 무료.
T2 계열 인스턴스의 무제한 크레딧 방식을 활성화하지말것.

S3
12개월 무료. 매달 표준 스토리지 5기가 제공.
15기가 데이터 송신
2만건 GET, 2000 put,copy,post,list 요청

VPC
무료.
뭐 엄청 많은 리소스 가지고 있음. 이거도 모르겠다... 가상 네트워크 구성하기 위한 서비스라네. 
네트워크 사용량은 과금될 수 있기 때문에 트래픽 주의할것.

IAM
접근제어 서비스. AWS 사용하기 위한 서비스라서 과금 안됨.

-->

## AWS 계정 SSH key 등록 & EC2 접속 방법

<!--

EC2 서비스 선택 후 네트워크 및 보안 > 키페어 하면 키페어 생성됨. 비대칭키라서 키페어. 개인키는 접속하는 주체(사용자)가 보유. 공개키는 접속하려는 대상(EC2)

기존 키페어 등록도 가능

EC2 머신 생성 해보자. 인스턴스 > 인스턴스 생성 Ubuntu. public IP 활성화 해줘야.

ssh -i ./키이름 ubuntu@IP주소로 접속해보자.

처음 하면 실패. SSH 키는 보안키로 중요한 키임. 권한을 최소 권한으로 설정해줘야됨. ls -l 하면 권한 볼 수 있음. 첫번째 3개가 소유자권한 두번째 3개가 그룹 권한 세번째가 그 외. 여튼 여기서 소유자 읽기쓰기 제외하고 나머지들에 대해서는 권한 다 삭제해줘야됨.

chmod 600 키이름

ls -l 해서 보면 권한 없어진거 확인할 수 있음.

이 뒤에 똑같이 ssh 해보면 잘 됨.

-->

## AWS CLI tools
<!--

brew install awscli로 설치

aws access key 필요.

로그인해서 보안자격증명 > 액세스 관리 > 액세스 키에서 키 확인하고 다운 받을 수 있지.

CLI 자격증명 설정하는데 우선순위 있음. 

*CLI 명령어 옵션 > *환경 변수 > CLI 자격증명 파일 > CLI 설정 파일 > 컨테이너 자격증명(ECS) > *인스턴스 프로파일 자격증명(EC2)
*표시한 것이 실무에서 자주 쓰이는 것들

CLI 명령어
--profile 이용해서 프로파일 설정

CLI 설정 파일
~/.aws/config에 위치함
코드편집기로 해당 파일 들어가서

[default]
aws_access_key_id=아이디
aws_secret_access_key=비밀키

요런식으로 넣어주면 됨.

그리고 aws sts get-caller-identity로 계정 ID 확인할 수 있음.

그리고 다른 정보도 넣어줄 수 있음. 특히 리전 설정. AWS는 일부 소수 글로벌 서비스 제외하면 대부분 리전 서비스. 사전에 기본 리전 설정 안해주면 뭐 할때마다 리전 설정 명령어 넣어줘야됨. 설정파일에 설정값 넣어주면 편하지.

하나 예를 들어보자.

aws ec2 describe-key-pairs 
ec2 키페어 볼 수 있음. 근데 리전 없으면 지정해줘야됨.
aws ec2 describe-key-pairs --region ap-northeast-2 요딴식으로

그래서 설정파일 안에 region=ap_northeast-2 요렇게 추가해주면 --region 안넣어줘도 됨

출력 형태도 정할 수 있음. 기본적으로 json 형태. text, table, yaml등으로 출력할 수 있음. 요거도 --output 옵션 넣어서 출력 방법 정할 수 있는데, 설정파일 안에 추가해줄 수 있음
output=yaml 이런식으로

프로파일 설정 가능. default 말고 다른 여러 계정 사용가능. 실무에서 많이 쓴다고.
- 여러 aws 계정 운영
- 동일 계정 내에 여러 리전 운영
- 동일 계정 내에서 여러 IAM 역할 전환 수행
- AWS SSO 조직 내 SSO 역할 수행

aws configure get region 명령어 사용하면 현재 프로파일이 돌아가는 리전 볼 수 있음

aws configure get region --profile 프로파일명 하면 특정 프로파일의 리전정보 볼 수 있고.


환경변수
access_key, 사용자 프로파일 등

export AWS_PROFILE=ap-north-northeast-1 해서 환경 변수 불러오기 하면 리전 확인할 수 있음.

aws configure get region 해보면 northeast-1 나오겠지.

인스턴스 프로파일
IAM 역할을 EC2 머신에 부여하기 위해. EC2 내에서 AWS 서비스에 대한 권한을 수행할 수 있게 됨



기본적인 awscli 명령어 구조

aws <command> <subcommand> [options and parameters] 요딴식으로.

aws --version 버전확인

aws help 그냥 cli에 대한 도움말

aws <command> help 해당 command에 대한 도움말

aws <command> <subcommand> help 해당 subcommand에 대한 도움말

디버그 모드 활성화

예를들어, aws sts get-caller-identity -- debug 해보면 로그 개많이 찍히네 ㅋㅋㅋㅋ 호출될때 디버그 메시지들 다 볼 수 있음

현재 자격증명 정보 확인

aws sts get-caller-identity

-->

## AWS CLI 도구 설치 (ubuntu)
<!--

ubuntu 안깔려 있으니 docker 컨테이너 위에서 돌리자...

- docker search ubuntu
- docker pull ubuntu:latest
- docker run --rm -it --entrypoint /bin/sh ubuntu

terminal 상에서 요렇게 치니까 ubuntu 돌려지네. 별명도 붙여주면 더 좋을듯..

그래서 sudo apt update 쳤는데 sudo 없다고? 음... 처음 겪어보는거라... 검색해보니
https://yongho1037.tistory.com/720
요기꺼 따라하니까 되네
그래서 다시,

- sudo apt update
- sudo apt install unzip build-essential curl

압축 풀어주는건가... curl은 uri에서 데이터 받아오려고 하는거같고. build-essential은 찾아보자...

여튼 요거하고 
https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
요기에 있는 AWS-cli 설치 커맨드 3줄 있는거 설치하면 됨... 설치했는데 잘 안되네... 그리고 도커 exit하니까 컨테이너없어지고... 다시 해보자...

-->

## AWS 계정 MFA 활성화

<!--

MFA(Multi Factor Authentication). 다단계 인증임. 정규 자격증명 방법 이외에 서비스 제공자가 추가 지원하는 추가 보안 인증 방법 수행하는 것. 쉽게는 SMS나 이메일, ARS 같은거 있고 OTP 같은거도 이거에 해당됨. 추가 보안 레이어를 구축해서 보안사고에 대비하려고 하는거지.

AWS에서의 다단계 인증은 루트 계정하고 IAM 사용자계정을 적용할 수 있음. 실습에서 이용하는건 루트계정.
지원하는 MFA 유형은 네가지.
- 가상 MFA 디바이스
스마트폰 또는 기타 디바이스에서 실행되고 물리적 디바이스를 에뮬레이션하는 소프트웨어 어플리케이션. 쉽게 생각하면 OTP같은걸 소프트웨어적으로 에뮬레이션 하는거.
google authenticator, authy, 1password 등. 구글꺼는 개인적으로 추천하지않는다? ㅋㅋㅋ 폰에 이거 넣고다니면서 쓰다가 폰 잃어버리는 경우 복구할수 있는 방법이 거의 없다고.
- U2F 보안 키
YubiKey와 같이 USB 포트에 연결하는 디바이스
- 다른 하드웨어 MFA 디바이스
동기화된 1회 암호 알고리즘에 따라 여섯 자리 숫자 코드를 생성하는 하드웨어 디바이스. OTP 비슷한거
- SMS 문자 메시지 기반 MFA
IAM 사용자만 사용 가능

AWS 콘솔에서 내 계정의 보안자격증명에 들어가면 다단계인증 적용할 수 있음. MFA 들어가서 활성화 하면 됨. 루트 계정이라서 SMS 없다고. 가상으로. MFA 디바이스 할당. QR코드 찍거나 비밀키 입력하면 된다고. QR코드가 쉽다고. Authy 앱 들어가서 QR 찍고 나오는 토큰 연속으로 두개 입력하면 등록 완료. 이 뒤에는 로그인 하려면 authy에서 코드 받아와서 적어야 로그인됨

-->

## AWS 비용 이슈 대처법
<!--

실습후에 리소스 지워야지... 해킹 발생할수도 있고..

프리티어 사용량 알림 설정할 수 있음. 계정 - 결제 기본 설정들어가면 프리티어 사용량 알림 받기에서 메일 주소 입력하면 됨.

그리고 결제 경보 설정할 수 있음. cloudWatch. 로그, 메트릭, 경보, 이벤트를 다룰 수 있음. 경보의 지표, 조건 설정 가능.
결제경보 어케설정하는지 검색해보자...

테스트 전 비용 검토해볼수 있음.
VPC요금, 비용계산기 등. AWS 서비스를 사용한다면 서비스별 비용 페이지와 비용 계산기를 사전 검토하는 습관 가지도록 해야...

테스트 후 리소스 정리. 개별 리소스 사용하더라도 여러가지 리소스가 생성될 수 있음. 생성은 한 번 해도 삭제는 다 삭제될때까지 여러번 해야될 수도. aws-nuke 이용하면 전체 리소스 제거 가능.

프리티어 계정 만료된 경우 아이디 뒤에 +??? 접미사 붙여서 새로운 메일 주소생성할 수 있음. 이렇게 하면 +뒤에 어떤게 오든지 +앞에 있는 주소로 이메일 수신할 수 있음.

-->