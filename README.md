# Họ và tên: Lương Văn Học - MSSV:K225480106025
# Lớp: K58KTPM
# Môn: Phát triển ứng dụng với mã nguồn mở-TEE0421

# Bài tập 03: SỬ DỤNG WORDPRESS ĐỂ TẠO WEB SITE




# Hướng dẫn làm bài: Sử dụng WordPress để tạo website

## 1. Mục tiêu bài tập
Bài tập yêu cầu:
- Dùng **Docker trên Ubuntu** để chạy 3 service trong file `docker-compose.yml`:
  - `mariadb:latest`
  - `phpmyadmin:latest`
  - `wordpress:latest`
- Cấu hình để hệ thống hoạt động bình thường.
- Dùng **Cloudflare Tunnel** để public website ra một **subdomain**.
- Tạo 2 bài viết trong WordPress:
  - 1 bài giới thiệu bản thân sinh viên.
  - 1 bài giới thiệu ngành học yêu thích ở TNUT.
- Viết nhận xét về việc dùng WordPress để tạo website.

---

## 2. Chuẩn bị môi trường

### 2.1. Yêu cầu
- Máy ảo **Ubuntu** chạy trên VMware.
- Đã SSH vào Ubuntu từ máy thật.
- Có sẵn domain trên Cloudflare để tạo subdomain public website.
- Máy Ubuntu cần có đủ dung lượng trống.

### 2.2. Kiểm tra dung lượng
Nếu máy báo lỗi `No space left on device`, cần kiểm tra và mở rộng dung lượng trước:

```bash
df -h
lsblk
```

Nếu Ubuntu dùng LVM và còn dung lượng trống trong volume group, có thể mở rộng root volume:

```bash
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
df -h
```

Sau khi mở rộng xong, đảm bảo ổ `/` còn đủ trống để lưu file và chạy container.

---

## 3. Cài đặt Docker

Cập nhật hệ thống và cài Docker:

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-plugin
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
```

Sau đó đăng xuất SSH rồi đăng nhập lại để quyền `docker` có hiệu lực.

Kiểm tra:

```bash
docker --version
docker compose version
```

---

## 4. Tạo thư mục dự án

```bash
mkdir -p ~/wordpress-project
cd ~/wordpress-project
```

---

## 5. Tạo file `docker-compose.yml`

Tạo file:

```bash
nano docker-compose.yml
```

Nội dung file:

```yaml name=docker-compose.yml
services:
  db:
    image: mariadb:latest
    container_name: wordpress-db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppassword
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - wpnet

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: wordpress-phpmyadmin
    restart: always
    depends_on:
      - db
    environment:
      PMA_HOST: db
      PMA_PORT: 3306
    ports:
      - "8081:80"
    networks:
      - wpnet

  wordpress:
    image: wordpress:latest
    container_name: wordpress-app
    restart: always
    depends_on:
      - db
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppassword
      WORDPRESS_DB_NAME: wordpress
    ports:
      - "8082:80"
    volumes:
      - wp_data:/var/www/html
    networks:
      - wpnet

volumes:
  db_data:
  wp_data:

networks:
  wpnet:
```

### Giải thích:
- `db`: chạy MariaDB để lưu dữ liệu cho WordPress.
- `phpmyadmin`: giao diện web để kiểm tra database.
- `wordpress`: website WordPress chính.
- `8081:80`: truy cập phpMyAdmin qua cổng 8081.
- `8082:80`: truy cập WordPress qua cổng 8082.

---

## 6. Chạy hệ thống

Chạy lệnh:

```bash
docker compose up -d
```

Kiểm tra container:

```bash
docker ps
```

Nếu các container đều ở trạng thái `Up` thì hệ thống đã chạy thành công.

---

## 7. Mở WordPress lần đầu

Mở trình duyệt và truy cập:

```bash
http://IP_MAY_AO:8082
```

Ví dụ:

```bash
http://192.168.1.15:8082
```

Khi vào WordPress lần đầu:
- Chọn ngôn ngữ.
- Nhập tên website.
- Tạo tài khoản quản trị.
- Hoàn tất cài đặt.

Sau đó đăng nhập vào trang quản trị WordPress.

---

## 8. Mở phpMyAdmin

Truy cập:

```bash
http://IP_MAY_AO:8081
```

Đăng nhập:
- **Username**: `wpuser`
- **Password**: `wppassword`

Hoặc:
- **Username**: `root`
- **Password**: `rootpassword`

Mục đích của phpMyAdmin là kiểm tra database, không cần tạo bảng thủ công vì WordPress sẽ tự tạo khi khởi chạy.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/883d47c9-c155-41e9-a082-d3fc88e297d4" />


## 9. Cài Cloudflare Tunnel để public website

### 9.1. Cài cloudflared
```bash
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb -o cloudflared.deb
sudo dpkg -i cloudflared.deb
```

Kiểm tra:

```bash
cloudflared --version
```
<img width="1980" height="1080" alt="image" src="https://github.com/user-attachments/assets/3b07a9e4-79d0-40a1-a9d2-7ab0de19fbbd" />

### 9.2. Đăng nhập Cloudflare
```bash
cloudflared tunnel login
```

Lệnh này sẽ tạo link để đăng nhập Cloudflare bằng trình duyệt.  
Chọn domain bạn muốn sử dụng.

### 9.3. Tạo tunnel
```bash
cloudflared tunnel create wordpress-tunnel
```

### 9.4. Tạo file cấu hình tunnel
Tạo thư mục cấu hình:

```bash
sudo mkdir -p /etc/cloudflared
```

Tạo file:

```bash
sudo nano /etc/cloudflared/config.yml
```

Nội dung mẫu:

```yaml
tunnel: wordpress-tunnel
credentials-file: /home/admin1/.cloudflared/<UUID>.json

ingress:
  - hostname: wp.yourdomain.com
    service: http://localhost:8082
  - hostname: pma.yourdomain.com
    service: http://localhost:8081
  - service: http_status:404
```

Thay:
- `wp.yourdomain.com` bằng subdomain thật của bạn.
- `pma.yourdomain.com` nếu muốn public luôn phpMyAdmin.
- `<UUID>` bằng file credentials thực tế trong `~/.cloudflared/`.

### 9.5. Tạo DNS route
```bash
cloudflared tunnel route dns wordpress-tunnel wp.yourdomain.com
```

Nếu muốn public phpMyAdmin:

```bash
cloudflared tunnel route dns wordpress-tunnel pma.yourdomain.com
```

### 9.6. Chạy tunnel
```bash
cloudflared tunnel run wordpress-tunnel
```

Nếu muốn chạy nền như service:

```bash
sudo cloudflared service install
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
```

---

## 10. Tạo bài viết thứ nhất: Giới thiệu bản thân

### Gợi ý tiêu đề
**Giới thiệu bản thân - Sinh viên TNUT**

### Nội dung nên có:
- Họ tên
- MSSV
- Lớp
- Khoa
- Ngành học
- Sở thích
- Mục tiêu học tập
- Ảnh cá nhân
- Có thể chèn thêm video hoặc âm thanh

### Gợi ý nội dung mẫu
> Xin chào, mình là một sinh viên của Trường Đại học Kỹ thuật Công nghiệp Thái Nguyên (TNUT).  
> Mình đang học ngành Kỹ thuật máy tính.  
> Trong thời gian học tập, mình yêu thích các môn liên quan đến lập trình, phần cứng máy tính và mạng máy tính.  
> Ngoài giờ học, mình thích nghe nhạc, tìm hiểu công nghệ và thực hành với hệ điều hành Linux, Docker, và máy chủ ảo.  
> Mục tiêu của mình là học tốt chuyên ngành và tích lũy thêm nhiều kỹ năng thực tế để phục vụ công việc sau này.

---

## 11. Tạo bài viết thứ hai: Giới thiệu ngành học yêu thích

### Gợi ý tiêu đề
**Ngành Kỹ thuật máy tính tại TNUT**

### Nội dung nên có:
- Giới thiệu ngành học
- Lý do yêu thích
- Các môn học liên quan
- Cơ hội nghề nghiệp
- Ảnh, video minh họa

### Gợi ý nội dung mẫu
> Ngành Kỹ thuật máy tính là ngành học kết hợp giữa phần cứng và phần mềm.  
> Đây là ngành học phù hợp với những bạn yêu thích máy tính, vi điều khiển, hệ thống nhúng và lập trình.  
> Tại TNUT, sinh viên được học các kiến thức nền tảng về điện tử, lập trình, hệ điều hành và mạng máy tính.  
> Sau khi tốt nghiệp, sinh viên có thể làm việc trong các lĩnh vực như phát triển phần mềm nhúng, quản trị hệ thống, kiểm thử phần cứng hoặc kỹ sư hệ thống.  
> Đây là một ngành học thực tế, có nhiều ứng dụng trong đời sống và công nghiệp hiện đại.

---

## 12. Nhận xét về việc sử dụng WordPress

### Gợi ý nội dung nhận xét
> WordPress là một công cụ mã nguồn mở rất tiện lợi để xây dựng website nhanh chóng.  
> Ưu điểm là dễ cài đặt, giao diện quản trị đơn giản, có nhiều plugin và theme hỗ trợ.  
> Khi triển khai bằng Docker, việc cài đặt và di chuyển hệ thống trở nên thuận tiện hơn.  
> Tuy nhiên, WordPress có thể tiêu tốn tài nguyên tương đối nếu cài nhiều plugin hoặc theme nặng.  
> Ngoài ra, nếu public website ra Internet thì cần chú ý bảo mật, cập nhật phiên bản và cấu hình quyền truy cập hợp lý.

---

## 13. Các hình ảnh cần chụp để nộp bài
Bạn nên chụp lại:
- File `docker-compose.yml`
- Kết quả `docker ps`
- WordPress chạy thành công
- phpMyAdmin đăng nhập được
- Cloudflare Tunnel hoặc subdomain public
- Bài viết giới thiệu bản thân
- Bài viết giới thiệu ngành học
- Phần nhận xét cuối bài

---

## 14. Kết luận
Sau khi hoàn thành các bước trên, bạn sẽ có:
- 1 hệ thống WordPress chạy bằng Docker trên Ubuntu.
- 1 cơ sở dữ liệu MariaDB.
- 1 giao diện quản lý database bằng phpMyAdmin.
- 1 website public qua Cloudflare Tunnel.
- 2 bài viết đúng yêu cầu đề bài.

---

## 15. Tóm tắt lệnh quan trọng

```bash
# Cài Docker
sudo apt update
sudo apt install -y docker.io docker-compose-plugin

# Tạo thư mục dự án
mkdir -p ~/wordpress-project
cd ~/wordpress-project

# Chạy WordPress
docker compose up -d

# Kiểm tra container
docker ps

# Kiểm tra dung lượng
df -h
lsblk

# Mở rộng LVM nếu cần
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv

# Cài cloudflared
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb -o cloudflared.deb
sudo dpkg -i cloudflared.deb

# Đăng nhập Cloudflare
cloudflared tunnel login
```




yml
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1a0b9f5e-cc46-4d9d-9d2d-2b08a0149501" />








<img width="1980" height="1080" alt="image" src="https://github.com/user-attachments/assets/0fa80305-d975-4124-9841-06840c6bbd82" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/dc76788e-5791-492f-ae30-36921bd6384b" />























