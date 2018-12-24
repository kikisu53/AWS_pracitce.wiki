## 先當 EC2 是一台電腦吧
  * 不懂的名詞，可善用名詞旁邊的 information icon，或者有底線的名詞，可以滑動過去看說明。
### AWS Services > EC2 > Launch Instance
### Step1. Choose an AMI(Amazon Machine Image)：選個作業系統。
  * AMI = 虛擬機的 image 檔案。
  * Amazon Linux = Amazon 調校過的 CentOS 。
  * Free tier only: 新帳號一年內免費，通常是便宜的方案。
### Step2. Choose an Instance Type：決定設備，包括 CPU、記憶體、硬碟、網路。
  * Family: General purpose, Compute optimized, GPU graphics, Memory optimized, Storage optimized.
  * Instance Store: EBS only 代表只能使用外接式硬碟。AWS 不保證每次重啟 EC2 重新啟動時使用的是同一顆硬碟，若使用 EC2 的自帶硬碟，資料會消失。
### Step3. Configure Instance Details：決定這台電腦的網路位置，public IP，權限設定等等。
 * 如果沒有設定 VPC 跟 Subnet，這步驟就會出問題，因為沒有網路位置可以選擇。設定 VPC 跟 Subnet
  