## Workflow details | Chi tiết quy trình

**AI Email Automation**
Schedule → Gmail (unread) → Gemini (classify) → Gemini (write reply) → Gmail draft → Label
- Chỉ tạo thư nháp, người dùng duyệt trước khi gửi.
  Creates drafts only, so a person reviews before sending.
- Trước khi chạy, tạo nhãn Gmail "Đã xử lý" và chọn lại trong node gắn nhãn.
  Create a Gmail label "Đã xử lý" and re-select it in the label node.

**Facebook Auto Posting**
Schedule → Google Sheets → Google Drive → Facebook Graph API → Update Sheet → Telegram + Gmail
- Cần thay Sheet ID, Page ID, chat ID và email nhận bằng thông tin của bạn.
  Replace the Sheet ID, Page ID, chat ID and recipient email with your own.
# n8n Automation Portfolio
# Danh mục dự án thực hành tự động hóa n8n

A collection of practical workflow automation projects developed with n8n, focusing on email automation and Facebook content publishing.

Tập hợp các bài thực hành xây dựng quy trình tự động hóa bằng n8n, tập trung vào tự động hóa email và đăng bài Facebook.

---

## 1. AI Email Automation

**Objective | Mục tiêu**

Practice building automated email workflows using n8n and AI-assisted development.

Thực hành xây dựng quy trình xử lý email tự động bằng n8n với sự hỗ trợ của AI.

**Workflow | Quy trình**

- Email automation using n8n.
- Workflow configuration and execution.
- AI-assisted workflow development.

- Tự động hóa email bằng n8n.
- Thiết lập và vận hành quy trình tự động.
- Phát triển workflow với sự hỗ trợ của AI.

**Workflow file:** `AI_Email_Automation.json`

---

## 2. Facebook Auto Posting

**Objective | Mục tiêu**

Practice automating Facebook content publishing using n8n.

Thực hành tự động hóa quy trình đăng nội dung lên Facebook bằng n8n.

**Workflow | Quy trình**

- Facebook integration.
- Automated content publishing workflow.
- Workflow configuration and execution.

- Kết nối Facebook.
- Xây dựng quy trình đăng nội dung tự động.
- Thiết lập và vận hành workflow.

**Workflow file:** `Facebook_Auto_Posting.json`

---

## 3. Technologies | Công nghệ sử dụng

- **n8n:** Workflow Automation | Tự động hóa quy trình.
- **AI Tools:** AI-assisted Development | Phát triển với sự hỗ trợ của AI.
- **JSON:** Workflow Export and Import | Xuất và nhập quy trình.
- **Email Integration:** Kết nối dịch vụ email.
- **Facebook Integration:** Kết nối Facebook.

---

## 4. How to Use | Hướng dẫn sử dụng

1. Download the workflow JSON file.
   Tải file JSON của workflow.

2. Open your n8n instance.
   Mở n8n của bạn.

3. Select Import from File.
   Chọn Import from File.

4. Configure the required credentials and connections.
   Cấu hình thông tin xác thực và các kết nối cần thiết.

5. Review and test the workflow before execution.
   Kiểm tra và chạy thử workflow trước khi sử dụng.

---

## 5. Security Notice | Lưu ý bảo mật

This repository should not contain personal credentials, API keys, or access tokens. Users must configure their own credentials before running the workflows.

Repository không chứa thông tin đăng nhập cá nhân, API key hoặc access token. Người sử dụng cần tự cấu hình thông tin xác thực trước khi chạy workflow.

---

## 6. About This Portfolio | Giới thiệu

These projects were developed as practical learning exercises in 2026, demonstrating hands-on experience with n8n workflow automation and AI-assisted development.

Đây là các bài thực hành được phát triển trong năm 2026, nhằm tích lũy kinh nghiệm thực tế về xây dựng workflow tự động hóa bằng n8n và phát triển với sự hỗ trợ của AI.

**Development Approach | Phương pháp phát triển:** AI-assisted Development – Phát triển với sự hỗ trợ của AI.
