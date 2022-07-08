## 트러블 슈팅 [STEP 2] 🧐
### 1. do-ctach와 while의 순서
**Queue**에서 `dequeue`를 실행했을 때 큐가 비어있어 값을 꺼낼 수 없으면 `nilOfValue` 에러를 던지도록 했습니다. 그렇기 때문에 **BankManager**에서 업무를 처리하는 `startBanking` 메서드에서 고객 대기열에서 한 명씩 `dequeue`할 때 에러처리가 필요했습니다.

모든 고객의 업무를 보기위해 큐의 `isEmpty`가 `true`일 때까지 `dequeue`를 반복하도록 해주었는데 While 반복문과 do-catch 에러처리 순서에 대해 고민했습니다.

```swift
// 첫 번째 방식: do 안에서 while 문을 돌기
do {
    while !(bank.customer.isEmpty) {
        let customer = try bank.customer.dequeue()
        bank.banker.serve(customer: customer)
    }
} catch {
    //...
}

// 두 번째 방식: while 문 안에서 do-catch 실행
 while !(bank.customer.isEmpty) {
    do {
        let customer = try bank.customer.dequeue()
        bank.banker.serve(customer: customer)
    } catch {
        //...
    }
}
```
두 방법 모두 실행 결과는 동일하다고 생각했습니다. 현재 프로젝트에서는 두 번째 방식을 선택했습니다.
<br>

### 2. 실제 작업 시간 vs 단순 계산 시간
요구사항에 모든 고객의 업무를 처리하면 `"총 업무시간은 --초입니다."`라고 출력하도록 되어있습니다. 업무 시간을 구하기위해 업무를 처리하는 함수인 `startBanking`가 시작하고 끝나는 시간을 타이머로 비교해야 하는지 고민했습니다. 하지만 업무처리에 0.7초씩 텀이 있도록 했지만 실제로 함수가 돌아가는 시간이 0.7초가 아니기 때문에 은행의 업무시간과는 의미가 맞지 않다고 생각하여 단순히 `0.7 * 고객수`를 업무시간으로 사용했습니다.


```swift
let workingTime = String(format: "%.2f", customerNumber * 0.7)
```
더불어 요구사항에서 소수점 두 자리까지만 나오도록 되어 있어 String의 format을 사용하여 적용했습니다.
<br>

### 3. 고객 대기열 만드는 함수의 위치
고객의 대기열을 만드는 `createCustomerQueue`함수의 경우 개발자가 해주는 역할이라고 생각하였습니다.
왜냐하면 몇 명의 고객이 올 지는 bankManager도 bank도 모르는 일이기 때문입니다.
우선적으로 main 파일에 넣었습니다.
<br>

### 4. 업무처리 시간
다음 코드와 같이 은행원이 고객 1명을 처리하는 시간을 0.7초로 잡기 위해 `usleep`메서드를 사용하였습니다.
```swift
func serve(customer: Customer) {
    print("\(customer.number)번 고객 업무 시작")
    usleep(useconds_t(700000))
    print("\(customer.number)번 고객 업무 완료")
}
```

delay를 주는 다른 방법을 찾는 중에 dispatchQueue를 이용하여 delay를 주는 방법을 발견하였는데 작동을 하지않았습니다. dispatchQueue를 이용하였을 때 작동을 하지 않아서 공부가 더 필요합니다.

```swift
func serve(customer: Customer) {
    print("\(customer.number)번 고객 업무 시작")
    DispatchQueue.main.asyncAfter(deadline: DispatchTime.now() + 1) {
        print("\(customer.number)번 고객 업무 완료")
        // 1초 후 실행될 부분인데 delay 없이 프로그램이 종료 되어버림
    }
}
```
<br>