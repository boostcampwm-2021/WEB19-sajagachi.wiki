# 문제 상황

ARM64 아키텍처인 M1 맥에서 npm으로 `link-preview-generator` 모듈을 설치하고자 하니 다음과 같은 에러가 발생한다.

```
The chromium binary is not available for arm64:
If you are on Ubuntu, you can install with:

 apt-get install chromium-browser

path-to-project/node_modules/puppeteer/lib/cjs/puppeteer/node/BrowserFetcher.js:112
            throw new Error();
```

아마 `link-preview-generator`가 의존성을 갖는 `puppeteer`가 설치되는 도중에 Chromium 라이브러리를 찾을 수 없어 발생하는 문제로 보인다.

# 해결법

[참고자료: Installation fails on Apple Silicon / M1](https://github.com/puppeteer/puppeteer/issues/6622)

1. `chromium`을 설치
```
# 설치
brew install chromium

# 설치 확인
which chromium
```
2. `~/.zshrc` 파일에 다음 내용을 추가해 환경 변수를 설정
```
export PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true
export PUPPETEER_EXECUTABLE_PATH=`which chromium`
```
3. `source ~/.zshrc` 후 터미널을 재시작하고, `npm i link-preview-generator` 재시도
4. 이래도 안된다면, 터미널을 Rosetta 2로 실행하고 1번 과정부터 다시 해보기