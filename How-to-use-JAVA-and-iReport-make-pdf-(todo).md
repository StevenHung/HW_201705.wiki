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


### Java Bean準備
<pre hight = '30'>
import java.math.BigDecimal;

/** 公司資料(物件) */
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
