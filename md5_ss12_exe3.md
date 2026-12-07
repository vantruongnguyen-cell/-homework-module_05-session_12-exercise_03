# Bài tập 3: Cấu hình Header Security (Vận dụng chuyên sâu)

## 1. Mục tiêu và ý nghĩa các Security Headers
- `X-Frame-Options: SAMEORIGIN`: Chống tấn công Clickjacking, chỉ cho phép nhúng khung trên cùng origin.
- `X-Content-Type-Options: nosniff`: Chống MIME-sniffing, ngăn trình duyệt tự đoán sai kiểu nội dung.
- `Strict-Transport-Security: max-age=31536000; includeSubDomains`: Kích hoạt HSTS trong 365 ngày cho domain và các subdomain.

## 2. Cấu hình Nginx hoàn chỉnh
```nginx
server {
    listen 443 ssl;
    server_name secure.example.com;

    ssl_certificate /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 3. Kiểm tra và kiểm chứng bằng `curl -I`
```bash
sudo nginx -t
sudo systemctl reload nginx
curl -I -k [https://secure.example.com](https://secure.example.com)
```
