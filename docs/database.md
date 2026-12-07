feat(database): implement SQLite persistence layer and schema

### Database Architecture & State Management (`database.py`)

To ensure persistence, auditability, and state management for the SOAR engine, I implemented a local SQLite database (`soar.db`) managed via `database.py`.

#### Key Highlights
- **Concurrency (WAL Mode):** Enabled `PRAGMA journal_mode=WAL;` (Write-Ahead Logging) to allow simultaneous read/write operations without locking issues when both the SOAR daemon and the future web dashboard access the database concurrently.
- **Deduplication & TTL Extension:** Configured `ON CONFLICT(ip) DO UPDATE` for active mitigations, automatically extending the ban duration if a recidivist attacker continues sending malicious traffic.
- **Audit Logging:** Soft-unblocking via status updates (`status = 'expired'`) rather than row deletion, preserving complete forensic audit trails.

#### Schema Overview
1. **`alerts` Table:** Stores full telemetry from Suricata's `eve.json` (source IP, destination IP/port, protocol, signature, severity, category, and action taken: `blocked`, `whitelisted`, `already_blocked`, or `logged_only`).
2. **`blocked_ips` Table:** Tracks active and historical bans with exact UTC expiration timestamps (`blocked_at`, `expires_at`), reason, severity, and status. Ready for external threat intelligence enrichment (`abuse_score`, `vt_malicious`).
3. **`whitelist` Table:** Stores protected interfaces and static IP exemptions to prevent self-inflicted Denial of Service against critical router interfaces.

```bash
import sqlite3
from datetime import datetime, timedelta, timezone
import config


def _utc_now():
    return datetime.now(timezone.utc).isoformat()


def get_connection():
    conn = sqlite3.connect(config.DB_PATH, timeout=10)
    conn.row_factory = sqlite3.Row
    conn.execute("PRAGMA journal_mode=WAL;")
    return conn


def init_db():
    with get_connection() as conn:
        # Tabela pentru istoricul complet al alertelor detectate
        conn.execute("""
            CREATE TABLE IF NOT EXISTS alerts (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                timestamp TEXT NOT NULL,
                src_ip TEXT NOT NULL,
                dest_ip TEXT,
                dest_port INTEGER,
                proto TEXT,
                signature TEXT,
                category TEXT,
                severity INTEGER,
                action_taken TEXT NOT NULL
            )
        """)

        # Tabela pentru IP-urile blocate activ sau expirate
        conn.execute("""
            CREATE TABLE IF NOT EXISTS blocked_ips (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                ip TEXT UNIQUE NOT NULL,
                reason TEXT,
                severity INTEGER,
                blocked_at TEXT NOT NULL,
                expires_at TEXT NOT NULL,
                status TEXT NOT NULL DEFAULT 'active',
                abuse_score INTEGER DEFAULT NULL,
                vt_malicious INTEGER DEFAULT NULL
            )
        """)

        # Tabela pentru adrese protejate (Whitelist)
        conn.execute("""
            CREATE TABLE IF NOT EXISTS whitelist (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                ip TEXT UNIQUE NOT NULL,
                note TEXT,
                added_at TEXT NOT NULL
            )
        """)

        # Inseram IP-urile predefinite din config.py
        for ip in config.DEFAULT_WHITELIST:
            conn.execute(
                "INSERT OR IGNORE INTO whitelist (ip, note, added_at) VALUES (?, ?, ?)",
                (ip, "Router / Protected IP", _utc_now()),
            )
        conn.commit()


def log_alert(alert, action_taken):
    with get_connection() as conn:
        conn.execute(
            """
            INSERT INTO alerts
            (timestamp, src_ip, dest_ip, dest_port, proto, signature, category, severity, action_taken)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
            """,
            (
                alert.get("timestamp") or _utc_now(),
                alert.get("src_ip"),
                alert.get("dest_ip"),
                alert.get("dest_port"),
                alert.get("proto"),
                alert.get("signature"),
                alert.get("category"),
                alert.get("severity"),
                action_taken,
            ),
        )
        conn.commit()


def is_whitelisted(ip):
    with get_connection() as conn:
        row = conn.execute("SELECT 1 FROM whitelist WHERE ip = ?", (ip,)).fetchone()
        return row is not None


def is_ip_blocked(ip):
    with get_connection() as conn:
        row = conn.execute(
            "SELECT 1 FROM blocked_ips WHERE ip = ? AND status = 'active'", (ip,)
        ).fetchone()
        return row is not None


def record_block(ip, reason, severity, duration_seconds):
    now = datetime.now(timezone.utc)
    expires_iso = (now + timedelta(seconds=duration_seconds)).isoformat()

    with get_connection() as conn:
        conn.execute(
            """
            INSERT INTO blocked_ips (ip, reason, severity, blocked_at, expires_at, status)
            VALUES (?, ?, ?, ?, ?, 'active')
            ON CONFLICT(ip) DO UPDATE SET
                reason = excluded.reason,
                severity = excluded.severity,
                blocked_at = excluded.blocked_at,
                expires_at = excluded.expires_at,
                status = 'active'
            """,
            (ip, reason, severity, now.isoformat(), expires_iso),
        )
        conn.commit()
    return expires_iso


def get_expired_blocks():
    now_iso = _utc_now()
    with get_connection() as conn:
        rows = conn.execute(
            "SELECT ip FROM blocked_ips WHERE status = 'active' AND expires_at <= ?",
            (now_iso,),
        ).fetchall()
        return [row["ip"] for row in rows]


def mark_unblocked(ip, new_status="expired"):
    with get_connection() as conn:
        conn.execute(
            "UPDATE blocked_ips SET status = ? WHERE ip = ?",
            (new_status, ip),
        )
        conn.commit()
```
