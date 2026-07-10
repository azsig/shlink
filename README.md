# shlink

Konfigurasi Docker Compose untuk deploy Shlink di server Armbian ARM64 dengan:

- `be` (backend Shlink)
- `fe` (frontend Shlink Web Client)
- `db` (container utilitas SQLite)

Port host `8080` tidak dipakai, jadi konfigurasi default memakai:

- Backend API: `8081`
- Frontend: `8082`

## Menjalankan

```bash
docker compose up -d
```

## Catatan

- Database memakai SQLite dan disimpan persisten di volume `shlink_data`.
- Jika ingin ganti port host, ubah bagian `ports` di `/home/runner/work/shlink/shlink/docker-compose.yml`.
