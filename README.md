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

- Password: Hoc@02062004
  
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
- Service URL: http://wordpress:80

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/40244af1-3ed0-4ebc-a056-67736c1171e8" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/efbfb869-3ad1-4fca-bed5-0038a1df74eb" />


## 10. Kiểm tra truy cập website
Sau khi thêm route, chờ Cloudflare cập nhật DNS vài phút rồi truy cập:

```
https://blog.luongvanhoc.io.vn
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6bdacce0-9381-4c51-8f5d-ac3c377e32a6" />

Chọn ngôn ngữ

Điền

- Site Title: Website cá nhân của Học
- Username: admin
- Password: Hoc@02062004
- Email: luonghoc2604@gmail.com

Bấm Install WordPress

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/44ab2586-6dae-405a-9549-1335ec4a5fd4" />


Giao diện sau khi đăng nhập

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/07ae5125-882a-4922-a4f6-d81acb3aa047" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/16149548-d72a-48e3-ae0c-bba41cb926ce" />



## 11. Tạo bài viết thứ nhất: Giới thiệu bản thân

- Vào: Posts → Add Post

<img width="1980" height="1080" alt="image" src="https://github.com/user-attachments/assets/568d8ee7-098f-4918-a7a8-fb7b0b7e154b" />

Tạo bài viết xong

Kiểm tra lại nội dung đã đúng

Nếu muốn, có thể thêm:

- ảnh đại diện bằng Set featured image

- danh mục bằng Categories

Bấm:
-Publish

Sau khi bấm Publish

WordPress sẽ hỏi xác nhận, bạn bấm tiếp:

Publish lần nữa

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2624084e-ebde-4657-8d57-c3ad216ddf1e" />

- Bấm View Post: Để kiểm tra bài viết có hiển thị đúng trên website public không.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9f7ba978-9169-4dc7-8ac9-967be41a74b9" />


- Giới thiệu ngành học yêu thích 

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ae29d3bb-fe4a-4088-ab1c-27173e3a539a" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c8951eb2-4a7e-4327-bc34-470cf7a6d350" />



## 12. Nhận xét 

- Trong quá trình sử dụng, WordPress không quá khó, đặc biệt là khi chỉ dùng để viết bài và quản lý nội dung. Tuy nhiên, lúc cài đặt ban đầu vẫn cần biết một số kiến thức cơ bản về máy chủ, cơ sở dữ liệu và cách cấu hình hệ thống.

- Về công sức triển khai, nếu làm website đơn giản thì không quá phức tạp, nhưng khi kết hợp với Docker, MariaDB, phpMyAdmin và Cloudflare Tunnel thì sẽ mất thêm thời gian để cấu hình và sửa lỗi. Bù lại, sau khi cài xong thì việc sử dụng khá thuận tiện.

- Về tài nguyên máy chủ, WordPress có tiêu tốn RAM và CPU, nhất là khi chạy cùng nhiều dịch vụ khác. Tuy nhiên với một máy chủ cấu hình vừa phải thì mức sử dụng này vẫn chấp nhận được cho mục đích học tập và làm website cá nhân.






























