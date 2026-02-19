# news.online

The $56,000 domain. AI-powered video and audio news — like TV, but smarter. Built in Rust. Coming soon.

## Development

```bash
# Build backend
cd backend
cargo build --release -p news-server

# Run locally
DATABASE_PATH=./news.db STATIC_DIR=../frontend cargo run -p news-server
```

## Deployment

Deployed to [Fly.io](https://fly.io) via GitHub Actions.

```bash
flyctl deploy
```

## Architecture

- **Backend**: Rust (axum) + SQLite
- **Frontend**: Vanilla JS PWA
- **Deploy**: Fly.io (news-online)
