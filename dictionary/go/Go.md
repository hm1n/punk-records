---
aliases:
  - Go
  - Golang
  - 고 언어
  - goroutine
  - 고루틴
  - channel
  - 채널
tags:
  - go
  - language
  - concurrency
---
> 구글이 2009년에 공개한 컴파일 언어로, 단순한 문법과 쉬운 동시성 처리로 빠른 서버 프로그램을 만들 때 많이 써요.

## 더 알아보기

구글처럼 큰 회사에서 서버 프로그램을 빠르고 단순하게 만들려고 만든 언어예요. 흔히 Golang이라고도 불러요.

### 핵심 특징

| 특징 | 설명 |
| --- | --- |
| 단순한 문법 | 키워드가 25개 정도밖에 없어요. 클래스와 상속이 없고, 같은 일을 하는 방법이 대부분 하나뿐이라 읽기 쉬워요. |
| 쉬운 동시성 | 함수 앞에 `go`만 붙이면 goroutine으로 동시에 실행돼요. goroutine끼리는 channel로 데이터를 주고받아요. |
| 컴파일 언어 | 실행 파일 하나로 빌드돼요. 런타임을 따로 설치하지 않고 그 파일만 서버에 올리면 바로 실행돼요. |
| 정적 타입 | 변수의 타입이 정해져 있어서 실수를 미리 잡아요. `x := 10`처럼 쓰면 타입을 알아서 추론해 줘요. |
| 값으로 다루는 에러 | `try/catch`가 없어요. 함수가 결과와 에러를 함께 돌려주고, 부르는 쪽에서 매번 확인해요. |

```go
file, err := os.Open("memo.txt")
if err != nil {
    return err
}
```

### goroutine

Go 런타임이 관리하는 아주 가벼운 실행 흐름이에요. 함수 앞에 `go`를 붙이면 만들어져요.

```go
go sendEmail(user) // sendEmail이 다른 흐름에서 동시에 실행돼요
fmt.Println("메일 발송을 맡겨 두고 바로 다음 줄을 실행해요")
```

| 구분 | 운영체제 [[thread\|스레드]] | goroutine |
| --- | --- | --- |
| 관리 주체 | 운영체제가 관리해요. | Go 런타임이 관리해요. |
| 처음 스택 크기 | 보통 수 MB예요. | 몇 KB로 시작하고 필요하면 늘어나요. |
| 만들 수 있는 개수 | 수천 개만 넘어도 부담이 커요. | 수십만 개를 띄워도 괜찮아요. |
| 전환 비용 | 운영체제가 [[context-switching\|컨텍스트 스위칭]]을 해서 비싸요. | 런타임 안에서 바꿔서 훨씬 싸요. |

Go 런타임은 많은 goroutine을 적은 수의 운영체제 스레드에 나눠 태워 실행해요. 스레드는 CPU 코어 여러 개에서 돌아가니, goroutine을 쓰면 [[concurrency|동시성]]과 [[parallelism|병렬성]]을 모두 쉽게 얻을 수 있어요.

`main` 함수가 끝나면 실행 중인 goroutine도 모두 함께 끝나요. 그래서 channel이나 `sync.WaitGroup`으로 끝날 때까지 기다려야 해요.

### channel

goroutine끼리 데이터를 안전하게 주고받는 통로예요. Go에는 이런 말이 있어요.

> 메모리를 공유해서 통신하지 말고, 통신해서 메모리를 공유하라.

여러 goroutine이 같은 변수를 함께 쓰면서 락으로 지키는 대신, 데이터를 channel로 넘겨서 한 번에 한 goroutine만 그 데이터를 다루게 하자는 뜻이에요. 락을 직접 다루는 일이 줄어서 [[deadlock|Deadlock]] 같은 문제를 피하기 쉬워져요.

```go
func main() {
    ch := make(chan string)

    go func() {
        ch <- "작업 끝!" // 다른 goroutine에서 결과를 보내요
    }()

    fmt.Println(<-ch) // 결과가 올 때까지 기다렸다가 받아요
}
```

| 구분 | 만드는 법 | 동작 |
| --- | --- | --- |
| 버퍼 없음 | `make(chan int)` | 받는 쪽이 준비될 때까지 보내는 쪽이 기다려요. 주고받는 순간을 맞추는 [[synchronous\|동기]] 방식이에요. |
| 버퍼 있음 | `make(chan int, 3)` | 버퍼가 찰 때까지는 기다리지 않고 바로 보내요. |

- 아무도 받지 않는 channel에 보내거나, 아무도 보내지 않는 channel에서 받으면 영원히 [[blocking|블로킹]]돼요. 모든 goroutine이 이렇게 멈추면 Go 런타임이 Deadlock 에러를 내요.
- 다 쓴 channel은 보내는 쪽에서 `close`로 닫아서 더 보낼 데이터가 없다고 알려요.

### 주로 어디에 쓰나요

1. 백엔드 API 서버와 마이크로서비스
2. Docker, Kubernetes 같은 인프라 도구
3. GitHub CLI인 `gh` 같은 CLI 도구

### 아쉬운 점

- 표현력이 단순해서 같은 패턴의 코드를 여러 번 쓰게 될 때가 있어요.
- 에러 확인 코드가 반복돼서 장황하게 느껴질 수 있어요.
- 화면을 만드는 프론트엔드나 모바일 앱에는 거의 쓰지 않아요.

## 관련 개념

1. [[concurrency|동시성]]
2. [[parallelism|병렬성]]
3. [[thread|스레드]]
4. [[deadlock|Deadlock]]

## 자료

1. [Go 공식 사이트](https://go.dev/)
2. [A Tour of Go: Goroutines](https://go.dev/tour/concurrency/1)
3. [A Tour of Go: Channels](https://go.dev/tour/concurrency/2)
