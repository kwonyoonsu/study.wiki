### 1. Class 소개(Ex. 사칙연산)
```python
class FourCal:
    def setdata(self, first, second):
        self.first = first
        self.second = second

    def add(self):
        result = self.first + self.second
        return result
    def mul(self):
        result = self.first * self.second
        return result
    def sub(self):
        result = self.first - self.second
        return result
    def div(self):
        result = self.first / self.second
        return result

a = FourCal()
b = FourCal()
a.setdata(4, 2)
b.setdata(3, 7)
print(a.add())
print(b.add())
print(a.sub())
print(b.mul())
```

###  2. 생성자(Constructor) 소개
FourCal 클래스의 인스턴스 a에 setdata 메서드를 수행하지 않고 add 메서드를 수행하면 "AttributeError 발생"  
setdata 메서드를 수행해야 객체 a의 객체변수 first와 second가 생성되기 때문  
**객체에 초기값을 설정해야할 필요가 있을 때는 setdata와 같은 메서드를 호출하여 초기값을 설정하기보다 생성자를 구현하는 것이 안전한 방법  
"생성자(Constructor)란 객체가 생성될 때 자동으로 호출되는 메서드"  
__init__를 사용하면 이 메서드는 생성자가 된다.**
> AttributeError 발생
```python
class FourCal:
    def setdata(self, first, second):
        self.first = first
        self.second = second
    def add(self):
        result = self.first + self.second
        return result

a = FourCal()
print(a.add())
```

> Constructor 구현
```python
class FourCal:
    def __init__(self, first, second):
        self.first = first
        self.second = second
    def add(self):
        result = self.first + self.second
        return result
a = FourCal(4, 2)
print(a.add())
```
###  3. 클래스의 상속
> class 클래스 이름(상속할 클래스 이름):
```python
class FourCal:
    def __init__(self, first, second):
        self.first = first
        self.second = second
    def add(self):
        result = self.first + self.second
        return result

class MoreFourCal(FourCal):
    def pow(self):
        result = self.first ** self.second
        return result
    
a = MoreFourCal(4, 2)
print(a.add())
print(a.pow())
```
### 4. 메서드 오버라이딩
부모 클래스에 있는 메서드를 동일한 이름으로 다시 만드는 것을 메서드 오버라이딩(Overriding, 덮어쓰기)이라고 한다.  
부모 클래스의 메서드 대신 오버라이딩한 메서드가 호출된다.   
```python
class SafeFourCal(FourCal):
    def div(self):
        if self.second == 0:
            return 0
        else:
            return self.first / self.second

a = SafeFourCal(4, 0)
print(a.div())
```
### 5. 클래스 변수
객체 변수는 다른 객체들에 영향 받지 않고 독립적으로 그 값을 유지한다.  
클래스 변수는 클래스로 만든 모든 객체에 공유된다.
> 클래스이름.클래스변수
```python
class Family:
    lastname = "김"
a = Family()
b = Family()
print(a.lastname)
print(b.lastname)
Family.lastname = "박"
print(a.lastname)
print(b.lastname)
```
 