# ELSA 챗봇 클라이언트 (웹 브라우저 실행)
Written by [Byungkyu Choi](http://www.github.com/gyukebox)

독거 노인을 위한 챗봇 ELSA 의 클라이언트 소스 코드입니다.  
이 코드는 브라우저에서 실행될 것으로 가정하고 작성되었으며, 현재는 **Chrome 브라우저에서만 작동합니다**.

## Features

- 사람 인지 기반 인사
- 음식 인지 기반 대화 시작
- 사용자의 응답에 맞춘 대화 이어나가기

## Setup

1. 이 저장소를 클론합니다.
   `elsa-client` 이라는 폴더 하에 모든 코드들이 다운받아집니다.

```
$ git clone https://github.com/gyukebox/elsa-client
```

2. `npm`을 이용하여 패키지를 설치해줍니다.

```
$ npm install
```

## Development Server

개발 서버는 `npm run devstart` 명령어로 실행하실 수 있습니다.  
실행하시면 잠시 후 브라우저가 열리고, http://localhost:3000 으로 접속하실 수 있습니다.

## Build and Deploy

### Build

다음 명령어를 입력해줍니다:

```
$ npm run build
```

그렇게 되면 `build` 안에 빌드 완료된 내용물이 들어가게 됩니다.

### Deploy (WIP)

배포는 현재 AWS S3 을 이용하여 진행하고 있으며, 도중 문제가 발생하여 해결 중에 있습니다.  
다음 명령어를 통하여 배포를 진행하실 수 있습니다:

```
$ npm run deploy
```
