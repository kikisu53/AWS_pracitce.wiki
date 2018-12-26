#### VPC (virtual private cloud，虛擬網路環境，虛擬機房)
  * VPC 是 AWS 提供的虛擬網路環境建置服務。每個 VPC 都可定義 IP 範圍、子網路(subnet)、路由(router)、閘道(gateway)等。
#### 先決定區域：右上角的下拉式選單。不同區域價格不同。
#### AWS Services > VPC > Launch VPC Wizard
#### Step1. Select a VPC Configuration: 選擇適合的環境組合
#### Step2. 設定相關條件，可先使用預設。
#### 若選擇建立一個只有 public 環境的 VPC，Create 之後，會看到 1 VPC + 1 Subnets + 2 Route Table + 1 Internet Gateway + 1 DHCP options set + 1 Network ACLs + 1 Security Groups。