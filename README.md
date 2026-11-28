# King Khufu Adventure — Game Backend and Web Client

A browser-game project with a FastAPI backend and a React-based client. The backend source describes player progression, game inventory/abilities, marketplace listings, auctions, account authentication, and real-time updates.

## Main files

- `backend.py`: FastAPI service, SQLAlchemy models, authentication, player/game state, marketplace and auction endpoints, optional Redis support, and WebSocket functionality.
- `frontend_game.jsx`: React client with routing, Axios API access, authentication context, and token-expiry handling.
- `setup.sh`: historical convenience script for preparing a local development environment.

Although the repository is named `Mario-Egypt-`, the backend identifies the game as **King Khufu Adventure**. The README uses the title present in the backend rather than assuming the repository name is the game title.

## Backend setup

Use Python 3.10+ and install the Python packages imported by `backend.py` (FastAPI, Uvicorn, SQLAlchemy, Pydantic Settings, Passlib, python-jose, and optional Redis support). Configure the required `JWT_SECRET` in a private environment before importing or starting the backend.

```bash
python -m venv .venv
source .venv/bin/activate
pip install fastapi uvicorn sqlalchemy pydantic-settings passlib[bcrypt] python-jose[cryptography] python-multipart
uvicorn backend:app --reload --host 127.0.0.1 --port 8000
```

The React client requires a standard React/Vite toolchain and dependencies including `react-router-dom`, `axios`, and `jwt-decode`. The repository currently provides the JSX source but does not include a complete checked-in frontend package manifest.

## Configuration

The backend settings include the database URL, JWT secret/algorithm, token lifetime, account-lock settings, CORS origins, optional Redis URL, and rate-limit settings. Use distinct secrets for each environment and keep them outside Git.

## Important safety notes

- Do not run `setup.sh` blindly on a workstation: it can terminate processes named `uvicorn` and `vite`, clear the npm cache, install packages globally, create a development environment file, and start network services.
- The setup helper contains a weak development-secret fallback. Replace it with a randomly generated secret supplied securely; never use the fallback for a shared or production deployment.
- Review account authorization, auction/payment/escrow semantics, WebSocket access controls, CORS, and rate limiting before exposing the service.
- The presence of JWT handling or database models does not establish that the whole game economy is secure or production-ready.

## Project status

This repository is a development project. No automated end-to-end test suite or production deployment profile has been verified from the current root files.

## License

No license file is currently present.
