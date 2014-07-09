### initializer_list 생성자
initializer_list 생성자란 유일한 파라미터로 std::initializer_list<T> 타입을 넘겨받는 생성자를 말합니다.
```C++
class MyClass {
 public:
  MyClass(initializer_list<std::string> args) {    // initializer_list 생성자
    for (auto iter = args.begin(); iter != args.end(); ++iter) {
      strs.push_back(*iter);
    }

  std::vector<std::string> strs;
};

int main(int argc, char** argv) {
  MyClass obj1 = {"one"};
  MyClass obj2{"one", "two"};

  return 0;
}
```
예전에는 아래와 같이 push_back() 메서드를 이용해서 일일이 넣어줘야 했죠.
```C++
MyClass obj3;
obj3.strs.push_back("one");
obj3.strs.push_back("two");
obj3.strs.push_back("three");
```

### 명시적 대입 연산자 자동 생성 및 방지
디폴트 생성자 및 복제 생성자와 마찬가지로 대입 연산자는 default 및 delete 키워드를 통해 자동으로 생성할 수도 있고 생성을 방지할 수도 있습니다.
```C++
class MyClass {
 public:
  MyClass& operator=(const MyClass& that) = default;    // 명시적 자동 생성
  MyClass& operator=(const MyClass& that) = delete;     // 자동 생성 방지
};
```
따라서 어제 작성한(사실은 오늘 수정해서 추가한) 포스트에서 자동으로 복제 생성자 및 대입 연산자가 생성되는 것을 막는 매크로는 C++11에서는 아래와 같이 수정하면 될 것 같습니다.
```C++
// 기존 방법
#define DISALLOW_COPY_AND_ASSIGN(T) private: T(const T&); T& operator=(const T&);

// C++11 방법
#define DISALLOW_COPY_AND_ASSIGN(T) T(const T&) = delete; T& operator=(const T&) = delete;
```
