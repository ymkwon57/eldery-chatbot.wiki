# ELSA 챗봇 서버
Written by [Byungkyu Choi](http://www.github.com/gyukebox)

독거 노인을 위한 챗봇 ELSA 의 서버 소스 코드입니다.

## Features

### 일반적인 상황 (WIP)

- 사용자의 응답에 따라 해당 말문의 의도 분석 (WIP)

### 식사 상황

- 상황인지 기반 푸시 알림 (사용자 상황 인지, 식사 상황 인지)
- 사용자의 응답에 따른 적절한 대화문 생성

## Setup

이 저장소를 복제합니다.

```
$ git clone https://github.com/gyukebox/elsa-server
```

이 저장소는 `pipenv` 를 활용하여 패키지 관리를 진행중입니다.  
`pipenv` 가 설치되어 있지 않다면 다음 명령어를 사용하여 설치해줍니다:

```
$ python3 -m pip install virtualenv pipenv
```

그 다음, `pipenv` 환경을 만들고 패키지를 설치해줍니다.  
`pipenv` 환경을 이미 생성하신 경우라면, 첫 줄은 건너뛰셔도 괜찮습니다.

```
$ pipenv --python 3.6
$ pipenv sync
```

마지막으로, `Mecab` 활용을 위하여 다음 명령어를 실행해줍니다. (`Mecab` 은 리눅스에서만 활용 가능합니다.)

```
$ pipenv shell
$ bash <(curl -s https://raw.githubusercontent.com/konlpy/konlpy/master/scripts/mecab.sh)
```

## Development Server

개발 서버를 실행하기 전에, 데이터베이스에 변경 사항이 있는지 체크하고, 변경 사항이 있다면 적용해야 합니다.  
다음 명령어를 통하여 적용할 수 있습니다:

```
$ python manage.py migrate
```

완료 후, 다음 명령어를 통하여 개발 서버를 실행할 수 있습니다.

```
$ python manage.py runserver
```

그 후, http://127.0.0.1:8000 으로 접속하시면 서버에 대한 간단한 문서를 열람하실 수 있습니다.


## Running Tests

테스트를 돌려볼 수 있습니다.

### Response Generator

응답 생성기에 대한 테스트를 하는 방법은 다음과 같습니다:
1. `sample-sentences.txt` 파일에 예시 문장들을 넣습니다. 가령, "비빔밥이 맛있어" 같이 넣으시면 됩니다.  
한 줄 당 하나의 문장만 넣으셔야 합니다.
2. 다음 명령어를 실행하여 테스트를 실행합니다:  
```bash
$ pipenv shell
$ python manage.py test
```
3. `sample-responses.txt` 파일에 응답들이 나와 있을 겁니다. 줄 별로 비교해 보시면 됩니다.

## Deployment

배포하기 전에, AWS EC2 key pair 를 가지고 있는지 확인합니다.  
그 이후는, OS에 따라 다르게 됩니다.

### MacOS / Linux

SSH를 이용하여 EC2에 접속해야 합니다. 다음 명령어를 실행합니다.

```
$ ssh -i ~/.ssh/ELSApair.pem ubuntu@13.125.255.9
```

접속이 성공하면 리눅스에서 `/home/ubuntu` 디렉토리에 위치하게 됩니다. 현재 코드들은 `project` 폴더 안에 존재하고 있습니다.  
코드를 내려받은 후 서버를 재시작해주면 됩니다. 다음 명령어를 실행합시다:

```
$ cd project
$ git pull origin master

$ sudo systemctl restart uwsgi
$ sudo systemctl restart nginx
```

만약, `nginx.conf` 설정을 바꾸셨다면, 다음의 명령어도 추가로 실행해주셔야 합니다:

```
$ sudo cp build/nginx.conf /etc/nginx/sites-available/nginx.conf
$ sudo ln -s /etc/nginx/sites-available/nginx.conf /etc/nginx/sites-enabled/nginx.conf

$ sudo systemctl daemon reload
$ sudo systemctl restart uwsgi
$ sudo systemctl restart nginx
```

### Windows

Windows 에서는 기본 `ssh` 명령어를 사용할 수 없으므로, PuTTY를 활용하여 접속해야 합니다.  
PuTTY를 활용하는 방법은 [다음](https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/putty.html) 을 활용하시거나, 별도로 준비된 자료를 참고하십시오.

그 이후 작업들은 위와 동일합니다.

### Deployment Script

위의 명령어를 한 데 모아놓은 배포용 스크립트가 홈 폴더에 위치하고 있습니다.  

```
$ deploy.sh
```

로 실행하시면 위의 과정을 자동으로 밟게 됩니다.

## Environment

현재 서버 환경 (OS 포함) 및 주요 파이썬 패키지들의 버전명들이 명시되어 있습니다.  
위의 버전을 반드시 지킬 필요는 없으며, Python 3.6 이상, Django 2.0 이상이면 무관합니다.

- Ubuntu 18.04
- Python 3.6
- Django 2.1
- Django Rest Framework 3.9
- Firebase Admin SDK 2.13
- KoNLPy 0.5.1, Mecab 0.9

## API Docs

WIP - API Docs 란 URL과 HTTP method 별로,

- 어떤 요청 데이터를 기대하는지
- 어떤 처리를 하는지
- 어떤 응답 데이터를 리턴하게 되는지

를 기술해놓는 문서입니다.

## Configure

1. 데이터 수정

- ./ELSA-server/data 폴더
  - 음식 : food100.csv
  - 맛 : tastes.csv + taste_dict.json (csv파일을 json형태로, 형태 변형)
  - 영양소 : nutritiants.csv

1. NLP 함수 수정

- ./ELSA-server/nlp/response.py
  - tag_db_with_similarity() : 음식, 맛표현 keyword 추출 함수
    - pos_for_food, pos_for_taste 상황에 맞게 조절