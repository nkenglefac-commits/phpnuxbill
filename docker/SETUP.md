# Run PHPNuxBill with Docker

This guide runs PHPNuxBill on your own computer, for learning and testing. Each person creates their own passwords.

Based on [PHPNuxBill](https://github.com/hotspotbilling/phpnuxbill), licensed under GPL v2 or later. See `LICENSE`.

## What you need

- [Git](https://git-scm.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows or Mac), or Docker Engine with Compose (Linux)
- An internet connection for the first build

On Windows, run the commands in **Git Bash**. Start Docker Desktop first.

## 1. Download

Replace `nkenglefac-commits` with the owner of this repository.

```bash
git -c core.autocrlf=false clone https://github.com/nkenglefac-commits/phpnuxbill.git
cd phpnuxbill
git config core.autocrlf false
cd docker
```

## 2. Put the app code in place

```bash
mkdir -p app
git -c core.autocrlf=false -C .. archive HEAD | tar -x -C app --exclude=docker
ls app
```

You should see `index.php`, `system` and `install`.

Do this on the **first setup only**. Running it again later can overwrite changes made in `app`.

## 3. Choose your own passwords

```bash
cp -n .env.example .env
nano .env
```

Set these values. Use your own passwords, with letters and numbers and no spaces.

```env
DB_NAME=phpnuxbill
DB_USER=nuxbill
DB_PASS=your-own-password
DB_ROOT_PASS=another-own-password
TZ=Africa/Douala
```

Save with **Ctrl+O**, **Enter**, then **Ctrl+X**. If nano shows `[DOS Format]`, press **Alt+D** before Enter.

Choose the passwords **before the first start**. Editing `.env` later does not change the passwords of an existing database.

## 4. Start

```bash
docker compose up -d --build
docker compose ps
```

After about a minute, `app`, `cron` and `db` should show **Up**.

## 5. Install

Open <http://localhost:8081/install> and enter:

| Field | Value |
|---|---|
| Host | `db` (not `localhost`) |
| Database name | your `DB_NAME` |
| Username | your `DB_USER` |
| Password | your `DB_PASS` |

Choose your own admin password, then click **Delete it now** on the last page.

```bash
docker compose restart cron
```

Sign in at <http://localhost:8081> using the admin area, with username `admin`.

## Daily use

Run these from the `docker` folder.

| Task | Command |
|---|---|
| Start | `docker compose up -d` |
| Stop | `docker compose stop` |
| Status | `docker compose ps` |
| Logs | `docker compose logs --tail=50 app cron db` |

**Warning:** `docker compose down -v` deletes the database.

## Backup

```bash
docker compose exec -T db sh -c 'mariadb-dump -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE"' > my-backup.sql
ls -lh my-backup.sql
```

Keep the backup, `.env` and the `app` folder in a private, safe place. Never upload them to GitHub.

## Common problems

| Message | Fix |
|---|---|
| `exec ... .sh: no such file or directory` | Run `find . -name "*.sh" -exec sed -i 's/\r$//' {} +` then `docker compose up -d --build` |
| `files are not in the mounted folder` | Do step 2, then `docker compose restart app cron` |
| `SQLSTATE[HY000] [2002]` in the installer | Use `db` as the host |
| `waiting for PHPNuxBill to be installed` | Finish step 5, then restart cron |
| Port already in use | Change `APP_PORT` or `DB_LOCAL_PORT` in `.env`, start again, and use the new port |

## Before real customers

This setup is reachable only from your own computer. A live service also needs an always-on server, HTTPS behind a reverse proxy, tested backups, a MikroTik connection, and any authorisation required by your telecom regulator.
