## JasperReport 簡介
JasperReport是一個用Java開發的開源的程式庫，使用者能夠透過它，利用Java語言來開發具有報表功能的程式。

### 基本物件
* #### jrxml：report樣式定義檔
  可透過iReport設計產生。
* #### JasperDesign : report樣式定義物件
  利用JRXmlLoader.load, 將jrxml讀入。<br>
  利用Jasper相關的API產生。
* #### JasperReport : design編譯後的report物件
  利用JasperCompileManager.compileReport, 將design物件讀入
* #### JasperPrint : 放入資料後準備進行輸出的物件
  利用JasperFillManager.fillReport, 將report物件與相關動態參數讀入。

### JasperReport 生命週期
![](https://github.com/StevenHung/HW_201705/blob/master/img/iReportObjectLifeCycle.png)

### jrxml準備
原始檔位置： https://github.com/StevenHung/HW_201705/blob/master/iReportSrc/report2.jrxml

### Java Bean準備
<pre hight = '30'>
import java.math.BigDecimal;

/** 公司資料(Bean) */
public class Company {
	
	private BigDecimal companyId;
	private String company;
	private String uniformNo;
	private String address;
	private String telephone;
	private String fax;
	
	public Company(BigDecimal companyId, String company, String uniformNo, String address, String telephone, String fax) {
		super();
		this.companyId = companyId;
		this.company = company;
		this.uniformNo = uniformNo;
		this.address = address;
		this.telephone = telephone;
		this.fax = fax;

	}

	public BigDecimal getCompanyId() {
		return companyId;
	}

	public void setCompanyId(BigDecimal companyId) {
		this.companyId = companyId;
	}

	public String getCompany() {
		return company;
	}

	public void setCompany(String company) {
		this.company = company;
	}

	public String getUniformNo() {
		return uniformNo;
	}

	public void setUniformNo(String uniformNo) {
		this.uniformNo = uniformNo;
	}

	public String getAddress() {
		return address;
	}

	public void setAddress(String address) {
		this.address = address;
	}

	public String getTelephone() {
		return telephone;
	}

	public void setTelephone(String telephone) {
		this.telephone = telephone;
	}

	public String getFax() {
		return fax;
	}

	public void setFax(String fax) {
		this.fax = fax;
	}
}
</pre>
<pre>import java.math.BigDecimal;

/** 員工資料(Bean) */
public class Employee {
	
	private BigDecimal employeeId;
	private BigDecimal companyId;
	private String chineseName;
	private String englishName;
	private String extension;
	private String phone;
	private String email;
	private String isLeave;
	
	public Employee(BigDecimal employeeId, BigDecimal companyId, String chineseName, String englishName, String extension, String phone, String email, String isLeave) {
		super();
		this.employeeId = employeeId;
		this.companyId = companyId;
		this.chineseName = chineseName;
		this.englishName = englishName;
		this.extension = extension;
		this.phone = phone;
		this.email = email;
		this.isLeave = isLeave;
	}

	public BigDecimal getEmployeeId() {
		return employeeId;
	}

	public void setEmployeeId(BigDecimal employeeId) {
		this.employeeId = employeeId;
	}

	public BigDecimal getCompanyId() {
		return companyId;
	}

	public void setCompanyId(BigDecimal companyId) {
		this.companyId = companyId;
	}

	public String getChineseName() {
		return chineseName;
	}

	public void setChineseName(String chineseName) {
		this.chineseName = chineseName;
	}

	public String getEnglishName() {
		return englishName;
	}

	public void setEnglishName(String englishName) {
		this.englishName = englishName;
	}

	public String getExtension() {
		return extension;
	}

	public void setExtension(String extension) {
		this.extension = extension;
	}

	public String getPhone() {
		return phone;
	}

	public void setPhone(String phone) {
		this.phone = phone;
	}

	public String getEmail() {
		return email;
	}

	public void setEmail(String email) {
		this.email = email;
	}

	public String getIsLeave() {
		return isLeave;
	}

	public void setIsLeave(String isLeave) {
		this.isLeave = isLeave;
	}
}
</pre>

### 程式主流程
<pre>import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

import net.sf.jasperreports.engine.JRException;
import net.sf.jasperreports.engine.JasperCompileManager;
import net.sf.jasperreports.engine.JasperFillManager;
import net.sf.jasperreports.engine.JasperPrint;
import net.sf.jasperreports.engine.JasperReport;
import net.sf.jasperreports.engine.data.JRBeanCollectionDataSource;
import net.sf.jasperreports.engine.design.JasperDesign;
import net.sf.jasperreports.engine.xml.JRXmlLoader;
import net.sf.jasperreports.view.JasperViewer;
import tw.com.softleader.ireport.model.Company;
import tw.com.softleader.ireport.model.Employee;

public class TestJasperReport {
	
	/** 主流程 */
	public static void main(String[] args) throws IOException, JRException {
		TestJasperReport testApp = new TestJasperReport();
		
		// 依傳入的檔案位置，讀入jrxml
		InputStream jrxml2 = new FileInputStream("C:/Users/admin/Desktop/SL/教育訓練/softleader-training-course-master/2016Q2/softleader-training-ireport/src/main/resources/jrxml/report2.jrxml");
		
		// 將jrxml轉為JasperDesign
		JasperDesign design2 = JRXmlLoader.load(jrxml2);
		
		// 將JasperDesign轉為JasperReport
		JasperReport report2 = JasperCompileManager.compileReport(design2);
		
		// 處理parameter
		Map<String, Object> report2_parameters = testApp.getParameter(new BigDecimal(1));
		
		// 處理datasource
		List<Employee> report2_data = testApp.getDatasource(new BigDecimal(1));
		JRBeanCollectionDataSource report2_datasource = new JRBeanCollectionDataSource(report2_data);
		
		// 將JasperReport轉為JasperPrint(parameter與datasource於這一步放入)
		JasperPrint print2 = JasperFillManager.fillReport(report2, report2_parameters, report2_datasource);
		
		// 預覽
		JasperViewer.viewReport(print2);
		
		// 輸出為pdf
		// JasperExportManager.exportReportToPdfStream(print3, new FileOutputStream(new File("TestReport.pdf")));
	}

	/** 取得iReport要使用的Parameter 
	 * Key名稱必需與report1.jrxml內設定的Parameter一致 */
	public Map<String, Object> getParameter(BigDecimal companyId) {
		Map<String, Object> parameters = new HashMap<>();
		Company company = this.getCompanys().stream().filter(e -> e.getCompanyId().compareTo(companyId) == 0).findFirst().orElse(null);
		if(company != null) {
			parameters.put("company", company.getCompany());
			parameters.put("uniformNo", company.getUniformNo());
			parameters.put("telephone", company.getTelephone());
			parameters.put("address", company.getAddress());
			parameters.put("fax", company.getFax());
		}
		return parameters;
	}
	
	/** 取得iReport要使用的Detail明細資料 
	 * Bean屬性名稱必需與report1.jrxml內設定的Fields一致 */
	public List<Employee> getDatasource(BigDecimal companyId) {
		List<Employee> employees = getEmployees().stream().filter(e -> e.getCompanyId().compareTo(companyId) == 0)
															.filter(e -> "N".equals(e.getIsLeave())).collect(Collectors.toList());
		return employees;
	}
	
	/** 取得所有公司資料 */
	public List<Company> getCompanys() {
		List<Company> result = new ArrayList<Company>();
		result.add(new Company(new BigDecimal(1), "80xxxx37", "SL科技", "北市中正區XX路51號7樓之11", "(02)2311xx12", "(02)2311xx27"));
		result.add(new Company(new BigDecimal(2), "80xxxx38", "ST科技", "北市中正區XX路51號7樓之12", "(02)2311xx32", "(02)2311xx32"));
		return result;
	}

	/** 取得所有員工資料 */
	public List<Employee> getEmployees() {
		List<Employee> result = new ArrayList<Employee>();
		result.add(new Employee(new BigDecimal(1), new BigDecimal(1), "李O貴", "Gary", "101", "0922xxxx98", "gary@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(5), new BigDecimal(1), "李O晟", "Jack", "201", "0918xxxx60", "jack@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(17), new BigDecimal(1), "范O煒", "John", "140", "0937xxxx36", "john@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(28), new BigDecimal(1), "劉O瑜", "Naomi", "122", "0921xxxx13", "naomi.liu@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(33), new BigDecimal(1), "何O宇", "Matt", "111", "0952xxxx30", "matt.ho@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(37), new BigDecimal(1), "林O葶", "Stacey", "127", "0961xxxx80", "matt.ho@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(54), new BigDecimal(1), "徐O維", "David", "", "0928xxxx92", "david.hsu@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(60), new BigDecimal(1), "劉O昇", "Sam", "", "0928xxxx60", "sam.liu@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(63), new BigDecimal(1), "李O勳", "Ken", "", "0963xxxx27", "ken.lee@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(69), new BigDecimal(1), "鍾O安", "Ray", "", "0928xxxx19", "ray.chung@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(76), new BigDecimal(1), "方O馨", "Vicky", "", "0926xxxx42", "vicky.fang@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(78), new BigDecimal(1), "蔡O璋", "Chris", "", "0956xxxx40", "chris.tsai@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(82), new BigDecimal(1), "傅O棋", "French", "139", "0952xxxx42", "french.fu@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(83), new BigDecimal(1), "盧O民", "Joshua", "210", "0977xxxx03", "joshua.lu@ooxx.com.tw", "Y"));
		result.add(new Employee(new BigDecimal(85), new BigDecimal(1), "林O逸", "Toba", "", "0983xxxx02", "toba.lin@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(86), new BigDecimal(1), "黃O霖", "Frank", "131", "0939xxxx98", "frank.huang@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(91), new BigDecimal(1), "徐O絜", "Sunny", "133", "0936xxxx15", "unny.hsu@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(94), new BigDecimal(1), "劉O君", "Ellie", "205", "0985xxxx59", "ellie.liu@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(101), new BigDecimal(1), "黃O瑞", "Bruce", "", "0926xxxx47", "bruce.huang@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(103), new BigDecimal(1), "陳O佳", "Joyce", "", "0933xxxx83", "joyce.chen@ooxx.com.tw", "N"));
		result.add(new Employee(new BigDecimal(105), new BigDecimal(1), "蔡O騰", "Allen", "", "0952xxxx35", "allen.tsai@ooxx.com.tw", "N"));
		return result;
	}
}
</pre>

### 結果呈現
![](https://github.com/StevenHung/HW_201705/blob/master/img/showReport_1.png)