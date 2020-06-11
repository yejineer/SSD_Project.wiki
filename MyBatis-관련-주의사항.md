### 1. SQL 질의문 끝에 ; 을 붙이면 안 됨

 

예:
```xml
<select id="..." parameterType="..." resultType="...">
     SELECT ... FROM ...
     WHERE ...              (끝에 ; 이 있으면 SQL 문법 오류 발생! )
</select>
```
 


### 2. <select /> 질의 설정에서 complex type property가 참조하는 다른 객체의 property에 컬럼 값을 mapping 할 때 반드시 큰따옴표로 묶어 주어야 함

 

예: ItemMapper.xml
```xml
<select id="getItemListByProduct" resultType="Item">
      SELECT
          I.ITEMID,
         SUPPLIER AS supplierId,
          I.PRODUCTID AS "product.productId",  (" "이 없을 경우 오류 발생! )
         NAME AS "product.name",
         DESCN AS "product.description",
         CATEGORY AS "product.categoryId",
         ...   
    FROM ITEM I, PRODUCT P
    WHERE P.PRODUCTID = I.PRODUCTID AND I.PRODUCTID = #{value}
</select>
```
 


### 3. Substring 검색 (LIKE 연산자와 wildcard 사용)

 

- 방법 1:  DAO 메소드에서 미리 keyword 문자열에 %나 _ 문자를 결합한 parameter를 생성하여 전달

 

    예: ProductMapper.xml
```xml
    <select id="searchProductList" parameterType="String"  resultType="Product">
           SELECT PROD_ID, CATEGORY FROM PRODUCT WHERE PROD_NAME LIKE #{paramValue}
    </select>

 

    MybatisProductDao.searchProductList()에서,
    productMapper.searchProductList("%" + keyword + "%");        
```
 

- 방법 2: Mapper XML에서 <bind/> 엘리먼트를 이용해서 parameter(keyword)에 동적으로 wildcard 문자를 결합 (MyBatis 매뉴얼 p.63참조)

 

    예: ProductMapper.xml
``xml
    <select id="searchProductList" resultType="Product">
          <bind name="pattern" value="'%' + _parameter + '%'" />
           SELECT PROD_ID, CATEGORY FROM PRODUCT WHERE PROD_NAME LIKE #{pattern}
    </select>

 

    MybatisProductDao.searchProductList()에서,
    productMapper.searchProductList(keyword);        
```
 

    주의: 만일 keyword를 포함하는 객체를 parameter로 받는 경우 getter method 호출
```xml
    <select id="searchProductList" resultType="Product">

          <bind name="pattern" value="'%' + _parameter.getKeyword() + '%'" />
           SELECT PROD_ID, CATEGORY FROM PRODUCT WHERE PROD_NAME LIKE #{pattern}
    </select>
```
 

 

### 4. SQL 질의문에서 컬럼 이름의 명시적 사용

 

SQL 질의의 parameter나 result에 대한 mapping에서 오류를 방지하기 위해서는

SQL 질의문에서 필요한 컬럼들의 이름을 명시적으로 넣는 것이 좋습니다. 즉,

 
```sql
SELECT * FROM PRODUCT; 

--> SELECT PROD_ID, PROD_NAME, CATEGORY FROM PRODUCT;  

 

INSERT INTO PRODUCT VALUES (...);

--> INSERT INTO PRODUCT (PROD_ID, PROD_NAME, CATEGORY) VALUES (...);
```
 

컬럼 리스트를 생략하면 컬럼 이름이나 순서를 유추해서 mapping을 정의해야 하기 때문에 실수로 오류가 발생할 가능성이 있고 그런 오류를 찾아내기도 어렵습니다.

  

 

### 5. 질의 결과를 나타내는 객체(클래스) 정의 시 Serializable 인터페이스 구현

  

MyBatis는 반복적으로 실행되는 질의를 효율적으로 처리하기 위해 result mapping으로 생성된 객체를 내부적으로 caching하여 재사용합니다.

이 객체들은 임시로 디스크에 저장될 수도 있기 때문에 클래스 정의 시 Serializable 인터페이스를 구현해야 합니다.

그렇지 않을 경우 질의 처리 시에 caching 관련 오류가 발생할 수 있습니다.

즉, 질의 결과를 나타내는 클래스를 정의할 때 아래와 같이 정의해야 합니다. (JPetStore 예제 참조)

  
```java
@SuppressWarnings("serial")

public class Item implements Serializable {

    /* Private Fields */

    private String itemId;

    private String productId;

    ...

}
```
 
어떤 객체를  HTTPSession에 저장 및 공유할 경우에도 직렬화가 필요할 수 있으므로 위와 같이 Serialiable 인터페이스를 구현하는 것이 바람직합니다.
 
 
### 6. MyBatis mapper의 실행 로그 출력 방법

   

JPetStore 예제와 같이 logback 라이브러리를 사용하여 로깅하는 경우,
classpath에 위치한 logback.xml 파일에 다음과 같은 설정을 추가하면
요청 처리 시 MyBatis mapper에 의해 실행되는 SQL 질의와 사용된 파라미터 값 등을 확인할 수 있습니다.
(src/main/resources/logback.xml)    
 ```xml
<logger name="com.example.jpetstore.dao.mybatis.mapper" level="debug"/> 
 ```
name 속성은 MyBatis의 mapper interface들이 포함된 패키지 값을 지정하면 됩니다.
  
위 설정을 추가한 후 JPetStore 프로젝트를 deploy해서 테스트해 보기 바랍니다.