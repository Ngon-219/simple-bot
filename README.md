# Simple Python Bot

Chatbot đơn giản sử dụng Python và LangChain để đọc và xử lý file PDF.

## Yêu cầu

- Python 3.10+
- pip

## Cài đặt

### 1. Tạo virtual environment

```bash
python3 -m venv venv
```

### 2. Kích hoạt môi trường

```bash
source venv/bin/activate
```

### 3. Cài đặt dependencies

```bash
pip install -r requirements.txt
```

## Quản lý dependencies

Sau khi cài thêm package mới, cập nhật file requirements:

```bash
pip freeze > requirements.txt
```

## Sử dụng

```bash
python chat-bot.py
```

## Cấu trúc dự án

```
simple-python-bot/
├── chat-bot.py          # Script chính
├── requirements.txt     # Danh sách dependencies
└── README.md
```
