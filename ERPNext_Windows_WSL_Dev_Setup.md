# Cài đặt ERPNext trên Windows bằng WSL2 (Chuẩn cho Dev Team)

Tài liệu này hướng dẫn **cách nhanh – ổn định – đúng chuẩn** để cài ERPNext trên Windows cho môi trường **DEV**, sử dụng **WSL2 + Docker Desktop + frappe_docker**.

---

## 1. Kiến trúc chuẩn (BẮT BUỘC)
```
Windows
 └─ WSL2 (Ubuntu)
     └─ Docker Desktop (WSL backend)
         └─ frappe_docker
             └─ ERPNext
```

> ❗ Không cài ERPNext native trên Windows.

---

## 2. Cài WSL2 + Ubuntu
Mở **PowerShell (Run as Administrator)**:
```powershell
wsl --install -d Ubuntu
```

Restart → mở **Ubuntu** → tạo user/password.

Kiểm tra:
```powershell
wsl -l -v
```
Yêu cầu: Ubuntu **VERSION = 2**

---

## 3. Cài Docker Desktop
1. Tải **Docker Desktop for Windows**
2. Cài đặt → restart nếu được yêu cầu

### Cấu hình Docker Desktop (rất quan trọng)
Docker Desktop → **Settings**:
- **General**: ✔ Use the WSL 2 based engine
- **Resources → WSL Integration**:
  - ✔ Enable integration
  - ✔ Tick **Ubuntu**
- Apply & Restart

Kiểm tra trong Ubuntu:
```bash
docker --version
docker compose version
docker run hello-world
```

---

## 4. Cài ERPNext bằng frappe_docker
Trong **Ubuntu (WSL)**:
```bash
cd ~
git clone https://github.com/frappe/frappe_docker
cd frappe_docker
```

Chạy ERPNext (dev nhanh nhất):
```bash
docker compose -f pwd.yml up -d
```

Theo dõi tạo site:
```bash
docker compose -f pwd.yml logs -f create-site
```

Khi thấy `Site created` → xong.

---

## 5. Truy cập ERPNext
Mở trình duyệt Windows:
```
http://localhost:8080
```
(hoặc port khác nếu đổi trong `pwd.yml`)

Login mặc định:
- User: `Administrator`
- Password: `admin`
→ đổi mật khẩu ngay.

---

## 6. Xác định site name (rất quan trọng)
```bash
docker compose -f pwd.yml exec backend bash
cd /home/frappe/frappe-bench
ls sites
```

Ví dụ site hợp lệ:
```
site1.localhost
```

---

## 7. Cài custom app (ví dụ)
```bash
bench get-app <path_or_git_repo>
bench --site site1.localhost install-app <app_name>
bench --site site1.localhost migrate
bench restart
```

---

## 8. DEV code bằng VS Code (khuyến nghị)
- Cài VS Code
- Cài extension **Dev Containers**
- Attach vào container backend:
  - `Dev Containers: Attach to Running Container`
- Open folder:
```
/home/frappe/frappe-bench
```

Code app nằm tại:
```
frappe-bench/apps/<your_app>
```

---

## 9. Lỗi thường gặp
### Port 8080 bị chiếm
→ Đổi port trong `pwd.yml`, ví dụ:
```yaml
ports:
  - "8090:8080"
```

### Site does not exist
→ Dùng sai site name → kiểm tra lại thư mục `sites/`

---

## 10. Checklist cho Dev Team
- ✔ WSL2 + Ubuntu
- ✔ Docker Desktop (WSL integration ON)
- ✔ frappe_docker chạy bằng `pwd.yml`
- ✔ Biết chính xác site name
- ✔ Code trong container (`frappe-bench/apps`)

---

**Khuyến nghị**: Dùng chung tài liệu này cho toàn bộ team để tránh lệch môi trường.
