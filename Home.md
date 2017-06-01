## 設定iReport資料庫連線
  * 匯入JDBC Driver
  * 設定iReport與資料庫的連線

#### 匯入JDBC Driver
  工具 -> 選項 -> Classpath -> Add JAR -> 選取相關Driver的jar檔匯入<br/>
![](https://raw.githubusercontent.com/StevenHung/HW_20170503/master/img/iReport_Classpath.png)

#### 設定iReport與資料庫的連線
  Report Datasources按鈕 -> New -> Database JDBC connection -> next -> 輸入相關連線資訊<br/>

Report Datasources按鈕<br/>
![](https://raw.githubusercontent.com/StevenHung/HW_20170503/master/img/iReport_Connections4.png)

Database JDBC connection<br/>
![](https://raw.githubusercontent.com/StevenHung/HW_20170503/master/img/iReport_Connections2.png)

連線資訊<br/>
![](https://raw.githubusercontent.com/StevenHung/HW_20170503/master/img/iReport_Connections3.png)

  Name：自訂的名稱，可隨便取。<br/>
  JDBC Driver：若JDBC Driver有成功匯入，欲選擇的Driver下拉選項的字會是黑的。<br/>
  JDBC URL：例如jdbc:oracle:thin:@localhost:1522:pla3<br/>
  Username：資料庫的schema (ex:dbo)<br/>
  Password：資料庫的密碼<br/>

## 資料準備
<pre>--公司資料
CREATE TABLE company (
  company_Id INT,
  company varchar(200),
  uniform_No varchar(100),
  address varchar(200),
  telephone varchar(50),
  fax varchar(50)
);

INSERT INTO company (company_Id, uniform_No, company, address, telephone, fax) VALUES (1, '80xxxx37', 'SL科技', '北市中正區XX路51號7樓之11', '(02)2311xx12', '(02)2311xx27');
INSERT INTO company (company_Id, uniform_No, company, address, telephone, fax) VALUES (2, '80xxxx38', 'ST科技', '北市中正區XX路51號7樓之12', '(02)2311xx32', '(02)2311xx32');

--員工資料
CREATE TABLE employee (
  employee_Id INT,
  company_Id INT,
  chinese_Name varchar(100),
  english_Name varchar(100),
  extension varchar(50),
  phone varchar(50),
  email varchar(100),
  is_Leave varchar(50)
);

INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (1,   1, '李O貴', 'Gary',   '101', '0922xxxx98', 'N', 'gary@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (5,   1, '李O晟', 'Jack',   '201', '0918xxxx60', 'N', 'jack@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (17,  1, '范O煒', 'John',   '140', '0937xxxx36', 'N', 'john@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (28,  1, '劉O瑜', 'Naomi',  '122', '0921xxxx13', 'N', 'naomi.liu@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (33,  1, '何O宇', 'Matt',   '111', '0952xxxx30', 'N', 'matt.ho@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (37,  1, '林O葶', 'Stacey', '127', '0961xxxx80', 'N', 'matt.ho@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (54,  1, '徐O維', 'David',  ' ',   '0928xxxx92', 'N', 'david.hsu@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (60,  1, '劉O昇', 'Sam',    ' ',   '0928xxxx60', 'N', 'sam.liu@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (63,  1, '李O勳', 'Ken',    ' ',   '0963xxxx27', 'N', 'ken.lee@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (69,  1, '鍾O安', 'Ray',    ' ',   '0928xxxx19', 'N', 'ray.chung@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (76,  1, '方O馨', 'Vicky',  ' ',   '0926xxxx42', 'N', 'vicky.fang@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (78,  1, '蔡O璋', 'Chris',  ' ',   '0956xxxx40', 'N', 'chris.tsai@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (82,  1, '傅O棋', 'French', '139', '0952xxxx42', 'N', 'french.fu@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (83,  1, '盧O民', 'Joshua', '210', '0977xxxx03', 'Y', 'joshua.lu@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (85,  1, '林O逸', 'Toba',   ' ',   '0983xxxx02', 'N', 'toba.lin@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (86,  1, '黃O霖', 'Frank',  '131', '0939xxxx98', 'N', 'frank.huang@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (91,  1, '徐O絜', 'Sunny',  '133', '0936xxxx15', 'N', 'unny.hsu@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (94,  1, '劉O君', 'Ellie',  '205', '0985xxxx59', 'N', 'ellie.liu@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (101, 1, '黃O瑞', 'Bruce',  ' ',   '0926xxxx47', 'N', 'bruce.huang@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (103, 1, '陳O佳', 'Joyce',  ' ',   '0933xxxx83', 'N', 'joyce.chen@ooxx.com.tw');
INSERT INTO employee (employee_Id, company_Id, chinese_Name, english_Name, extension, phone, is_Leave, email) VALUES (105, 1, '蔡O騰', 'Allen',  ' ',   '0952xxxx35', 'Y', 'allen.tsai@ooxx.com.tw');
</pre>

## 編輯與執行iReport檔案
#### 新增Parameters<br/>
Parameters通常是從外部傳入的一些參數，可以用在報表的標題字串、或是SQL中的查詢字串......等等，每個Parameters對應的類型也是一個Java類別。<br/>
![](https://raw.githubusercontent.com/StevenHung/HW_20170503/master/img/iReport_design1.png)![](https://raw.githubusercontent.com/StevenHung/HW_20170503/master/img/iReport_design4.png)<br/>
Parameters可由java傳入，在此暫時先設定Default Value寫死；部分參數會拿來做SQL查詢條件，因此請務必設定相同。
* $P{company}:   
Parameter Class=java.lang.String<br/>
Default Value Expression = 'SL科技'<br/>
* $P{companyId}: 
Parameter Class=java.lang.Integer<br/>
Default Value Expression = 1<br/>
* $P{uniformNo}: 
Parameter Class=java.lang.Integer<br/>
Default Value Expression = '80xxxx37'<br/>
* $P{address}:   
Parameter Class=java.lang.String<br/>
Default Value Expression = '北市中正區XX路51號7樓之11'<br/>
* $P{company}:   
Parameter Class=java.lang.String<br/>
Default Value Expression = 'SL科技'<br/>
* $P{telephone}: 
Parameter Class=java.lang.String<br/>
Default Value Expression = '(02)2311xx12'<br/>
* $P{fax}:
Parameter Class=java.lang.String<br/>
Default Value Expression = '(02)2311xx27'<br/>
<br/>

#### 設定SQL for Fields<br/>
點選Report query按鈕 -> 輸入查詢條件的SQL -> 按下OK<br/>

Report query按鈕 <br/>
![](https://raw.githubusercontent.com/StevenHung/HW_20170503/master/img/iReport_query2.png)<br/>

輸入查詢條件的SQL<br/>
![](https://raw.githubusercontent.com/StevenHung/HW_20170503/master/img/iReport_query1.png)<br/>

<pre>
SELECT
     EMPLOYEE."EMPLOYEE_ID" AS employeeId,
     EMPLOYEE."COMPANY_ID" AS companyId,
     EMPLOYEE."CHINESE_NAME" AS chineseName,
     EMPLOYEE."ENGLISH_NAME" AS englishName,
     EMPLOYEE."EXTENSION" AS extension,
     EMPLOYEE."PHONE" AS phone,
     EMPLOYEE."IS_LEAVE" AS isLeave,
     EMPLOYEE."EMAIL" AS email
FROM
     "EMPLOYEE" EMPLOYEE
WHERE
     EMPLOYEE."COMPANY_ID" = $P{companyId}
AND
     EMPLOYEE."IS_LEAVE" = $P{isLeave}
</pre>

#### 新增Fields<br/>
Fields名稱請務必與table欄位相同，否則需於Report query的SQL中對欄位設定As。
![](https://raw.githubusercontent.com/StevenHung/HW_20170503/master/img/iReport_design2.png)
* $F{employeeId}:
Field Class=java.math.BigDecimal<br/>
* $F{companyId}:
Field Class=java.math.BigDecimal<br/>
* $F{chineseName}:
Field Class=java.lang.String<br/>
* $F{englishName}:
Field Class=java.lang.String<br/>
* $F{extension}:
Field Class=java.lang.String<br/>
* $F{phone}:
Field Class=java.lang.String<br/>
* $F{isLeave}:
Field Class=java.lang.String<br/>

#### 點選Prewiew查看結果<br/>
![](https://raw.githubusercontent.com/StevenHung/HW_20170503/master/img/iReport_design3.png)<br/>

## iReport區塊特性說明
* Title：只會在整個檔案的第一頁最上方出現。
* Page Header：除了第一頁會在Title底下以外，其他頁面Page Header都會在最上面。
* Column Header：顯示於每頁的Detail上。
* Detail：明細清單。
* Column Footer：顯示於每頁的Detail下。
* Page Footer：顯式於每頁結尾。
* Last Page Footer：與PageFooter相同, 若有定義時, 會在最後一頁取代PageFooter。
* Summary：顯示在最後一頁之後。
* Background：顯式於每一頁背景底層。