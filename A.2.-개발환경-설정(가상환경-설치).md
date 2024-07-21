# python

python 3.8 기준으로 진행.

```
$ python -V
python 3.8.6
```

# 파이썬 가상환경 비교

## 1. pipenv

pipfile.lock 파일을 기반으로 패키지 관리. 
파이썬에서 공식으로 권장하는 가상환경 모듈.

* lock 파일로 패키지 관리할시 장점?
  - virtualenv로 가상환경을 생성하면서 pip으로 패키지를 자동으로 설치
  - lock파일의 해쉬로 안전한 버전 관리 가능.
  - pip으로 패키지를 설치/추가하면 자동으로 pipfile에 변경사항 반영

### 1-1. pipenv 설치

pipenv는 별도로 설치필요.

```
$ pip install pipenv
```

### 1-2. 가상환경 생성/제거

가상환경 생성/제거 시 원하는 파이썬 버전 입력

```
$ pipenv --python 3.X  # 생성
$ pipenv --rm          # 제거
```

### 1-3. 가상환경 실행

shell로 실행하는 경우 가상환경이 활성화된 터미널이 열리고, run은 스크립트 또는 명령어를 가상환경에서 실행만 하고 가상환경을 활성화하지는 않는 방법.

```
# Run shell
$ pipenv shell

# Rum custom commands
$ pipenv run COMMANDS...
```

### 1-4. 가상환경 종료

가상환경을 종료하려면 해당 터미널 빠져나오면 된다.

```
$ exit
```

### 1-5. 패키지 관리

lock파일을 통해 패키지 관리가 이루어짐. 

lock파일을 만들기 위한 명세가 바로 pipfile.

requirements.txt와 비슷하다고 보면된다.

* pipfile 구조

```
[[source]]
url = "https://pypi.org/simple"
verify_ssl = true
name = "pypi"

[packages]
bs4 = "*"
selenium = "*"
requests = "*"
cloudinary = "*"

[dev-packages]
python-dotenv = "*"

[requires]
python_version = "3.8"
```

packages는 실제 프로덕션에 사용되는 패키지들의 명세.

패지키명 뒤에 "*"과 같이 표시해 항상 최신 버전을 사용할수 있다.

dev-packages는 개발 환경에서만 필요한 패키지를 나타낸다.

가산황경에 패키지를 설치하는 방법과 배포를 위해 현재 설치된 패키지의 lock파일을 만드는 과정은 다음과 같다.

```
$ pipenv install numpy pandas matplotlib
$ pipenv lock
```

이미 pipfile이 있는 경우는 pipenv install 만 하면 해당 파일의 스펙대로 가상환경을 생성하고 패키지를 자동으로 설치해준다.

## 2. venv

파이썬에 내장되어 있는 가상환경 모듈. PEP 405 에서 제안되었고, python 3.5 이후부터는 파이썬 표준 라이브러리에 들어가 있는 가상환경 생성방법. pip이 내장되어 있어 매우 편리하다.

### 2-1. 가상환경 생성

```
$ python3 -m venv ENV_NAME
```

### 2-2. 가상환경 실행

```
$ source ENV_NAME/bin/activate
```

### 2-3. 가상환경 종료

```
$ deactivate
```

### 2-4. 패키지 관리

패키지관리는 pip와 requirements.txt로 한다.

```
# 설치
$ pip3 install -r requirements.txt

# Lock
$ pip3 freeze > requirements.txt
```

패키지를 추가,삭제,변경하더라도 requirements.txt는 변하지 않기 때문에 주의해야 한다.

## 3. pyenv-virtualenv

pyenv의 플로그인으로, virtualenv를 이용해 가상환경을 관리해준다. 파이썬 버전을 쉽게 변경할 수 있다는 장점이 있어서 편리하다.

### 3-1. 설치

```
$ pip3 install pyenv
```

### 3-2. 가상환경 생성

```
$ pyenv virtualenv ENV_NAME
```

### 3-3. 가상환경 실행

```
$ pyenv activate ENV_NAME
```

### 3-4. 가상환경 종료

```
$ pyenv deactivate
```

### 3-5. 패키지 관리

패키지관리는 pip와 requiremnets.txt로 한다.

```
# 설치
$ pip3 install -r requirements.txt

# Lock
$ pip3 freeze > requirements.txt
```

## 4. anaconda(conda)

머신러닝, 데이터과학 분야의 다양한 라이브러리들이 설치된 런타임인 아나콘다 파이썬에서 기본적으로 제공되는 가상환경 모듈. 하지만 아래 이슈가 있으니 주의할것.

  - 라이센스 문제 : 팀/회사 등에서 사용 시 라이센스를 구매해야함.
  - 기본 의존성 문제 : pandas, numpy 등이 기본 설치되어 있기 때문에 가상환경 크기가 커짐.
  - 호환성 문제 : conda 패키지의 크기가 크고, 베이스 이미지와 호환되지 않는 경우가 있어서 도커 이미지를 빌드하기 번거로움

즉, 머신러닝 이외에는 아나콘다를 사용하지 말고, 다른 가상환경을 만들고 그 안에서 의존성을 새로 설치하는게 더 가볍고 정확하다.

### 4-1. 가상환경 생성

```
$ conda create -n ENV_NAME python=3.X
```

### 4-2. 가상환경 실행

```
$ source activate
```

### 4-3. 가상환경 종료

```
$ source deactivate
```

### 4-4. 패키지 관리

```
# 설치
$ conda env create -f conda_requirements.txt

# Lock
$ conda env export > conda_requirements.txt
```

## 5. virtualenv

내장 모듈 venv 와 동일한 역할을 하는 서드파티 도구. venv와 비교해서 여러 가지 추가적인 기능을 제공하지만, 굳이 써야 할 필요성을 느끼지 못하고 있다.

### 5-1. 설치

```
$ pip3 install virtualenv
```

### 5-2. 가상환경 생성

```
$ virtualenv ENV_NAME
```

### 5-3. 가상환경 실행

```
$ source ENV_NAME/bin/activate
```

### 5-4. 가상환경 종료

```
$ deactivate
```

### 5-5. 패키지 관리

패키지 관리는 pip와 requirements.txt로 한다.

```
# 설치
$ pip3 install -r requirements.txt

# Lock
$ pip3 freeze > requirements.txt
```

## pyenv?

pyenv 는 컴퓨터 하나에 여러 버전의 파이썬을 설치하고 관리할 수 있는 도구다. 보통 파이썬을 설치하면 경로(PATH)에 파이썬 바이너리가 연결되어서 python 혹은 python3 와 같은 명령어로 터미널에서 실행하게 되는데, 파이썬 버전을 여러 개 설치하면 이 경로가 꼬이는 경우가 많이 발생한다. 하지만 pyenv를 사용하면 내가 원하는 파이썬 버전을 전역적 또는 지역적으로 설정할 수 있기 때문에 이런 문제를 해결할 수 있게 된다.

따라서 **pyenv로 파이썬 버전을 관리하고, 가상환경은 위에서 설명한 pipenv, venv, pyenv-virtualenv 등을 사용하면 깔끔하게 파이썬 버전과 가상환경을 관리할 수 있게 된다.**

### python 버전관리

```
$ pyenv versions

  system
  3.7.7
 *3.7.9 (set by /Users/jspark/.pyenv/version)
  3.8.6
```

- [window](https://github.com/pyenv-win/pyenv-win)
- [choco 플랫폼](https://thekkom.tistory.com/69)

### pyenv 환경변수 추가

PowerShell을 열고 이하 입력

```
$ [System.Environment]::SetEnvironmentVariable('PYENV',$env:USERPROFILE + "\.pyenv\pyenv-win\","User")
$ [System.Environment]::SetEnvironmentVariable('PYENV_ROOT',$env:USERPROFILE + "\.pyenv\pyenv-win\","User")
$ [System.Environment]::SetEnvironmentVariable('PYENV_HOME',$env:USERPROFILE + "\.pyenv\pyenv-win\","User")
$ [System.Environment]::SetEnvironmentVariable('path', $env:USERPROFILE + "\.pyenv\pyenv-win\bin;" + $env:USERPROFILE + "\.pyenv\pyenv-win\shims;" + [System.Environment]::GetEnvironmentVariable('path', "User"),"User")
```


## Docker

개발 및 프로덕션 디플로이 환경 구축

- [docker for mac](https://docs.docker.com/docker-for-mac/install/)
- [docker for window](https://docs.docker.com/docker-for-windows/install/)

## Docker-compose

도커 관리 툴

- [version 1.28.5](https://docs.docker.com/compose/install/)
