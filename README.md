

Dependencies

Spring Web: RESTful API ဆောက်ဖို့။

Spring Data JPA: Database နဲ့ ချိတ်ဖို့။

H2 Database: လောလောဆယ် Setup လွယ်အောင် In-memory database သုံးပါမယ် (စက်ထဲသွင်းစရာမလိုပါ)။

Lombok: Java code တွေကို (Getter/Setter) လျှော့ချဖို့။





mvn clean install -U -DskipTests

mvn spring-boot:run



ဒါက မင်းရဲ့ project setup လုပ်ခဲ့တဲ့ အဆင့်တွေကို တခြားသူတွေ ဖတ်ရင်လည်း နားလည်အောင်၊ ကိုယ်တိုင် ပြန်ကြည့်ရင်လည်း မှတ်မိအောင် ရေးပေးထားတဲ့ **Technical Documentation** အကျဉ်းချုပ်လေးပါ။

---

## 📝 Todo App Project Setup Documentation

### 1. Database Configuration
* **Server:** Wampserver (Local MySQL Server) ကို အသုံးပြုထားသည်။
* **Database Name:** `todo_db` အမည်ဖြင့် database အသစ်တစ်ခု တည်ဆောက်ခဲ့သည်။
* **Connection:** Application က database ကို ချိတ်ဆက်နိုင်ရန် `application-dev.properties` ထဲတွင် အောက်ပါအတိုင်း သတ်မှတ်ခဲ့သည် -
    * `spring.datasource.url=jdbc:mysql://localhost:3306/todo_db`
    * `spring.datasource.username=root`
    * `spring.datasource.password=` (Password မရှိပါ)

---

### 2. Dependency Management (pom.xml)
* **MySQL Driver:** Java နဲ့ MySQL ချိတ်ဆက်နိုင်ရန် `mysql-connector-j` dependency ကို ထည့်သွင်းခဲ့သည်။
* **Spring Data JPA:** Database နဲ့ အလုပ်လုပ်ရန် (ORM သုံးရန်) `spring-boot-starter-data-jpa` ကို အသုံးပြုသည်။
* **Lombok:** Boilerplate code (Getters/Setters) များ လျှော့ချရန် ထည့်သွင်းထားသည်။

---

### 3. Key Issues Encountered & Solutions
* **Driver Loading Error:** `application-dev.properties` ရှိ `driver-class-name` ၏ အနောက်တွင် မလိုအပ်ဘဲ **Space (ကွက်လပ်)** ပါနေခြင်းကြောင့် Driver ရှာမတွေ့သော error တက်ခဲ့သည်။ ၎င်း space ကို ဖျက်လိုက်ခြင်းဖြင့် ပြဿနာပြေလည်သွားသည်။
* **Active Profile:** Project စတင်ချိန်တွင် `dev` configuration ကို ဖတ်နိုင်ရန် `application.properties` (Main file) ထဲ၌ `spring.profiles.active=dev` ဟု ကြေညာပေးခဲ့သည်။
* **Test Failure:** Database မချိတ်ဆက်မီ build လုပ်ရာတွင် test ကျနေခြင်းကို ကျော်လွှားရန် `-DskipTests` command ကို အသုံးပြုခဲ့သည်။

---

### 4. Running the Application
* **Command:** Terminal မှတစ်ဆင့် အောက်ပါ command ဖြင့် run နိုင်သည် -
    ```powershell
    ./mvnw spring-boot:run "-Dspring-boot.run.profiles=dev" -DskipTests
    ```
* **Status:** Hibernate မှ table များကို `todo_db` ထဲတွင် auto-generate လုပ်ပေးပြီး application အောင်မြင်စွာ run နိုင်သည်။

---

### 5. Verification
* **Database Check:** MySQL Console မှတစ်ဆင့် `SELECT * FROM todos;` ဖြင့် data များ ဝင်/မဝင် စစ်ဆေးနိုင်သည်။
* **API Test:** Browser သို့မဟုတ် Postman အသုံးပြု၍ `http://localhost:8080/api/todos` တွင် API response ကို စစ်ဆေးနိုင်သည်။
 