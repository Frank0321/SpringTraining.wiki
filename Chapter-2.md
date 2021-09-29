### Maria DB 補充

- 確認是否有資料庫的存在 (trainingdb)

### GeneratedValue 用法

- @GeneratedValue(strategy = GenerationType.IDENTITY) : 自增量的意思
- @GeneratedValue(strategy = GenerationType.SEQUENCE) : 可知數據庫的序列來生成主鍵，條件是數據庫支持序列。
- @GeneratedValue(strategy = GenerationType.TABLE) : 透過另外一個表格來定義 ID
- [理解JPA注解@GeneratedValue](https://blog.csdn.net/canot/article/details/51455967)
- [JPA 中 GeneratedValue 的三種策略](https://medium.com/@BalicantaYao/jpa-%E4%B8%AD-generatedvalue-%E7%9A%84%E4%B8%89%E7%A8%AE%E7%AD%96%E7%95%A5-bedebf1c076d)
- [What use is @TestInstance annotation in JUnit 5?](https://stackoverflow.com/questions/52551718/what-use-is-testinstance-annotation-in-junit-5)

### 測試方法

- Junit 5 提供了一個 class 只初始化僅僅一次的方式 : @TestInstance(TestInstance.Lifecycle.PER_CLASS)
- 有 @TestInstance(TestInstance.Lifecycle.PER_CLASS) 才可以執行 @BeforeAll、@AfterAll
- 補充 : BeforeAll、BeforeEarch 的差異
  - beforeAll: 該class的所有test開始前會執行
  - beforeEach: 每一個method前會執行
- [Jest | 測試設置分類](https://medium.com/enjoy-life-enjoy-coding/unit-test-%E6%9B%BF%E6%B8%AC%E8%A9%A6%E8%A8%AD%E7%BD%AE%E5%88%86%E9%A1%9E-describe-%E5%8F%8A%E4%BD%9C%E7%94%A8%E5%9F%9F-scoping-2c5082266ca)
- [Spring Boot 第一個 JUnit 測試程式](https://ithelp.ithome.com.tw/articles/10250569?sc=rss.iron)

### 問題排除

- Q1 : Test ignored.

  - Error creating bean with name 'policyRepository'

  1. 檢查名稱有沒有打錯
  2. 中文問題
     - 看 log ，有跳出 java.sql.SQLException: Incorrect string value: '\xE0\xA4\xA7\xE0\xA4\xBE...
     - 在 Maria db (MySQL) 輸入

    ```xml
  ALTER DATABASE database_name CHARACTER SET utf8 COLLATE utf8_general_ci;
    ```

    - [error 原因](https://stackoverflow.com/questions/44588055/spring-boot-cant-save-unicode-string-in-mysql-using-spring-data-jpa)
    - [參考](https://www.jinnsblog.com/2018/01/mariadb-garbled.html)

### 程式內容

- 主要執行程式 : PolicyRepositoryTest
  - testFindByPolicyNoAndEndstNo method (與 n+1 selection 有關，可以先不執行)
  - testFindByApplicantIdno method
  - testFindByApplicantLocalNameLike method
- 相關程式 : Policy(Entity)、PolicyRepository(DAO)、application.properties
  - Policy(Entity)
    - 後續會介紹 : @NamedEntityGraph、@OneToMany 的內容，可以先蓋掉或是不理她
  - PolicyRepository(DAO)
    - @EntityGraph : 一樣也可以先不理他
  - application.properties  
    - 僅到連線池的設定
