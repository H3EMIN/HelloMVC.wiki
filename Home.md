***

**Controller**

1. DoLogin 

    넘겨받은 아이디와 패스워드로 CustomerService 의 login 메소드로 아이디와 패스워드를 확인 하여 loginFail 혹은 loginSuccess 로 포워딩 시켜준다.

2. DoRegister

   넘겨받은 아이디, 패스워드, 이름, 성별, 이메일로 CustimerService 의 addCustomer 메소드로 고객을 추가한 후에 resisterSuccess 로 포워딩 시켜준다.

***

**Service**

1. CustomerService

    Customer 들의 Map 정보를 갖고 있는 클라스로, static final 형태로 자기 자신 객체 1개만을 유지시켜(싱글톤) 공유될 시의 위험성을 줄였다. 메소드로는 아이디와 패스워드를 받아 확인하여 주는 login 메소드, 새로운 고객(customer 객체)를 넘겨받아 Map 에 추가시켜주는 addCustomer 메소드가 있다.

***

**Model**

1. Customer

    고객 클라스로 아이디, 패스워드, 이름, 성별, 이메일의 정보를 담고있으며 각각의 Getter 와 Setter 메소드를 포함한다.

***

**View**

1. error

    에러 페이지를 보여준다.

2. loginForm

    아이디와 비밀번호를 입력받고 submit 을 하면 post 방식으로 doLogin 을 호출하는 액션이 발생한다.

3. loginSuccess

    로그인에 성공하면 고객의 정보들을 보여준다.

4. loginFail

    로그인에 실패하면 로그인에 실패한 아이디를 보여준다.

5. resisterForm

    아이디, 비밀번호, 이름, 성별, 이메일을 입력받고 submit 을 하면 post 방식으로 doResister 을 호출하는 액션이 발생한다.

6. resisterSuccess

    DoResister 가 동작한 후 정상적으로 등록되었을 때 고객의 정보들을 보여준다.