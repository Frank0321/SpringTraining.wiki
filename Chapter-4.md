### interlliJ 建立資料庫

- 以 local 端為例，僅需要輸入帳密，並測試連線
- 在資料庫右鍵 -> Database Tools -> Manage Shown Schemas ，點選要顯示的 DB

### 4.1 

- 在 policy 內新增欄位
- 將 policy 內中的Insureds欄位前的 @JoinColumn(name = "POLICY_ID")拿掉，可以發現會多一個 Insured Entity 的產生
  - 試玩後，記得先把 table drop 掉，以免會有其他問題發生
- @OneToMany 的參數
  - cascade : 聯級操作
    - CascadeType.PERSIST : 在儲存時一併儲存 被參考的物件。
    - CascadeType.MERGE : 在合併修改時一併 合併修改被參考的物件。
    - CascadeType.REMOVE : 在移除時一併移除 被參考的物件。
    - CascadeType.REFRESH : 在更新時一併更新 被參考的物件。
    - CascadeType.ALL : 無論儲存、合併、 更新或移除，一併對被參考物件作出對應動作。
 - fetch :
   - FetchType.LAZY : 只在用到時才載入關聯的物件。
     在查詢時，不會立刻將物件(insureds)載入
   - FetchType.EAGER : 在查詢時立刻載入關聯的物件
   - 如果設定成 FetchType.EAGER 則可以不用 @Transactional 但不會 Rolled back
 - orphanRemoval
   - 預設值為 false
   - orphanRemoval=true : 當物件 (insured) 從 Set 裡面移除，資料庫就會移除該資料

- [CascadeType 與 FetchType](https://openhome.cc/Gossip/EJB3Gossip/CascadeTypeFetchType.html)  
- [cascade設為CascadeType.REFRESH的作用](https://matthung0807.blogspot.com/2019/05/hibernate-jpa-onetomany.html)
- [參數FetchType.LAZY和FetchType.EAGER的差別](https://matthung0807.blogspot.com/2018/06/jpa-onetomanyfetchtypelazyfetchtypeeager.html)
- [@OneToMany的orphanRemoval屬性](https://matthung0807.blogspot.com/2018/06/jpa-onetoone-onetomanyorphanremoval.html)

### 4.2

- @Transactional
  - 沒有加的時候，無法找到下一層的資料
  - Began transaction (1)
  - Rolled back transaction for test (回歸到測試前的資料，可以新增一筆資料測試)

  - [Spring @Transactional註解淺談](https://iter01.com/61414.html)

### 4.3 

- n+1 selection : A 底下有 B，查詢 A 之後，要顯示 B，則也會查詢 B (多查詢一次)
- 範例程式 : 將 Policy 這一個 Entity 中的 @OneToMany 裡面的 fetch 進行修改
  - fetch = FetchType.EAGER : 查詢時就會找關聯的資料，因此就會找下一層的資料 => n+1 selection
  - fetch = FetchType.LAZY : 需要用到的時候才會找，因此沒有要用到下一層的資料就沒有要尋找 => 沒有 n+1 selection 的問題

- 改善 N +1 Selection
  - policy :OneToMany : fetch = FetchType.LAZY
  - 在 policy 的 class 加上 @NamedEntityGraph(name = "policy.insureds", attributeNodes = @NamedAttributeNode("insureds"))
  - 在會使用到的 DAO 加上 :  @EntityGraph(value = "policy.insureds", type = EntityGraph.EntityGraphType.LOAD)
  - 可以先把這兩個註解拿掉還原
  - 實際上是做 1 次主檔 + 1 次副檔搜尋，但因為搜尋條件為 POLICY_ID，才導致搜尋出 n 筆資料
  - [參考1](https://www.baeldung.com/spring-data-jpa-named-entity-graphs)
  - [參考2](https://www.bookstack.cn/read/essential-javaee/docs-jpa-jpa-entity-graph.md)
  - [解决JPA懒加载典型的N+1问题-注解@NamedEntityGraph](https://www.codeprj.com/blog/958c721.html)

### 4.4

- Policy -> insured -> Item ，至少中間的 insured 不能使用 @EqualsAndHashCode ，否則會發生 
  - org.springframework.orm.jpa.JpaSystemException: collection was evicted; nested exception is org.hibernate.HibernateException: collection was evicted
    - 解法 1 : Inusred 那一層只使用 @Getter、@Setter
    - 解法 2 : Inusred 那一層使用 @Data，並加上 @EqualsAndHashCode(exclude = {"items", "payment"})

  - [Hibernate OneToMany java.lang.StackOverflowError](https://stackoverflow.com/questions/17445657/hibernate-onetomany-java-lang-stackoverflowerror)
  - [使用Hibernate、JPA、Lombok遇到的有趣問題](https://codertw.com/%E7%A8%8B%E5%BC%8F%E8%AA%9E%E8%A8%80/745475/)
  - [Lombok & Hibernate: How to Avoid Common Pitfalls](https://thorben-janssen.com/lombok-hibernate-how-to-avoid-common-pitfalls/)