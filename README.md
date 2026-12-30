# n8n Automation Portfolio

Hands-on n8n workflow projects, built with AI assistance (2026).

## 1. AI Email Automation

**Flow:** Schedule (7:00) → Gmail (unread) → Gemini (classify) → Gemini (write reply) → Gmail draft → Label

- Classifies emails and writes Vietnamese reply drafts.
- Creates drafts only, so a person reviews before sending.
- Labels processed emails to avoid repeats.

**File:** [AI_Email_Automation.json](AI_Email_Automation.json)

![Email workflow](workflow%20Email.png)

## 2. Facebook Auto Posting

**Flow:** Schedule (7:30, 13:30) → Google Sheets → Google Drive → Facebook Graph API → Update Sheet → Telegram + Gmail

- Picks a pending post from Google Sheets and publishes an image or video.
- Updates the status and post link, then sends notifications.
- Image and video posting tested.

**File:** [Facebook_Auto_Posting.json](Facebook_Auto_Posting.json)

**Image posting**

![Image posting](workflow%20Facebook%20Up%20Images.png)

**Video posting**

![Video posting](workflow%20Facebook%20Up%20Video.png)

## Tech Stack

n8n · Google Gemini · Gmail · Google Sheets · Google Drive · Facebook Graph API · Telegram Bot

## How to Use

1. Download the JSON file and import it into n8n.
2. Set up your own credentials.
3. Create the Gmail label `Đã xử lý` and re-select it in the label node.
4. Replace the Sheet ID, Page ID, chat ID and recipient email.
5. Test before publishing.
---

# Danh mục tự động hóa n8n

Các bài thực hành tự động hóa quy trình bằng n8n, phát triển với sự hỗ trợ của AI (2026).

## 1. Tự động xử lý email bằng AI

**Quy trình:** Lịch chạy (7:00) → Gmail (chưa đọc) → Gemini (phân loại) → Gemini (viết trả lời) → Thư nháp → Gắn nhãn

- Phân loại email cần trả lời và soạn thư nháp tiếng Việt.
- Chỉ tạo nháp, người dùng duyệt trước khi gửi.
- Gắn nhãn email đã xử lý để tránh làm lại.

## 2. Tự động đăng bài Facebook

**Quy trình:** Lịch chạy (7:30, 13:30) → Google Sheets → Google Drive → Facebook Graph API → Cập nhật Sheet → Telegram + Gmail

- Lấy bài "Chưa đăng" trong Google Sheets và đăng ảnh hoặc video lên Page.
- Cập nhật trạng thái, link bài và gửi thông báo.
- Đã chạy thử đăng ảnh và video.

## Cách dùng

1. Tải file JSON và nhập vào n8n bằng **Import from File**.
2. Tạo và chọn thông tin xác thực của bạn.
3. Tạo nhãn Gmail `Đã xử lý` và chọn lại trong node gắn nhãn.
4. Thay Sheet ID, Page ID, chat ID và email nhận.
5. Chạy thử trước khi bật lịch.
