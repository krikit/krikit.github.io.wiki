### boost::noncopyable
지난 [글](https://github.com/krikit/krikit.github.com/wiki/2014-06-04-%EB%94%94%ED%8F%B4%ED%8A%B8-%EC%83%9D%EC%84%B1%EC%9E%90,-%EB%A9%A4%EB%B2%84-%EC%B4%88%EA%B8%B0%ED%99%94-%EC%88%9C%EC%84%9C,-%EB%B3%B5%EC%A0%9C-%EC%83%9D%EC%84%B1%EC%9E%90)에서 디폴트 생성자와 복제 생성자에 대한 이야기를 하면서 복제 생성자와 할당 연산자를 private로 선언하여 복사를 방지하는 매크로에 대한 소개를 드렸습니다.

매크로를 쓰는 것도 크게 불편한 것은 아니지만 boost를 사용하신다면 noncopyable 클래스로부터 상속 받으면 간단히 해결됩니다.
```C++
#include "boost/noncopyable.hpp"

class MyClass : private boost::noncopyable {
  // ...
}
```