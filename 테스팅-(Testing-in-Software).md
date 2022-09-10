## Target User
- 소프트웨어 엔지니어링 지식을 알고 싶은 미래의 ML/AI 엔지니어

## Why you need to know
- 실제 비즈니스에 모델을 배포해서 적용할 때에는 학습 단계와는 달리 고려해야할 점들이 많습니다. 
- 코드를 유지보수가능하고 변경에도 용이한 형태로 만드는 게 소프트웨어 엔지니어링에서 아주 중요한 요소입니다. 
- 테스트를 만들고 테스트를 주기적으로 실행 및 유지보수 해나가는 것만으로도 위와 같은 목표를 달성해나가기 수월해집니다.

## Contents
- 테스트 기본
	- Software Testing
		- Principles
		- Guidelines
	- Test Pyramid
                ![Ra6kHCzob7SiYOD9WPGOgfTmSZT3uCu4RC8dBoBN12Rn0AVa1XaDUCs8Pr9RvtY_kpylmV8uY60E_eWb4-vQDMeC7vjqSfC9_CU6aXq-w4nbx3dte0RyV2CvTDKPBKFl8pm5MUKyXPCtiEOVQgWu_usdfQ](https://user-images.githubusercontent.com/24207964/187712655-7dfb9e54-c56d-4a08-8d04-20239b228bd3.png)  
		- E2E Test: 전체 애플리케이션을 실제 환경과 가장 유사하게 만들어 놓고 테스트 (Staging 환경 등)
		- Integration Test
		- Unit Test: 
	- Test Double
		- 목적: 테스트 더블이란 실제 애플리케이션에서 사용되는 객체를 대신해서 테스트에서 사이드 이펙트를 최소화해서 편하게 사용할 수 있도록 하기 위함
		- 유래: 스턴트맨 (stunt double)으로 부터 만들어진 용어 
		- 종류
			- Dummy: parameter 들만 채운 객체 인스턴스. 객체가 필요하지만 기능이 필요하지는 않을 때.
			- Fake: 동작의 구현은 가지고 있지만 프로덕션에는 적합하지 않은 객체
			- Stub: Dummy 객체가 실제로 동작하는 것처럼 구성. 최소한으로 인터페이스를 구성. 테스트에서 호출된 요청에 대한 결과를 미리 제공
			- Spy: 테스트에서 해당 객체를 호출됐는 지에 대한 정보를 기록. 
			- Mock: 호출에 대한 기대를 명시하고, 내용에 따라 동작하도록 프로그래밍 된 객체
### pytest

<img src="https://user-images.githubusercontent.com/24207964/189477999-74c5167d-8b6d-4292-ba17-f4deeb4b87f6.png" width="300px">   

파이썬의 대표적인 테스트 프레임워크   
일간 1.7M, 주간 10M 다운로드 ([링크](https://pypistats.org/packages/pytest))   
작고 읽기 쉬운 테스트 작성부터 복잡하고 규모있는 테스트 작성에도 사용합니다. 

#### 왜 pytest를 사용하나요?
개인적으로 다른 testing 툴을 사용하거나 기본으로 파이썬에 내장되어있는 Unittest를 사용하지 않고 pytest를 사용하는 이유는 다음과 같습니다. 

- **간결함 / 파이써닉함**: 테스트를 작성하기 위해 써야하는 코드량이 많아지면, 자연스럽게 테스트에 손이 덜가게 됩니다. pytest는 간결하면서도 코드를 파이써닉하게 유지하게 해줍니다.
- **Fixture**: 테스팅을 하는데 있어서 필요한 부분들을 혹은 조건들을 미리 준비해놓은 리소스 혹은 코드. 테스트 로직과는 상관이 없는 의존성 및 반복되는 코드 등을 재사용가능하게 만들어줍니다. 
	- pytest에는 유용한 여러 fixture들을 기본으로 제공합니다. ([링크](https://docs.pytest.org/en/7.1.x/builtin.html))
	- scope를 통해서 테스트를 위해 환경을 준비하는 setup 관련 작업에 대한 시간을 최소화할 수 있습니다. 
- **다양한 plugin**:  pypi에서 pytest 관련 플러그인을 설치해서 다양한 기능을 이용할 수 있습니다. 
	- [`pytest-cov`](https://pypi.org/project/pytest-cov/): 테스트 커버리지를 계산해서 리포트 생성 (html, markdown 등)
	- [`pytest-xdist`](https://pypi.org/project/pytest-xdist/): 테스트 병렬 및 분산 실행으로 테스트 실행 속도를 높일 수 있음
	- [`pytest-mock`](https://pypi.org/project/pytest-mock/): mock 패키지를 래핑한 mocker fixture를 제공해서 코드 테스팅에서 monkeypatching, mock, stub, spy등의 test double을 쉽게 사용할 수 있습니다.


#### pytest 기본 

```python
def inc(x): # 일반 함수
    return x + 1


def test_answer(): # 테스트 케이스
    assert inc(3) == 5
```

#### pytest 실행하기

```
$ pytest
=========================== test session starts ============================
platform linux -- Python 3.x.y, pytest-7.x.y, pluggy-1.x.y
rootdir: /home/sweet/project
collected 1 item

test_sample.py F                                                     [100%]

================================= FAILURES =================================
_______________________________ test_answer ________________________________

    def test_answer():
>       assert inc(3) == 5
E       assert 4 == 5
E        +  where 4 = inc(3)

test_sample.py:6: AssertionError
========================= short test summary info ==========================
FAILED test_sample.py::test_answer - assert 4 == 5
============================ 1 failed in 0.12s =============================

```



## References
- [TestDouble](https://martinfowler.com/bliki/TestDouble.html)
- [Test Double을 알아보자](https://tecoble.techcourse.co.kr/post/2020-09-19-what-is-test-double/)
