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

<img width="1105" height="642" alt="image" src="https://github.com/user-attachments/assets/20ecb37e-f825-445c-9676-bd2325efc150" />

## 4. Tạo thư mục dự án

```bash
mkdir -p ~/wordpress-project
cd ~/wordpress-project
```

<img width="1106" height="643" alt="image" src="https://github.com/user-attachments/assets/00e228c8-0109-4076-a282-adca6181a892" />

## 5. Tạo file `docker-compose.yml`

Tạo file:

```bash
nano docker-compose.yml
```

Nội dung file:

```yaml name=docker-compose.yml
version: "3.9"

services:
  db:
    image: mariadb:latest
    container_name: wordpress_db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppassword
    volumes:
      - db_data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: wordpress_phpmyadmin
    restart: unless-stopped
    depends_on:
      - db
    environment:
      PMA_HOST: db
      PMA_PORT: 3306
    ports:
      - "8080:80"

  wordpress:
    image: wordpress:latest
    container_name: wordpress_site
    restart: unless-stopped
    depends_on:
      - db
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppassword
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp_data:/var/www/html
    ports:
      - "8081:80"

volumes:
  db_data:
  wp_data:
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/82780157-b73d-43d1-b607-93ec26d3708e" />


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

<img width="1980" height="1080" alt="image" src="https://github.com/user-attachments/assets/748bebc0-90fa-4e1f-a3f9-4f535b614e97" />


## 7.  Truy cập và cấu hình WordPress

**Truy cập phpMyAdmin**

Mở trình duyệt và vào:

```
http://192.168.1.15:8080
```

- Thông tin đăng nhập:

Username: root

Password: rootpassword

<img width="1980" height="1080" alt="image" src="https://github.com/user-attachments/assets/7b62375e-e5b5-49b9-aee1-876790daeced" />



**Truy cập WordPress**

Mở trình duyệt và vào:

```
http://192.168.1.15:8081
```
chọn ngôn ngữ

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0552a546-0d7a-426b-9677-a00e91f48cf6" />

- Site Title: Website cá nhân của Học
  
- Username: admin

- Password: Admin@123456
  
- Your Email: luongvanhoc@gmail.com
  
- Search engine visibility: bỏ chọn

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a7528a6c-7b2f-4ba6-96c4-91b92524917c" />


## 9. Cài Cloudflare Tunnel để public website

### 9.1. Cài cloudflared
```bash
sudo apt install -y curl
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb -o cloudflared.deb
sudo dpkg -i cloudflared.deb
```

Kiểm tra:

```bash
cloudflared --version
```
<img width="1980" height="1080" alt="image" src="https://github.com/user-attachments/assets/480801ad-9546-4a79-af81-86195cc7feb2" />

### 9.2. Cấu hình Cloudflare Tunnel

**1. Mở trang Tunnels trên Cloudflare Vào Cloudflare Dashboard:**

- link trang:https://dash.cloudflare.com/eca47aefb6c2ec71ed1f9fb746cfd073/tunnels

- Chọn Networking

- Chọn Tunnels

- Bấm Create Tunnel

<img width="1980" height="1080" alt="image" src="https://github.com/user-attachments/assets/0fa80305-d975-4124-9841-06840c6bbd82" />

**2. Tạo tunnel mới Ở màn hình Create a Tunnel:**

- Nhập tên tunnel ```wordpress-tunnel```

- Bấm Create Tunnel

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/dc76788e-5791-492f-ae30-36921bd6384b" />


- Chọn môi trường Docker
- Copy lệnh đó và dùng trong docker-compose.yml để chạy tunnel cùng với project.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c900fea7-0f63-4a2b-9917-7a5e4faceecd" />

Cloudflare sẽ cung cấp lệnh chạy cloudflared bằng Docker.

```
eyJhIjoiZWNhNDdhZWZiNmMyZWM3MWVkMWY5ZmI3NDZjZmQwNzMiLCJ0IjoiNTg4ZGZhNDQtN2YyOS00YjI4LWI5N2QtNGQ1MzRkOTU0NDhmIiwicyI6Ik9EY3hOREZtT1RJdE5tUXpOUzAwWmpnNExUbG1Oemd0T1RCa1lqTTROMlJsWm1ZdyJ9
```

- cho code sau thêm vào docker-compose.yml

```bash
nano docker-compose.yml
```

```
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: wordpress_cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token eyJhIjoiZWNhNDdhZWZiNmMyZWM3MWVkMWY5ZmI3NDZjZmQwNzMiLCJ0IjoiNTg4ZGZhNDQtN2YyOS00YjI4LWI5N2QtNGQ1MzRkOTU0NDhmIiwicyI6Ik9EY3hOREZtT1RJdE5tUXpOUzAwWmpnNExUbG1Oemd0T1>    depends_on:
      - wordpress
```


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f02ae51d-293a-49df-a8d9-53ada2d10855" />

Sau khi thêm xong
- Chạy:
```
docker compose down -v
docker compose up -d
```

- Rồi kiểm tra:

```
docker ps
docker logs wordpress_cloudflared
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/687d52c3-31ab-4799-bb4f-1465e32803dc" />

- sau khi chạy xong quay lại Cloudflare và nhấn Continue

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/62d9247e-1e4f-4448-a8ca-e5b8fcd471e9" />

**3. Tạo DNS route**

B1: Mở tab Routes Trong tunnel ```wordpress-tunnel```


<img width="1980" height="1080" alt="image" src="https://github.com/user-attachments/assets/32878e3d-dc1f-4a0f-8e11-b0c7fee8e5c2" />

B2: chọn tab **Routes**.
- Bấm Add route

<img width="1980" height="1080" alt="image" src="https://github.com/user-attachments/assets/1b8c1950-e302-4892-b3ac-40a72d1df17d" />

B3: Chọn: Published application

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e8ce2b25-3aeb-4c92-bb1f-b153458429b0" />

B4: Điền thông tin route Tại cửa sổ Add published application, điền:

- Subdomain: blog
- Domain: luongvanhoc.io.vn
- Path: để trống hoặc nhập /
- Service URL: http://wordpress:80

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/40244af1-3ed0-4ebc-a056-67736c1171e8" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/efbfb869-3ad1-4fca-bed5-0038a1df74eb" />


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




































