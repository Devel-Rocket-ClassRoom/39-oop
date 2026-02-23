# 은행 계좌 시스템

은행 계좌를 관리하는 `BankAccount` 클래스를 작성하세요.

**요구사항**:

1. `BankAccount` 클래스 구현
   - 계좌번호(`AccountNumber`)와 잔액(`Balance`)을 관리
   - 잔액은 외부에서 직접 수정할 수 없어야 함 (캡슐화)
   - 잔액이 음수가 되는 것을 방지해야 함

2. 메서드 구현
   - `Deposit(decimal amount)`: 입금 (양수만 허용)
   - `Withdraw(decimal amount)`: 출금 (잔액보다 큰 금액은 출금 불가)
   - `GetBalance()`: 현재 잔액 반환

3. 생성자
   - 계좌번호를 매개변수로 받아 초기화
   - 초기 잔액은 0으로 설정

**테스트 시나리오**:

```csharp
BankAccount account = new BankAccount("123-456-789");

account.Deposit(100000);   // 100,000원 입금
account.Deposit(50000);    // 50,000원 입금
account.Withdraw(30000);   // 30,000원 출금
account.Withdraw(200000);  // 출금 실패 (잔액 부족)
account.Deposit(-5000);    // 입금 실패 (음수 금액)

Console.WriteLine($"최종 잔액: {account.GetBalance():N0}원");
```

## 예상 실행 결과

```
[입금] 100,000원 입금 완료. 잔액: 100,000원
[입금] 50,000원 입금 완료. 잔액: 150,000원
[출금] 30,000원 출금 완료. 잔액: 120,000원
[오류] 잔액이 부족합니다. 현재 잔액: 120,000원
[오류] 유효하지 않은 입금 금액입니다.
최종 잔액: 120,000원
```
