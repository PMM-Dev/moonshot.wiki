## Directory side

복수형

## Code side

[Allow & Ban](https://www.notion.so/6e01cf33d9374780892e4d892e8c4a2e)

Name Convention은 Microsoft's .NET Framework가 기술한 규칙을 따릅니다.

### 0. 필드와 프로퍼티 규칙법

기본적으로 모든 필드는 private로 선언하며 밑줄을 붙여준다. 

외부에서도 접근해야 한다면 자동 프로퍼티를 이용해서 프로퍼티를 생성하며, 프로퍼티의 로직을 변경해야 할 경우 프로퍼티를 생성한다.

```csharp
// 필드만 사용
public class Sword
{
	private string _attackSpeed;
}

// 자동 프로퍼티 사용
public class Sword
{
	public string AttackSpeed {get; set;}
}

// 프로퍼티 생성
public class Sword
{
	private string _attackSpeed;
	public string AttackSpeed
	{
		get
		{
			return _attackSpeed;
		}
		set
		{
			_attackSpeed = value;
		}
	}
}
```

### 1. 클래스와 메소드의 이름은 PascalCasing을 따른다.

```csharp
public class ClientActivity
{
  public void ClearStatistic()
  {
    //...
  }
  public void CalculateStatistic()
  {
    //...
  }
}
```

### 2. 인터페이스에 영문 I 를 접미사로 사용한다. 이름은 명사(구) 혹은 형용사로 이루어진다.

```csharp
public interface IShape
{
}
public interface IShapeCollection
{
}
public interface IGroupable
{
}
```

### 3. 함수의 매개변수나 로컬 변수의 이름은 camelCasing을 따른다.

```csharp
public class UserLog
{
  public void Add(LogEvent logEvent)
  {
    int itemCount = logEvent.Items.Count;
    // ...
  }
}
```

### 4. 상수와 읽기 전용 변수는 Screaming Caps 사용하지 않는다.

```csharp
// Correct
public const string ShippingType = "DropShip";

// Avoid
public const string SHIPPINGTYPE = "DropShip";
```

대문자가 지나친 이목을 끈다.

### 5. 약어는 사용은 피한다. (예외. 이름으로 널리 사용 되는 약어. Id, Xml, Ftp, Uri)

```csharp
// Correct
UserGroup userGroup;
Assignment employeeAssignment;  
   
// Avoid
UserGroup usrGrp;
Assignment empAssignment; 

// Exceptions
CustomerId customerId;
XmlDocument xmlDocument;
FtpHelper ftpHelper;
UriPart uriPart;
```

### 6. 중괄호는 수직 정렬을 한다.

```csharp
// Correct
class Program
{
  static void Main(string[] args)
  {
    //...
  }
}
```

### 7. 모든 멤버 변수는 클래스의 위쪽에 선언하며, static은 가장 위에 선언한다.

```csharp
// Correct
public class Account
{
  public static string BankName;
  public static decimal Reserves;      
  public string Number { get; set; }
  public DateTime DateOpened { get; set; }
  public DateTime DateClosed { get; set; }
  public decimal Balance { get; set; }  
   
  // Constructor
  public Account()
  {
    // ...
  }
}
```

### 8. Enum 타입 이름에 "Enum" 이라는 접두사를 붙이지 않는다.

/h3ㅍ