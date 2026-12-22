# NFToken Bot — Discord + Railway

## Variables
- `DISCORD_TOKEN` (obligatoria): token del bot.
- `PORT` (Railway la inyecta): puerto del health server.

## Local
pip install -r requirements.txt
export DISCORD_TOKEN=tu_token
xvfb-run --auto-servernum python bot.py

## Railway
1. Sube el repo a GitHub.
2. New Project → Deploy from GitHub repo.
3. Verifica Root Directory: debe ser la carpeta con bot.py y Dockerfile.
4. Variables → agrega DISCORD_TOKEN.
5. Deploy.

## Uso
/netflix region:US

## Health
GET / y /healthz responden 200.
