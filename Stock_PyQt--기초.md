### PyQt를 이용해 'Hello PyQt'라고 적힌 윈도우 창 출력
```python
import sys
from PyQt5.QtWidgets import *

app = QApplication(sys.argv) # QApplication에 대한 인스턴스를 생성하고 이를 app이라는 변수로 바인딩
label = QLabel("Hello PyQt") #QLable 클래스의 인스턴스를 생성하고 해당 인스턴스의 show 메소드를 호출함으로써 화면에 Qlabel 위젯이 출력
label = show()
app.exec_() #app을 통해 exec_ 메서드를 호출하면 프로그램은 이벤트 루프(event loop)에 진입
```  
event loop란 무한 반복하면서 이벤트를 처리하는 상태  

### QPushButton 위젯 출력  
```python
import sys
from PyQt5.QtWidgets import *

app = QApplication(sys.argv)
label = QPushButton("Quit")
label.show()
app.exec_()
```
