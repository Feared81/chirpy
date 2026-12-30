# Chirpy

A small HTTP server written in Go using only the standard library. It serves static files, offers a readiness check, and counts how many times the file server has been hit.

This project follows the [Boot.dev](https://www.boot.dev) course on building HTTP servers in Go.

## Requirements

- Go 1.27 or later

## Getting started

```bash
git clone https://github.com/Feared81/chirpy.git
cd chirpy
go build -o out && ./out
```

You can also run it directly:

```bash
go run .
```

The server listens on port **8080** and serves files from the project root.

## Endpoints

| Method | Path             | Description                                                              |
| ------ | ---------------- | ------------------------------------------------------------------------ |
| `GET`  | `/app/`          | Serves static files from the project root (for example `index.html` and `assets/logo.png`). Each request adds one to the hit counter. |
| `GET`  | `/api/healthz`   | Readiness check. Returns `200 OK` as plain text.                        |
| `GET`  | `/admin/metrics` | HTML page showing how many times the file server has been visited.      |
| `POST` | `/admin/reset`   | Sets the hit counter back to 0.                                          |

### Examples

```bash
# Load the home page
curl http://localhost:8080/app/

# Check that the server is ready
curl http://localhost:8080/api/healthz

# See the hit count
curl http://localhost:8080/admin/metrics

# Reset the hit count
curl -X POST http://localhost:8080/admin/reset
```

## Project structure

```
.
├── assets/
│   └── logo.png    # Static image served under /app/assets/
├── index.html      # Home page served at /app/
├── main.go         # Server setup, routes and handlers
└── go.mod
```

## Notes

- The hit counter is kept in memory (`atomic.Int32`), so it goes back to 0 whenever the server restarts.
- The port and file root are constants in `main.go`. Change them there if you need different values.
