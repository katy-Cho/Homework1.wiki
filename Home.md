# Homework1 - Make register/login Page

### To Do
 1. MVC(Model, View, Controller) 구조를 사용
 2. HashMap을 사용하여 회원 정보를 저장
 3. jstl 사용
 4. SingleTon 사용 - 한 클래스에서 하나의 객체만 생성되어 사용되어야 할 경우 / 서비스 객체가 공유 되어야 하기 때문에


***


### 코드 구조
 - **Controller**     
   : 사용자의 request를 받아 올바른 처리를 하게끔 연결  
 -     **Model**     
   : 회원 정보를 담아둘 객체      
 -    **Service**     
   : 사용자가 입력한 정보를 HashMap 에 저장 / 가져오기, 실제 처리 부분 
 - **view(.jsp)**    
   : 사용자에게 실제 보여주는 페이지 


***

### 동작 구조

1. 
![](https://drive.google.com/open?id=0B5AAehzcT506WHQzWDN3SmlHZXc)

