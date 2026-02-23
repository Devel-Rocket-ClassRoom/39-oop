# 게임 캐릭터 시스템

인터페이스를 활용하여 게임 캐릭터 시스템을 구현하세요.

**요구사항**:

1. 인터페이스 정의
   - `IAttackable`: 공격 기능
     - `void Attack(IAttackable target)`: 대상 공격
     - `void TakeDamage(int damage)`: 피해 받기
     - `int Health { get; }`: 현재 체력
     - `int AttackPower { get; }`: 공격력
   - `IHealable`: 회복 기능
     - `void Heal(int amount)`: 체력 회복
     - `int MaxHealth { get; }`: 최대 체력

2. `GameCharacter` 클래스 (두 인터페이스 구현)
   - `Name` 속성
   - 생성자로 이름, 최대 체력, 공격력 설정
   - 체력이 0 이하가 되면 "사망" 상태 출력

3. `Warrior`와 `Mage` 클래스 (`GameCharacter` 상속)
   - `Warrior`: 기본 공격력 20, 최대 체력 150
   - `Mage`: 기본 공격력 35, 최대 체력 80

**테스트 시나리오**:

```csharp
Warrior warrior = new Warrior("아서");
Mage mage = new Mage("멀린");

Console.WriteLine($"{warrior.Name} 체력: {warrior.Health}/{warrior.MaxHealth}");
Console.WriteLine($"{mage.Name} 체력: {mage.Health}/{mage.MaxHealth}");

Console.WriteLine("\n=== 전투 시작 ===");
warrior.Attack(mage);
mage.Attack(warrior);
warrior.Attack(mage);
mage.Heal(30);
warrior.Attack(mage);

Console.WriteLine($"\n=== 전투 결과 ===");
Console.WriteLine($"{warrior.Name} 체력: {warrior.Health}/{warrior.MaxHealth}");
Console.WriteLine($"{mage.Name} 체력: {mage.Health}/{mage.MaxHealth}");
```

## 예상 실행 결과

```
아서 체력: 150/150
멀린 체력: 80/80

=== 전투 시작 ===
아서이(가) 멀린에게 20 데미지를 입혔습니다.
멀린이(가) 아서에게 35 데미지를 입혔습니다.
아서이(가) 멀린에게 20 데미지를 입혔습니다.
멀린이(가) 30 회복했습니다. 현재 체력: 70/80
아서이(가) 멀린에게 20 데미지를 입혔습니다.

=== 전투 결과 ===
아서 체력: 115/150
멀린 체력: 50/80
```
