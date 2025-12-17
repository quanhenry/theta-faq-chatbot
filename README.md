# Phần 1: Theta Universe Media FAQ Chatbot

## Giới thiệu
Chatbot hỗ trợ nhân viên mới của Công ty TNHH Theta Universe Media. Sử dụng Flask backend với Gemini AI để trả lời các câu hỏi về công ty.

## Tính năng
- FAQ tự động về thông tin công ty
- Tích hợp Gemini AI cho câu hỏi phức tạp
- Giao diện web thân thiện
- Desktop app cho macOS
- Dữ liệu thực của Theta Universe Media

---

## Yêu cầu hệ thống
- **Docker Desktop** (đã cài đặt)
- **macOS** với Chrome browser
- **Terminal** access

---

## Bước 1: Chuẩn bị project

### 1.1. Tạo thư mục project
```bash
mkdir theta-chatbot
cd theta-chatbot
```

### 1.2. Tạo các files cần thiết

**Tạo `app.py`:**
```bash
touch app.py
# Copy nội dung app.py đã được cung cấp
```

**Tạo `requirements.txt`:**
```bash
echo "Flask==2.3.3
flask-cors==4.0.0
google-genai==0.5.0
gunicorn==21.2.0" > requirements.txt
```

**Tạo `Dockerfile`:**
```bash
cat > Dockerfile << 'EOF'
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN useradd --create-home --shell /bin/bash app && chown -R app:app /app
USER app

EXPOSE 8080

CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "--timeout", "60", "app:app"]
EOF
```

**Tạo `.dockerignore`:**
```bash
cat > .dockerignore << 'EOF'
__pycache__
*.pyc
*.pyo
*.pyd
.Python
.git
.gitignore
README.md
.env
.venv
.DS_Store
*.log
EOF
```

### 1.3. Kiểm tra files
```bash
ls -la
# Phải có: app.py, requirements.txt, Dockerfile, .dockerignore
```

---

## Bước 2: Build Docker Image

### 2.1. Build image
```bash
docker build -t theta-chatbot .
```

### 2.2. Kiểm tra image đã tạo
```bash
docker images
# Sẽ thấy: theta-chatbot   latest   ~280MB
```

---

## Bước 3: Chạy container

### 3.1. Start container
```bash
docker run -d -p 8080:8080 \
  -e GEMINI_API_KEY="AIzaSyDLMEfuLA1JDqR05MIYcP1kZaeofYh4i4A" \
  --name theta-chatbot \
  theta-chatbot
```

### 3.2. Kiểm tra container đang chạy
```bash
# Xem status
docker ps

# Test health check
curl http://localhost:8080/health

# Test trong browser
open http://localhost:8080
```

---

## Bước 4: Test ứng dụng

### 4.1. Test FAQ Database
Thử các câu hỏi sau và verify trả lời nhanh với source "FAQ Database":
- "Giờ làm việc của công ty?"
- "Địa chỉ công ty ở đâu?"
- "Liên hệ HR như thế nào?"
- "Có phải làm thứ 7?"

### 4.2. Test Gemini AI
Thử các câu hỏi sau và verify có "typing..." với source "Gemini AI":
- "Công ty có bao nhiêu nhân viên?"
- "Lương khởi điểm bao nhiêu?"
- "Có phòng gym không?"

### 4.3. Test Quick Buttons
Click các buttons: "Giờ làm việc", "Địa chỉ", "Văn hóa công ty", "Liên hệ HR", "Làm thứ 7"

---

## Bước 5: Tạo Desktop App với Chrome

### 5.1. Tạo launcher script
```bash
# Tạo script
cat > ~/theta-app.sh << 'EOF'
#!/bin/bash

# Kiểm tra Docker có chạy không
if ! docker info > /dev/null 2>&1; then
    echo "Docker chưa chạy. Vui lòng mở Docker Desktop."
    exit 1
fi

# Khởi động container nếu chưa chạy
if [ ! "$(docker ps -q -f name=theta-chatbot)" ]; then
    echo "Đang khởi động Theta Chatbot..."
    docker start theta-chatbot > /dev/null 2>&1
    if [ $? -ne 0 ]; then
        echo "Không thể khởi động container. Tạo container mới..."
        docker run -d -p 8080:8080 \
          -e GEMINI_API_KEY="AIzaSyDLMEfuLA1JDqR05MIYcP1kZaeofYh4i4A" \
          --name theta-chatbot \
          theta-chatbot
    fi
    echo "Đang chờ ứng dụng khởi động..."
    sleep 3
fi

# Kiểm tra ứng dụng có sẵn sàng không
if curl -s http://localhost:8080/health > /dev/null; then
    echo "Mở Theta FAQ Chatbot..."
    # Mở app trong Chrome với window riêng
    /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
      --app=http://localhost:8080 \
      --user-data-dir=/tmp/theta-app \
      --window-size=1000,700 \
      --disable-web-security \
      --disable-features=TranslateUI
else
    echo "Lỗi: Ứng dụng chưa sẵn sàng. Kiểm tra logs:"
    docker logs theta-chatbot --tail 10
fi
EOF

# Cho phép thực thi
chmod +x ~/theta-app.sh
```

### 5.2. Tạo alias để dễ sử dụng
```bash
# Thêm alias vào shell profile
echo 'alias theta="~/theta-app.sh"' >> ~/.zshrc
source ~/.zshrc

# Hoặc nếu dùng bash
echo 'alias theta="~/theta-app.sh"' >> ~/.bash_profile
source ~/.bash_profile
```

### 5.3. Chạy desktop app
```bash
# Cách 1: Chạy script trực tiếp
~/theta-app.sh

# Cách 2: Dùng alias (sau khi setup)
theta

# Cách 3: Chạy manual
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --app=http://localhost:8080 \
  --user-data-dir=/tmp/theta-app
```

---

## Quản lý Container

### Start/Stop container
```bash
# Start container
docker start theta-chatbot

# Stop container
docker stop theta-chatbot

# Restart container
docker restart theta-chatbot

# Xem logs
docker logs theta-chatbot

# Xem logs real-time
docker logs -f theta-chatbot
```

### Update ứng dụng
```bash
# Stop và remove container cũ
docker stop theta-chatbot
docker rm theta-chatbot

# Rebuild image với code mới
docker build -t theta-chatbot .

# Chạy container mới
docker run -d -p 8080:8080 \
  -e GEMINI_API_KEY="AIzaSyDLMEfuLA1JDqR05MIYcP1kZaeofYh4i4A" \
  --name theta-chatbot \
  theta-chatbot
```

### Cleanup (khi không dùng nữa)
```bash
# Stop và remove container
docker stop theta-chatbot
docker rm theta-chatbot

# Remove image
docker rmi theta-chatbot

# Cleanup Docker system
docker system prune
```

---

## Troubleshooting

### Container không start được
```bash
# Kiểm tra logs
docker logs theta-chatbot

# Kiểm tra port có bị conflict không
lsof -i :8080

# Kill process đang dùng port 8080
sudo lsof -ti:8080 | xargs kill -9
```

### App không response
```bash
# Test API health
curl http://localhost:8080/health

# Restart container
docker restart theta-chatbot

# Kiểm tra Gemini API key
docker exec theta-chatbot env | grep GEMINI
```

### Chrome không mở được
```bash
# Kiểm tra Chrome có cài đặt không
ls /Applications/Google\ Chrome.app/

# Nếu không có Chrome, dùng Safari
open -a Safari http://localhost:8080
```

---

## Thông tin kỹ thuật

### Tech Stack
- **Backend**: Flask (Python)
- **AI**: Google Gemini 2.0 Flash
- **Database**: In-memory FAQ dictionary
- **Container**: Docker
- **Desktop**: Chrome App Mode

### Environment Variables
- `GEMINI_API_KEY`: API key cho Google Gemini
- `PORT`: Port số (default: 8080)

### API Endpoints
- `GET /`: Main chatbot interface
- `POST /api/chat`: Chat API endpoint
- `GET /api/faq-list`: Get FAQ list
- `GET /health`: Health check

### Resource Usage
- **Docker image**: ~280MB
- **Memory**: ~512MB khi chạy
- **CPU**: Minimal, tăng khi gọi AI
- **Network**: Outbound HTTPS cho Gemini API

---

## Sử dụng hàng ngày

### Workflow cơ bản
1. Mở Terminal
2. Chạy: `theta` (hoặc `~/theta-app.sh`)
3. App sẽ mở trong cửa sổ riêng
4. Sử dụng chatbot như ứng dụng desktop

### Tips
- Container sẽ tự động start khi chạy script
- App có thể minimize/maximize như app thường
- Đóng cửa sổ không stop container
- Stop container để tiết kiệm tài nguyên: `docker stop theta-chatbot`

---

## Đóng góp

### Structure dự án
```
theta-chatbot/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── Dockerfile         # Docker configuration
├── .dockerignore      # Docker ignore file
└── README.md          # This file
```

### Thêm FAQ mới
Edit file `app.py`, thêm vào `COMPANY_FAQ` dictionary:
```python
"new_topic": {
    "keywords": ["keyword1", "keyword2"],
    "answer": "Câu trả lời mới"
}
```

### Update company data
Sửa đổi thông tin trong `COMPANY_FAQ` để cập nhật dữ liệu công ty.

---

**Phát triển bởi QuanNguyen**  
**AI Model**: Google Gemini 2.5 Flash  
**Version**: 1.0




# Phần 2: 🌶️Web Mì Cay AI - Smart Spicy Noodle Recommendation

## Cấu trúc dự án
- `backend/` - FastAPI + Ollama AI
- `frontend/` - Mobile-first web app  
- `admin/` - Quản lý menu, orders, analytics

## Chạy dự án
```bash
# Backend
cd backend && python app.py

# Admin
cd admin && python app.py
```

## Tính năng
- 🔥 AI gợi ý độ cay phù hợp
- 💰 Gợi ý combo theo budget
- 💬 Chat với AI tư vấn
- 📊 Admin dashboard
- 📱 Mobile responsive

## Tech Stack
- **Backend:** FastAPI + Ollama + Qwen2
- **Frontend:** Vanilla JS + CSS3
- **Admin:** FastAPI + Jinja2
- **Database:** JSON files (có thể nâng cấp SQL)


spicy-noodle-ai/
├── backend/           # 🔧 API + AI Engine
│   ├── routes/        # API endpoints
│   ├── models/        # Data models  
│   ├── data/          # JSON database
│   └── utils/         # Helper functions
├── frontend/          # 📱 Mobile Web App
│   ├── static/        # CSS, JS, Images
│   ├── components/    # HTML components
│   └── pages/         # Additional pages
├── admin/             # 🛠️ Dashboard quản lý
│   ├── templates/     # HTML templates
│   ├── static/        # Admin assets
│   └── routes/        # Admin endpoints
├── database/          # 💾 SQL files (optional)
├── deploy/            # 🚀 Nginx, configs
└── docs/              # 📚 Documentation
