# Hướng dẫn deploy CiteVerifier lên VPS

Dùng image Docker đã build sẵn (tự động đẩy lên Docker Hub qua GitHub Actions mỗi khi push code). Trên VPS không cần clone code, chỉ cần 2 file: `docker-compose.prod.yml` và `.env`.

## Chuẩn bị

- VPS đã có Docker + Docker Compose.
- GitHub repo đã khai báo 2 secret (Settings → Secrets and variables → Actions) để workflow [`docker-publish.yml`](.github/workflows/docker-publish.yml) build & push image lên Docker Hub:
  - `DOCKER_USERNAME`
  - `DOCKER_PASSWORD` (nên dùng Access Token của Docker Hub, không dùng mật khẩu thật)

## Deploy lần đầu

**1. Tạo thư mục và file cấu hình trên VPS**

```bash
mkdir -p ~/citeverifier && cd ~/citeverifier
```

Tạo file `docker-compose.prod.yml` với nội dung (copy từ repo, hoặc paste trực tiếp bằng `nano docker-compose.prod.yml`):

```yaml
services:
  dblp-service:
    image: ${DOCKERHUB_USERNAME}/citeverifier-dblp-service:${IMAGE_TAG:-latest}
    container_name: citeverifier-dblp-service
    ports:
      - '${DBLP_PORT:-8093}:8091'
    environment:
      DATA_DIR: '/data'
      CORS_ORIGINS: '${CORS_ORIGINS:-http://localhost:8092}'
    volumes:
      - dblp_data:/data
    restart: unless-stopped

  citeverifier-web:
    image: ${DOCKERHUB_USERNAME}/citeverifier-web:${IMAGE_TAG:-latest}
    container_name: citeverifier-web
    ports:
      - '${WEB_PORT:-8092}:8092'
    environment:
      DBLP_DB_PATH: '/data/dblp.sqlite'
      CITEVERIFIER_DATA_DIR: '/runtime'
    volumes:
      - dblp_data:/data
      - citeverifier_runtime:/runtime
    depends_on:
      - dblp-service
    restart: unless-stopped

volumes:
  dblp_data:
  citeverifier_runtime:
```

**2. Tạo file `.env`**

```bash
nano .env
```

```
DOCKERHUB_USERNAME=<username docker hub của bạn>
IMAGE_TAG=latest
WEB_PORT=8092
DBLP_PORT=8093
CORS_ORIGINS=http://localhost:8092
```

- `DOCKERHUB_USERNAME` phải đúng tên account đã push image (`<username>/citeverifier-web`, `<username>/citeverifier-dblp-service`).

**3. Pull image và chạy**

```bash
docker compose -f docker-compose.prod.yml --env-file .env pull
docker compose -f docker-compose.prod.yml --env-file .env up -d
```

Khởi động 2 container, dùng chung volume `dblp_data`:

- `citeverifier-dblp-service` — port `${DBLP_PORT}` (mặc định `8093`) — console build database DBLP.
- `citeverifier-web` — port `${WEB_PORT}` (mặc định `8092`) — web UI tìm kiếm/verify citation.

**4. Build database DBLP (chỉ làm 1 lần)**

Database không đóng gói sẵn trong image, cần build lần đầu:

1. Mở `http://<ip-hoặc-domain-vps>:8093/bootstrap`.
2. Bấm **Start** — hệ thống tải `dblp.xml.gz`/`dblp.dtd` từ dblp.org rồi build ra `dblp.sqlite`. File ~1GB, có thể mất từ vài chục phút tới vài giờ.
3. Đợi `status` chuyển thành `completed`.

Database build xong lưu lâu dài trong volume `dblp_data`, không mất khi restart hoặc update container.

**5. Kiểm tra**

Mở `http://<ip-hoặc-domain-vps>:8092`, thử tìm 1 tiêu đề bài báo để xác nhận hoạt động.

## Redeploy (khi có version mới)

Mỗi khi push code mới lên `main`, GitHub Actions tự build & push image mới lên Docker Hub. Trên VPS chỉ cần:

```bash
cd ~/citeverifier
docker compose -f docker-compose.prod.yml --env-file .env pull
docker compose -f docker-compose.prod.yml --env-file .env up -d
```

Container được tạo lại với image mới, volume `dblp_data` vẫn giữ nguyên (không mất database đã build).

> ⚠️ Nếu `dblp-service` đang build database mà bạn redeploy, quá trình build sẽ bị gián đoạn (container restart). Kiểm tra `status` ở `http://<host>:8093/bootstrap` trước, chỉ redeploy khi `status` là `completed` hoặc `idle`.

## Khi cần sửa `docker-compose.prod.yml` hoặc `.env`

Sửa trực tiếp trên VPS bằng `nano`, không cần đụng tới code/CI-CD:

```bash
cd ~/citeverifier
nano docker-compose.prod.yml   # hoặc: nano .env
```

Sửa xong, áp dụng lại:

```bash
docker compose -f docker-compose.prod.yml --env-file .env up -d
```

(không cần `pull` nếu chỉ đổi file cấu hình, image không đổi).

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
