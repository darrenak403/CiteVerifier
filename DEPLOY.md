# Hướng dẫn deploy CiteVerifier lên VPS

Hướng dẫn này dùng image Docker đã build sẵn (đẩy lên Docker Hub qua GitHub Actions). Trên VPS bạn **không cần** clone code, chỉ cần 2 file: `docker-compose.prod.yml` và `.env`.

## Trước khi bắt đầu

- VPS đã có Docker + Docker Compose (bỏ qua nếu đã có sẵn).
- Image đã được build và đẩy lên Docker Hub: việc này tự động chạy mỗi khi push code lên branch `main` (qua workflow [`docker-publish.yml`](.github/workflows/docker-publish.yml)). Workflow này cần 2 secret đã khai báo trong GitHub repo (Settings → Secrets and variables → Actions):
  - `DOCKER_USERNAME`
  - `DOCKER_PASSWORD` (nên dùng Access Token của Docker Hub, không dùng mật khẩu thật)

## Bước 1: Copy 2 file deploy lên VPS

```bash
mkdir -p ~/citeverifier && cd ~/citeverifier
scp docker-compose.prod.yml deploy.env.example user@your-vps:~/citeverifier/
```

## Bước 2: Tạo file `.env`

Trên VPS:

```bash
cd ~/citeverifier
cp deploy.env.example .env
nano .env
```

Sửa các giá trị cho đúng:

```
DOCKERHUB_USERNAME=<username docker hub của bạn>
IMAGE_TAG=latest
WEB_PORT=8092
DBLP_PORT=8093
CORS_ORIGINS=http://localhost:8092
```

- `DOCKERHUB_USERNAME`: phải đúng tên account đã push image (`<username>/citeverifier-web`, `<username>/citeverifier-dblp-service`).
- `CORS_ORIGINS`: nếu deploy ra domain thật qua Cloudflare Tunnel, xem phần [Deploy qua Cloudflare Tunnel](#deploy-qua-cloudflare-tunnel-tuỳ-chọn) dưới đây.

## Bước 3: Pull image và chạy

```bash
docker compose -f docker-compose.prod.yml --env-file .env pull
docker compose -f docker-compose.prod.yml --env-file .env up -d
```

Lệnh này khởi động 2 container:
- `citeverifier-dblp-service` — chạy ở port `${DBLP_PORT}` (mặc định `8093`), đây là trang console để build database DBLP.
- `citeverifier-web` — chạy ở port `${WEB_PORT}` (mặc định `8092`), đây là web UI để tìm kiếm/verify citation.

Hai container dùng chung 1 volume (`dblp_data`) để web đọc được file sqlite mà `dblp-service` build ra.

## Bước 4: Build database DBLP (chỉ làm 1 lần)

Database **không** được đóng gói sẵn trong image, cần build lần đầu sau khi container chạy:

1. Mở `http://<ip-hoặc-domain-vps>:8093/bootstrap`.
2. Bấm **Start** — hệ thống sẽ tải `dblp.xml.gz`/`dblp.dtd` từ dblp.org rồi build ra `dblp.sqlite`. File tải về khoảng 1GB, có thể mất từ vài chục phút tới vài giờ tuỳ cấu hình VPS.
3. Đợi `status` chuyển thành `completed`.

Database build xong sẽ được lưu lâu dài trong volume `dblp_data`, không mất khi restart hay update container.

## Bước 5: Kiểm tra

Mở `http://<ip-hoặc-domain-vps>:8092`, thử tìm 1 tiêu đề bài báo bất kỳ để xác nhận hoạt động.

## Cập nhật khi có version mới

Khi có image mới được push (commit mới lên `main`, hoặc tag `v*` nếu bạn cố định `IMAGE_TAG`):

```bash
cd ~/citeverifier
docker compose -f docker-compose.prod.yml --env-file .env pull
docker compose -f docker-compose.prod.yml --env-file .env up -d
```

Container sẽ được tạo lại với image mới, volume `dblp_data` vẫn giữ nguyên (không cần build lại database).

> ⚠️ Nếu `dblp-service` đang trong lúc build database mà bạn chạy lệnh update, quá trình build sẽ bị gián đoạn (container bị restart). Kiểm tra trạng thái ở `http://<host>:8093/bootstrap` trước, chỉ update khi `status` là `completed` hoặc `idle`.

## Các lệnh hữu ích

```bash
# Xem log
docker compose -f docker-compose.prod.yml logs -f citeverifier-web
docker compose -f docker-compose.prod.yml logs -f dblp-service

# Dừng container, GIỮ LẠI database đã build
docker compose -f docker-compose.prod.yml stop

# Dừng và xoá container (volume vẫn còn)
docker compose -f docker-compose.prod.yml down

# Dừng và XOÁ LUÔN database (hiếm khi cần dùng)
docker compose -f docker-compose.prod.yml down -v
```

## Deploy qua Cloudflare Tunnel (tuỳ chọn)

Nếu bạn có domain riêng quản lý trên Cloudflare (ví dụ `bean9.net`) và muốn expose ra internet qua Cloudflare Tunnel thay vì mở port trực tiếp trên VPS:

1. Cài `cloudflared` trên VPS, tạo 1 tunnel.
2. Vì web UI (8092) và bootstrap console (8093) là 2 ứng dụng hoàn toàn khác nhau (không phải cùng app, khác path), bạn cần map **2 subdomain riêng** tới 2 port, không thể chỉ tunnel 1 port mà dùng được cả hai. Khai báo trong `config.yml` của `cloudflared`:

   ```yaml
   tunnel: <tunnel-id>
   credentials-file: /root/.cloudflared/<tunnel-id>.json

   ingress:
     - hostname: app.bean9.net
       service: http://localhost:8092
     - hostname: dblp.bean9.net
       service: http://localhost:8093
     - service: http_status:404
   ```

3. Tạo DNS record cho từng hostname:
   ```bash
   cloudflared tunnel route dns <tunnel-id> app.bean9.net
   cloudflared tunnel route dns <tunnel-id> dblp.bean9.net
   ```
   Cloudflare tự cấp HTTPS, không cần cấu hình SSL/cert ở backend.

4. Sửa `CORS_ORIGINS` trong `.env` thành domain thật, dùng `https://` (vì Cloudflare terminate TLS trước khi traffic vào container):
   ```
   CORS_ORIGINS=https://app.bean9.net,https://dblp.bean9.net
   ```
   (`CORS_ORIGINS` chỉ thực sự cần thiết nếu có domain khác gọi cross-origin sang API của `dblp-service`; trang `/bootstrap` tự gọi API chính nó nên vẫn chạy được dù không set, nhưng set cho chắc.)

5. Restart để áp dụng `.env` mới:
   ```bash
   docker compose -f docker-compose.prod.yml --env-file .env up -d
   ```

Sau đó truy cập `https://app.bean9.net` và `https://dblp.bean9.net/bootstrap` — không cần mở port trực tiếp trên firewall VPS nữa.
