## 트러블 슈팅 [STEP 3] 🧐

### 1. 비동기로 업무 시키기
#### 요구사항
- 예금업무, 대출업무는 **동시에** 진행 -> `global()`
- 각각의 업무는 다른 업무가 끝나는 것을 기다릴 필요 없음 -> `async`

#### 실행 순서
> 1. 고객 대기열에서 고객을 `dequeue`
> 2. `switch` -> 예금 or 대출 확인
> 3. 예금 -> `DepositBanker.serve()` / 대출 ->  `LoanBanker.serve()`

#### 처음 시도
- 은행원 3명에게 업무를 시켜야 하기 때문에 단순하게 스레드를 3개 만들면 된다고 생각함
```swift
DispatchQueue.global().async {
	// Banker에게 일 시키는 코드
}
```
- 위의 코드를 3번 실행하면 스레드가 3개 만들어진다고 생각

```swift
while depositQueue.isEmpty == false || loanQueue.isEmpty == false {
    DispatchQueue.global().async(execute: depositWork)
    DispatchQueue.global().async(execute: depositWork1)
    DispatchQueue.global().sync(execute: loanWork)
}
```
- 위와 같이 `while` 문에 넣고 실행한 결과 동작을 반복하면 멈추는 에러가 발생

#### 해결
- `DispatchQueue`를 사용한 구문은 대기열에 코드 블럭을 넣는 것일 뿐 스레드는 **GCD**가 관리함을 깨달음
- 업무를 처리하는 메서드를 만들어 고객 대기열에서 `dequeue`한 고객의 업무를 구분해 `DispatchQueue`에 올리도록 함
<br>

### 2. 세마포어
- 비동기로 처리하자 너무 많은 스레드가 일을 처리하는 문제에 직면
- 세마포어를 만들어 접근할 수 있는 스레드의 수를 제한
```swift
let depositSemaphore = DispatchSemaphore(value: depositBanker.number) 
// depositBanker.number == 2
let loanSemaphore = DispatchSemaphore(value: loanBanker.number)
// loanSemaphore.number == 1
```
- 위 코드와 같이 각 은행원의 인원대로 세마포어를 생성
```swift
private func processWork(banker: BankerLogic, customer: Customer, semaphore: DispatchSemaphore) {
        let serveWork = DispatchWorkItem {
        semaphore.wait()
        banker.serve(customer: customer)
        semaphore.signal()
    }

    DispatchQueue.global().async(group: bankingGroup, execute: serveWork)
}
```
- 위와 같이 `banker.serve`메서드를 이용하는 메서드 제한
<br>

### 3. DispatchGroup - wait
- 결과 출력 문구가 실행이 끝나기 전에 출력되는 문제 발생 !
![](https://i.imgur.com/fyWpDXe.gif)
- DispatchGroup을 사용하여 DispatchQueue를 묶어 `wait()` 메서드를 사용함
```swift
let bankingGroup = DispatchGroup()
DispatchQueue.global().async(group: bankingGroup, execute: serveWork)
...
실행이 끝나는 곳 {
    bankingGroup.wait()
    결과 출력()
}
```
- 위 코드를 추가하여 문제 해결 !
<br>

### 4. Banker의 사용
- 은행원의 업무를 추상화하기 위해 `BankerLogic` 프로토콜을 생성해 업무에 따라 `LoanBanker`, `DepositBanker`로 구현함  

#### 1) Banker 배열 사용

- 3명의 은행원임을 나타내기 위해 `[BankLogic]`을 통해 은행원에게 일을 시킴
- 은행원 인스턴스에 `bankers[0]`와 같은 방식으로 접근하는 것은 하드코딩이라 생각 😓

#### 2) 타입 메서드
- 은행원의 수의 의미는 세마포어로 이용해 나타낼 수 있어 인스턴스를 배열로 가질 필요 없다고 생각
- 은행원 수와 업무처리 메서드를 `static`으로 두고 직접 사용

#### 3) 딕셔너리로 인스턴스 가지기
- 타입 메서드와 타입 속성으로 전역적으로 사용하는 것음 위험하다는 콘(🌽)의 피드백 !
- 은행원의 인스턴스와 업무별 은행원 수가 필요했음
- `[Banking: BankerLogic]` 딕셔너리로 업무를 **Key**로 은행원 인스턴스에 접근해서 메서드와 속성을 사용




<br>
