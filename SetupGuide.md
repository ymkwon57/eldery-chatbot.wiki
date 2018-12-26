## Client

1. 이 저장소를 클론합니다.
   `elsa-client` 이라는 폴더 하에 모든 코드들이 다운받아집니다.

```
$ git clone https://github.com/eungbean/ELSA
$ cd elsa-client
```

2. `npm`을 이용하여 패키지를 설치하고 빌드합니다.

```
$ npm install
$ npm run build
```

3. Development Server
개발 서버는 다음과 같이 실행합니다.

```
$ npm run devstart
```
잠시 후 브라우저가 열리고 httpL//localhost:3000 으로 접속할 수 있습니다.

## Situation Recognition
4. requirement를 설치합니다.
```
pip install -r requirement.txt
```

5. 다음 명령어를 실행해 음식 인식을 실행합니다.
```
$ python main.py
```

# Server
AWS에 deploy되어 있으므로 따로 설치할 필요 없습니다.