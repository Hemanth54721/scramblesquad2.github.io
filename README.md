# scramblesquad2.github.io
"""
================================================================================
EXAM CONTROL PANEL & EXAMINATION PORTAL — SQLite GHOST PAPER EDITION (v2.0)
================================================================================
Complete, zero-dependency Python web application (Python 3.9+ stdlib only)
backed by persistent SQLite (`ghost_paper.db`).

Key Capabilities:
  1. Modern Sidebar + White & Blue Dashboard UI (vivid bold blue Centre names)
  2. Visible Live Leak-Tracing Sandbox (`sandbox_runs/SBX-<ID>/`):
     - Iterates EACH leaked question one-by-one across all 500 exam centres
     - Shows real-time narrowing funnel (500 -> ~20 -> 1) + live sandbox console
     - Pinpoints the exact leaked centre (exact Q-ID & SequenceMatcher >= 0.72)
     - Automatically assigns a new 0%-overlap equal-difficulty 90-Q paper to that centre
  3. Admin Portal — Assign & Send Papers + Counter Leaks:
     - Assign & Send paper to any specific centre OR bulk-send to all 500 centres
     - Counter-Leak workflow: trace -> quarantine -> assign new V2+ paper -> send & reschedule
     - Tracks every delivery in SQLite `dispatch_log` + exports authorized `.txt` + <=200B QR
  4. Updated Security System:
     - 3-of-4 Trustee Quorum (`Gagan`, `Aditya`, `Rizwan`, `Hemanth` | Name + IST Time SHA-256, max 3 attempts)
     - 3-Member Centre Portal Gate (`ck7007`, `ks9009`, `ui1080` distinct SHA-256 check)
     - 3-Hour IST Portal & GitHub Repo Monitor ('https://github.com/scramblesquad2.github.io')
  5. Student Examination Portal (`Name` + `Name+Number` login, strict 3-hour timer, live 90-Q exam)
  6. Three Execution Modes:
       python ghost_paper_app.py           # Full Web App at http://127.0.0.1:5000
       python ghost_paper_app.py --cli     # Interactive Terminal Admin Menu
       python ghost_paper_app.py --portal  # 3-Member Gate + IST Login + GitHub Monitor
================================================================================
"""

import difflib
import hashlib
import json
import os
import random
import re
import secrets
import sqlite3
import sys
import threading
import time
import webbrowser
from collections import Counter
from datetime import datetime, timedelta, timezone
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.error import HTTPError, URLError
from urllib.parse import parse_qs, urlparse
from urllib.request import Request, urlopen

# ==============================================================================
# CONFIGURATION & CONSTANTS
# ==============================================================================
DB = "ghost_paper.db"
OUTPUT = "papers"
SANDBOX_DIR = "sandbox_runs"

TOPICS = [
    "Topic 1: Cryptography & PKI",
    "Topic 2: Data Structures & Algorithms",
    "Topic 3: Operating Systems",
    "Topic 4: Database Management Systems",
    "Topic 5: Computer Networks",
    "Topic 6: Distributed Consensus",
    "Topic 7: Computer Architecture",
    "Topic 8: Software Engineering",
    "Topic 9: AI & Leak Forensics",
    "Topic 10: Discrete Mathematics",
]

SETTERS = [f"SETTER-{i:02d}" for i in range(1, 41)]
CENTRES = [f"CENTRE-{i:03d}" for i in range(1, 501)]
TRUSTEES = ["Gagan", "Aditya", "Rizwan", "Hemanth"]  # 3-of-4 Trustee Quorum
QUORUM_REQUIRED = 3

CURATED_CENTRE_NAMES = [
    "MVJCE Bengaluru Centre-001",
    "RVCE Mysore Road Centre-002",
    "BMSCE Bull Temple Centre-003",
    "PESU Ring Road Centre-004",
    "MSRIT Mathikere Centre-005",
    "NITK Surathkal Centre-006",
    "DSCE Kumaraswamy Centre-007",
    "SJCE Mysuru Centre-008",
    "NIE Mysuru South Centre-009",
    "BVBCET Hubballi Centre-010",
    "KLE Tech Belagavi Centre-011",
    "MIT Manipal Coastal Centre-012",
]

TOPIC_CONCEPTS = [
    ["AES-256-GCM nonce integrity", "Shamir secret sharing quorum", "SHA-256 Merkle tree root"],
    ["Red-Black tree height invariant", "Kruskal minimum spanning tree", "Dynamic programming knapsack"],
    ["Preemptive MLFQ scheduling", "Belady optimal page replacement", "Banker deadlock avoidance"],
    ["BCNF schema normalization", "B+ tree leaf range scan", "MVCC snapshot serializability"],
    ["TCP congestion window cwnd", "CIDR subnet mask allocation", "BGP route hijack mitigation"],
    ["Raft leader election term", "Lamport vector clock order", "Byzantine 3f+1 fault quorum"],
    ["5-stage RISC hazard forwarding", "MESI cache coherence protocol", "Hardware TPM attestation"],
    ["Cyclomatic complexity bound", "Immutable append-only audit", "Circuit breaker fault gate"],
    ["Bayesian leak attribution", "SequenceMatcher paraphrase hit", "Collusion intersection test"],
    ["Planar graph chromatic bound", "Extended Euclidean modular inv", "Surjective mapping count"],
]

IST = timezone(timedelta(hours=5, minutes=30))
MEMBER_PASSWORDS = ["ck7007", "ks9009", "ui1080"]
MEMBER_PASSWORD_HASHES = {
    hashlib.sha256(pw.encode("utf-8")).hexdigest() for pw in MEMBER_PASSWORDS
}
ALLOWED_TEAM_MEMBERS = {"Hemanth", "Rizwan", "Aditya", "Gagan"}
ALLOWED_TEAM_LOWER = {m.lower(): m for m in ALLOWED_TEAM_MEMBERS}
MAX_LOGIN_ATTEMPTS = 3

PORTAL_MONITOR_CONFIG = {
    "url": "'https://github.com/scramblesquad2.github.io",
    "start_ist": datetime(2026, 12, 10, 20, 0, tzinfo=IST),
    "duration_hours": 3,
    "user_agent": "Hemanth/5.0",
    "unlocked_center": None,
}

DB_LOCK = threading.RLock()
ADMIN_SESSIONS = {}
STUDENT_SESSIONS = {}
ADMIN_LOGIN_ATTEMPTS = {}
SANDBOX_HISTORY = []


def connect():
    conn = sqlite3.connect(DB, timeout=30.0)
    conn.row_factory = sqlite3.Row
    return conn


REGIONAL_CITIES = [
    "Bengaluru", "Mysuru", "Mangaluru", "Hubballi", "Belagavi",
    "Chennai", "Hyderabad", "Mumbai", "Pune", "New Delhi",
    "Kolkata", "Ahmedabad", "Jaipur", "Kochi", "Coimbatore",
    "Thiruvananthapuram", "Visakhapatnam", "Bhopal", "Lucknow", "Chandigarh",
]
REGIONAL_INSTS = [
    "Institute of Technology", "College of Engineering", "National Assessment Hub",
    "Science & Tech Campus", "University Exam Hall", "Polytechnic Testing Centre",
    "Autonomous Engineering Block", "Regional Technical Academy",
]


def get_centre_display_name(centre_code: str) -> str:
    idx = int(centre_code.split("-")[1])
    if idx <= len(CURATED_CENTRE_NAMES):
        return CURATED_CENTRE_NAMES[idx - 1]
    city = REGIONAL_CITIES[(idx - 1) % len(REGIONAL_CITIES)]
    inst = REGIONAL_INSTS[(idx - 1) % len(REGIONAL_INSTS)]
    zone = ["North", "South", "East", "West", "Central"][idx % 5]
    return f"{city} {zone} {inst} #{idx:03d}"


def is_centre_offline(centre_code: str) -> int:
    idx = int(centre_code.split("-")[1])
    return 1 if (idx % 5 == 0) else 0


def diff_tier(d: float) -> str:
    if d < -0.5:
        return "Easy"
    if d <= 0.5:
        return "Medium"
    return "Hard"


def normalize(text: str) -> str:
    return re.sub(r"\s+", " ", re.sub(r"[^a-z0-9 ]", " ", (text or "").lower())).strip()


def fast_hash(text: str) -> str:
    return hashlib.sha256(text.encode("utf-8")).hexdigest()[:16].upper()


def build_svg_qr(seed_text: str, locked: bool = False) -> str:
    if locked:
        return (
            '<svg viewBox="0 0 88 88" width="88" height="88" '
            'style="background:#F8FAFC;border:1px solid #E2E8F0;border-radius:10px;">'
            '<text x="44" y="48" text-anchor="middle" font-size="10" font-weight="700" fill="#94A3B8">LOCKED</text>'
            "</svg>"
        )
    seed_int = int(hashlib.sha256(seed_text.encode("utf-8")).hexdigest()[:12], 16)
    rng = random.Random(seed_int)
    n = 13
    sz = 88.0 / n
    rects = []
    for r in range(n):
        for c in range(n):
            corner = (r < 3 and c < 3) or (r < 3 and c >= n - 3) or (r >= n - 3 and c < 3)
            if corner or rng.random() > 0.48:
                rects.append(
                    f'<rect x="{c * sz:.1f}" y="{r * sz:.1f}" width="{sz:.1f}" height="{sz:.1f}" fill="#1D4ED8"/>'
                )
    return (
        '<svg viewBox="0 0 88 88" width="88" height="88" '
        'style="background:#fff;border:1px solid #BFDBFE;border-radius:10px;">'
        + "".join(rects)
        + "</svg>"
    )


# ==============================================================================
# DATABASE INITIALIZATION (SQLite `ghost_paper.db`)
# ==============================================================================
def initialize():
    os.makedirs(OUTPUT, exist_ok=True)
    os.makedirs(SANDBOX_DIR, exist_ok=True)
    with DB_LOCK, connect() as db:
        db.execute("""
        CREATE TABLE IF NOT EXISTS questions(
            id TEXT PRIMARY KEY,
            topic TEXT,
            setter TEXT,
            difficulty REAL,
            question TEXT,
            a TEXT,
            b TEXT,
            c TEXT,
            d TEXT,
            answer TEXT,
            status TEXT DEFAULT 'ACTIVE'
        )
        """)

        db.execute("""
        CREATE TABLE IF NOT EXISTS papers(
            paper_id TEXT PRIMARY KEY,
            centre TEXT,
            centre_name TEXT,
            offline INTEGER DEFAULT 0,
            version INTEGER DEFAULT 1,
            release_time TEXT,
            status TEXT,
            avg_difficulty REAL DEFAULT 0.0,
            commit_hash TEXT,
            reschedule_note TEXT DEFAULT ''
        )
        """)

        db.execute("""
        CREATE TABLE IF NOT EXISTS paper_questions(
            paper_id TEXT,
            question_id TEXT
        )
        """)

        db.execute("""
        CREATE TABLE IF NOT EXISTS approvals(
            paper_id TEXT,
            trustee TEXT,
            approved_at TEXT,
            PRIMARY KEY(paper_id, trustee)
        )
        """)

        db.execute("""
        CREATE TABLE IF NOT EXISTS global_quorum(
            trustee TEXT PRIMARY KEY,
            approved_at TEXT
        )
        """)

        db.execute("""
        CREATE TABLE IF NOT EXISTS audit_log(
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            timestamp TEXT,
            centre TEXT,
            centre_name TEXT,
            old_paper_id TEXT,
            new_paper_id TEXT,
            quarantined_count INTEGER,
            new_release_time TEXT,
            payload_bytes INTEGER
        )
        """)

        db.execute("""
        CREATE TABLE IF NOT EXISTS dispatch_log(
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            timestamp TEXT,
            centre TEXT,
            centre_name TEXT,
            paper_id TEXT,
            version INTEGER,
            channel TEXT,
            action_type TEXT,
            sent_by TEXT,
            payload_bytes INTEGER
        )
        """)

        db.execute("""
        CREATE TABLE IF NOT EXISTS submissions(
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            student_name TEXT,
            centre TEXT,
            paper_id TEXT,
            answered_count INTEGER,
            score INTEGER,
            submitted_at TEXT
        )
        """)

        db.execute("CREATE INDEX IF NOT EXISTS idx_pq_paper ON paper_questions(paper_id)")
        db.execute("CREATE INDEX IF NOT EXISTS idx_pq_q ON paper_questions(question_id)")
        db.execute("CREATE INDEX IF NOT EXISTS idx_papers_centre ON papers(centre)")


# ==============================================================================
# 1. GENERATE 3,000-QUESTION BANK (SQLite)
# ==============================================================================
def generate_question_bank():
    rng = random.Random(42)
    scenarios = [
        "high-throughput cluster", "air-gapped exam vault", "zero-trust campus LAN",
        "multi-region replica", "low-bandwidth edge node", "hardware security module",
        "Byzantine relay mesh", "encrypted cold archive", "real-time audit stream",
        "federated identity gateway",
    ]
    metrics = [
        "tail latency", "collision resistance", "memory footprint", "throughput ceiling",
        "recovery RTO", "entropy margin", "packet drop rate", "key rotation cost",
        "consensus finality", "verification overhead",
    ]
    rows = []
    for t_idx, topic in enumerate(TOPICS):
        concepts = TOPIC_CONCEPTS[t_idx]
        for i in range(300):
            number = (t_idx * 300) + i + 1
            setter = SETTERS[(number - 1) % 40]
            difficulty = round(-1.5 + 3.0 * ((i % 100) / 99.0), 3)
            qid = f"Q{number:04d}"
            concept = concepts[i % 3]
            param = 16 + ((number * 17 + t_idx * 13) % 400)
            tier = diff_tier(difficulty)
            sc_label = scenarios[(i // 3) % len(scenarios)]
            mt_label = metrics[(i // 30) % len(metrics)]
            question = (
                f"{topic} [{tier}]: In a {sc_label}, evaluate {mt_label} of {concept} "
                f"at scale factor {param} for case #{i + 1} (Ref {qid})."
            )
            rows.append((
                qid,
                topic,
                setter,
                difficulty,
                question,
                f"Option A: Deterministic bound O(log {param}) for {concept}",
                f"Option B: Quorum invariant across {(param % 19) + 3} active partitions",
                f"Option C: Verified state threshold {(param % 29) + 5} units",
                f"Option D: Zero-exposure proof with variance {abs(difficulty):.2f}",
                rng.choice(["A", "B", "C", "D"]),
                "ACTIVE",
            ))

    with DB_LOCK, connect() as db:
        db.execute("DELETE FROM questions")
        db.executemany("INSERT INTO questions VALUES(?,?,?,?,?,?,?,?,?,?,?)", rows)
    return len(rows)


# ==============================================================================
# 2. GENERATE BALANCED EQUAL-DIFFICULTY PAPERS (90 Qs, 9/TOPIC, <=6/SETTER)
# ==============================================================================
def generate_one_paper(db, rng, excluded_qids=None):
    excluded = set(excluded_qids or set())
    selected = []
    setter_count = Counter()

    for topic in TOPICS:
        rows = db.execute(
            "SELECT * FROM questions WHERE topic=? AND status='ACTIVE' ORDER BY difficulty",
            (topic,),
        ).fetchall()
        available = [r for r in rows if r["id"] not in excluded]
        if len(available) < 9:
            raise RuntimeError(f"Not enough active questions left in {topic}")

        n = len(available)
        chosen = []
        chosen_ids = set()
        for b in range(9):
            lo = (b * n) // 9
            hi = ((b + 1) * n) // 9
            candidates = list(available[lo:hi])
            rng.shuffle(candidates)
            question = next(
                (q for q in candidates if setter_count[q["setter"]] < 6 and q["id"] not in chosen_ids),
                None,
            )
            if question is None:
                fallback = list(available)
                rng.shuffle(fallback)
                question = next(
                    (q for q in fallback if setter_count[q["setter"]] < 6 and q["id"] not in chosen_ids),
                    None,
                )
            if question is None:
                raise RuntimeError("Setter limit (<=6) cannot be satisfied.")
            chosen.append(question)
            chosen_ids.add(question["id"])
            setter_count[question["setter"]] += 1

        selected.extend(chosen)

    rng.shuffle(selected)
    assert len(selected) == 90
    assert max(setter_count.values()) <= 6
    return selected


def generate_all_papers(release_time_iso=None):
    initialize()
    now_utc = datetime.now(timezone.utc)
    default_live = (now_utc - timedelta(minutes=2)).isoformat()
    default_pre = (now_utc + timedelta(minutes=15)).isoformat()
    default_exp = (now_utc - timedelta(hours=4)).isoformat()

    rng = random.Random(secrets.randbits(64))

    with DB_LOCK, connect() as db:
        q_count = db.execute("SELECT COUNT(*) FROM questions").fetchone()[0]
        if q_count != 3000:
            generate_question_bank()

        db.execute("DELETE FROM paper_questions")
        db.execute("DELETE FROM papers")
        db.execute("DELETE FROM approvals")
        db.execute("DELETE FROM global_quorum")
        db.execute("DELETE FROM audit_log")
        db.execute("DELETE FROM dispatch_log")

        paper_rows = []
        pq_rows = []
        for idx, centre in enumerate(CENTRES, start=1):
            paper_id = "PAPER-" + secrets.token_hex(5).upper()
            questions = generate_one_paper(db, rng)
            avg_d = round(sum(q["difficulty"] for q in questions) / len(questions), 3)
            qids_sorted = ",".join(sorted(q["id"] for q in questions))
            c_hash = "0x" + fast_hash(f"{paper_id}|{centre}|V1|{qids_sorted}")
            rtime = release_time_iso if release_time_iso else (
                default_pre if idx == 2 else (default_exp if idx == 3 else default_live)
            )
            paper_rows.append((
                paper_id,
                centre,
                get_centre_display_name(centre),
                is_centre_offline(centre),
                1,
                rtime,
                "LOCKED",
                avg_d,
                c_hash,
                "",
            ))
            for q in questions:
                pq_rows.append((paper_id, q["id"]))

        db.executemany("INSERT INTO papers VALUES(?,?,?,?,?,?,?,?,?,?)", paper_rows)
        db.executemany("INSERT INTO paper_questions VALUES(?,?)", pq_rows)

    return len(paper_rows)


def ensure_bootstrapped():
    initialize()
    with DB_LOCK, connect() as db:
        q_count = db.execute("SELECT COUNT(*) FROM questions").fetchone()[0]
        p_count = db.execute("SELECT COUNT(*) FROM papers").fetchone()[0]
    if q_count != 3000:
        generate_question_bank()
    if p_count == 0:
        generate_all_papers()


# ==============================================================================
# 3. SECURITY SYSTEM: IST SHA-256 AUTH, 3-MEMBER GATE, PORTAL MONITOR & 3h SLOT
# ==============================================================================
def hash_password(password: str) -> str:
    return hashlib.sha256(password.encode("utf-8")).hexdigest()


def current_time_str(now=None) -> str:
    now_ist = (now.astimezone(IST) if (now and now.tzinfo) else (now.replace(tzinfo=IST) if now else datetime.now(IST)))
    return now_ist.strftime("%I%M").lstrip("0")


def get_current_time_variants(now=None):
    now_ist = (now.astimezone(IST) if (now and now.tzinfo) else (now.replace(tzinfo=IST) if now else datetime.now(IST)))
    variants = [current_time_str(now_ist)]
    for delta in (0, -1, 1):
        t = now_ist + timedelta(minutes=delta)
        h24 = t.strftime("%H")
        h12 = t.strftime("%I")
        h12_raw = str(int(h12))
        m = t.strftime("%M")
        for cand in (
            f"{h12_raw}{m}", f"{h12_raw}:{m}",
            f"{h12}{m}", f"{h12}:{m}",
            f"{h24}{m}", f"{h24}:{m}",
        ):
            if cand not in variants:
                variants.append(cand)
    return variants


def validate_trustee_password(name: str, password: str, now=None) -> bool:
    matched = ALLOWED_TEAM_LOWER.get((name or "").strip().lower())
    if not matched:
        return False
    clean_pw = (password or "").strip().replace(" ", "")
    pw_hash_exact = hash_password(clean_pw)
    pw_hash_lower = hash_password(clean_pw.lower())
    for suffix in get_current_time_variants(now):
        if secrets.compare_digest(pw_hash_exact, hash_password(f"{matched}{suffix}")) or \
           secrets.compare_digest(pw_hash_lower, hash_password(f"{matched.lower()}{suffix}")):
            return True
    return False


def verify_centre_member_gate(center_name: str, pw1: str, pw2: str, pw3: str) -> dict:
    clean_center = (center_name or "").strip().upper()
    if not clean_center:
        return {"ok": False, "error": "Enter a valid examination centre name."}
    entered = [(pw1 or "").strip(), (pw2 or "").strip(), (pw3 or "").strip()]
    if any(not p for p in entered):
        return {"ok": False, "error": "All 3 member passwords are required."}
    hashed = [hash_password(p) for p in entered]
    if len(set(hashed)) < 3:
        return {"ok": False, "error": "Access Denied: 3 distinct member passwords are required (duplicates detected)."}
    if all(h in MEMBER_PASSWORD_HASHES for h in hashed):
        PORTAL_MONITOR_CONFIG["unlocked_center"] = clean_center
        return {
            "ok": True,
            "centerName": clean_center,
            "message": f"WELCOME TO {clean_center} LOGIN PORTAL — 3/3 Member Passwords Verified!",
        }
    return {"ok": False, "error": "Access Denied: One or more member passwords are incorrect."}


def check_portal_monitor(ping_network: bool = True) -> dict:
    now_ist = datetime.now(IST)
    start_dt = PORTAL_MONITOR_CONFIG["start_ist"]
    close_dt = start_dt + timedelta(hours=PORTAL_MONITOR_CONFIG["duration_hours"])
    now_str = now_ist.strftime("%Y-%m-%d %H:%M:%S IST")
    start_str = start_dt.strftime("%Y-%m-%d %H:%M:%S IST")
    close_str = close_dt.strftime("%Y-%m-%d %H:%M:%S IST")
    url = PORTAL_MONITOR_CONFIG["url"]

    if now_ist < start_dt:
        state = "NOT_OPEN_YET"
        status_text = f"[{now_str}] Not open yet (opens at {start_str})"
        http_status = None
    elif now_ist > close_dt:
        state = "CLOSED"
        status_text = f"[{now_str}] Closed after {PORTAL_MONITOR_CONFIG['duration_hours']}-hour duration (ended at {close_str})"
        http_status = None
    else:
        state = "OPEN"
        http_status = None
        if ping_network:
            try:
                req = Request(url, headers={"User-Agent": PORTAL_MONITOR_CONFIG["user_agent"]})
                with urlopen(req, timeout=5) as response:
                    http_status = response.status
                    status_text = f"[{now_str}] Open | HTTP Status: {response.status}"
            except (HTTPError, URLError, OSError) as exc:
                status_text = f"[{now_str}] Open | Network Check Error: {exc}"
        else:
            status_text = f"[{now_str}] Open | Window Active (closes at {close_str})"

    return {
        "ok": True,
        "state": state,
        "nowIst": now_str,
        "istTimeCode": current_time_str(now_ist),
        "startIst": start_str,
        "startInput": start_dt.strftime("%Y-%m-%dT%H:%M"),
        "closeIst": close_str,
        "url": url,
        "httpStatus": http_status,
        "statusLine": status_text,
        "unlockedCenter": PORTAL_MONITOR_CONFIG["unlocked_center"],
    }


def validate_student_password(name: str, password: str) -> bool:
    clean_name = (name or "").strip()
    if not clean_name:
        return False
    return bool(re.match(rf"^{re.escape(clean_name)}\d+$", (password or "").strip(), re.IGNORECASE))


def get_window_state(release_time_iso: str) -> dict:
    now_utc = datetime.now(timezone.utc)
    start_dt = datetime.fromisoformat(release_time_iso.replace("Z", "+00:00"))
    if start_dt.tzinfo is None:
        start_dt = start_dt.replace(tzinfo=timezone.utc)
    end_dt = start_dt + timedelta(hours=3)
    start_local = start_dt.astimezone(IST)
    end_local = end_dt.astimezone(IST)

    if now_utc < start_dt:
        state = "PRE"
        rem_ms = int((start_dt - now_utc).total_seconds() * 1000)
    elif now_utc <= end_dt:
        state = "ACTIVE"
        rem_ms = int((end_dt - now_utc).total_seconds() * 1000)
    else:
        state = "EXPIRED"
        rem_ms = 0

    return {
        "state": state,
        "remainingMs": max(0, rem_ms),
        "startLabel": start_local.strftime("%I:%M %p IST"),
        "endLabel": end_local.strftime("%I:%M %p IST"),
        "releaseTimeUtc": start_dt.isoformat(),
    }


def get_active_paper_for_centre(db, centre: str):
    return db.execute(
        "SELECT * FROM papers WHERE centre=? ORDER BY version DESC LIMIT 1",
        (centre,),
    ).fetchone()


def build_offline_payload(paper_row, quorum_count: int) -> dict:
    ts = int(datetime.now(timezone.utc).timestamp())
    c_hash = paper_row["commit_hash"] or "0x00000000"
    sig = fast_hash(f"{c_hash}|Q{quorum_count}/{len(TRUSTEES)}|{ts}")
    payload = f"GP|{paper_row['centre']}|{paper_row['paper_id']}|V{paper_row['version']}|T:{ts}|H:{c_hash[2:10]}|S:{sig}"
    byte_len = len(payload.encode("utf-8"))
    assert byte_len <= 200, f"Offline payload exceeded 200 bytes ({byte_len})"
    quorum_met = quorum_count >= QUORUM_REQUIRED
    return {
        "payload": payload if quorum_met else "Requires 3-of-4 Trustee Approval",
        "payloadBytes": byte_len,
        "quorumMet": quorum_met,
        "qrSvg": build_svg_qr(payload, locked=not quorum_met),
    }


# ==============================================================================
# 4. ADMIN ASSIGN & SEND PAPERS + AUTHORIZED TXT EXPORT
# ==============================================================================
def export_centre_paper_txt(centre: str):
    with DB_LOCK, connect() as db:
        paper = get_active_paper_for_centre(db, centre)
        if not paper:
            return {"ok": False, "error": "Paper not found for centre."}
        approvals = db.execute("SELECT COUNT(*) FROM global_quorum").fetchone()[0]
        if approvals < QUORUM_REQUIRED:
            return {"ok": False, "error": f"Waiting for {QUORUM_REQUIRED} of {len(TRUSTEES)} trustee approvals!"}
        win = get_window_state(paper["release_time"])
        if win["state"] == "PRE":
            return {"ok": False, "error": "Paper cannot be released before scheduled allotted time!"}
        if win["state"] == "EXPIRED":
            return {"ok": False, "error": "3-hour examination window has expired!"}

        questions = db.execute(
            """
            SELECT q.id, q.topic, q.question, q.a, q.b, q.c, q.d
            FROM questions q
            JOIN paper_questions p ON q.id = p.question_id
            WHERE p.paper_id = ?
            """,
            (paper["paper_id"],),
        ).fetchall()
        db.execute("UPDATE papers SET status='SENT_TO_CENTRE' WHERE paper_id=?", (paper["paper_id"],))

    os.makedirs(OUTPUT, exist_ok=True)
    filename = os.path.join(OUTPUT, f"{centre}_{paper['paper_id']}.txt")
    lines = [
        "AUTHORIZED EXAMINATION PAPER — EXAM CONTROL PANEL",
        f"CENTRE: {centre} ({paper['centre_name']})",
        f"PAPER ID: {paper['paper_id']} (Version {paper['version']})",
        f"EQUAL DIFFICULTY AVG: {paper['avg_difficulty']:.3f} | HASH: {paper['commit_hash']}",
        "=" * 60,
    ]
    for index, q in enumerate(questions, 1):
        lines.append(f"\n{index}. [{q['id']}] {q['question']}")
        lines.append(f"A. {q['a']}")
        lines.append(f"B. {q['b']}")
        lines.append(f"C. {q['c']}")
        lines.append(f"D. {q['d']}")

    content = "\n".join(lines) + "\n"
    with open(filename, "w", encoding="utf-8") as f:
        f.write(content)

    return {"ok": True, "filename": filename, "paperId": paper["paper_id"], "content": content}


def assign_and_send_paper_to_centre(
    centre: str,
    sent_by: str = "Admin Trustee",
    generate_fresh: bool = False,
    slot_offset_minutes=None,
    action_type: str = "ASSIGN_AND_SEND",
):
    """
    Admin Portal Explicit Paper Assignment & Dispatch:
    - Enforces 3-of-4 Trustee Quorum before sending.
    - Optionally synthesizes a brand-new 0%-overlap equal-difficulty 90-Q paper (`generate_fresh=True`).
    - Assigns the paper to the target examination centre, updates its allotted 3-hour slot,
      marks status `SENT_TO_CENTRE`, builds the <=200B offline QR packet, and logs to `dispatch_log`.
    """
    rng = random.Random(secrets.randbits(64))
    with DB_LOCK, connect() as db:
        q_count = db.execute("SELECT COUNT(*) FROM global_quorum").fetchone()[0]
        if q_count < QUORUM_REQUIRED:
            return {
                "ok": False,
                "error": f"SEND BLOCKED: Requires at least {QUORUM_REQUIRED}/4 Trustee approvals (currently {q_count}/4). Authorize trustees first.",
            }

        curr = get_active_paper_for_centre(db, centre)
        if not curr:
            return {"ok": False, "error": f"Centre {centre} not found."}

        if generate_fresh:
            old_qids = [
                r["question_id"]
                for r in db.execute(
                    "SELECT question_id FROM paper_questions WHERE paper_id=?",
                    (curr["paper_id"],),
                ).fetchall()
            ]
            db.execute("UPDATE papers SET status='SUPERSEDED' WHERE paper_id=?", (curr["paper_id"],))
            new_questions = generate_one_paper(db, rng, excluded_qids=set(old_qids))
            new_version = curr["version"] + 1
            new_paper_id = f"PAPER-{secrets.token_hex(4).upper()}-V{new_version}"
            avg_d = round(sum(q["difficulty"] for q in new_questions) / len(new_questions), 3)
            qids_sorted = ",".join(sorted(q["id"] for q in new_questions))
            c_hash = "0x" + fast_hash(f"{new_paper_id}|{centre}|V{new_version}|{qids_sorted}")

            if slot_offset_minutes is not None:
                rel_dt = datetime.now(timezone.utc) + timedelta(minutes=int(slot_offset_minutes))
                rel_iso = rel_dt.isoformat()
            else:
                rel_iso = curr["release_time"]

            win_tmp = get_window_state(rel_iso)
            note = (
                f"ADMIN ASSIGNED & SENT NEW PAPER: {new_paper_id} (V{new_version}, 0% overlap, Avg Diff {avg_d:.3f}) "
                f"dispatched by {sent_by}. Allotted 3-hour slot: {win_tmp['startLabel']} – {win_tmp['endLabel']}."
            )
            db.execute(
                "INSERT INTO papers VALUES(?,?,?,?,?,?,?,?,?,?)",
                (
                    new_paper_id,
                    centre,
                    curr["centre_name"],
                    curr["offline"],
                    new_version,
                    rel_iso,
                    "SENT_TO_CENTRE",
                    avg_d,
                    c_hash,
                    note,
                ),
            )
            db.executemany(
                "INSERT INTO paper_questions VALUES(?,?)",
                [(new_paper_id, q["id"]) for q in new_questions],
            )
            for tr in db.execute("SELECT trustee, approved_at FROM global_quorum").fetchall():
                db.execute(
                    "INSERT OR IGNORE INTO approvals VALUES(?,?,?)",
                    (new_paper_id, tr["trustee"], tr["approved_at"]),
                )
            paper = db.execute("SELECT * FROM papers WHERE paper_id=?", (new_paper_id,)).fetchone()
            overlap = len(set(old_qids).intersection(q["id"] for q in new_questions))
        else:
            if slot_offset_minutes is not None:
                rel_iso = (datetime.now(timezone.utc) + timedelta(minutes=int(slot_offset_minutes))).isoformat()
                db.execute(
                    "UPDATE papers SET status='SENT_TO_CENTRE', release_time=? WHERE paper_id=?",
                    (rel_iso, curr["paper_id"]),
                )
            else:
                db.execute(
                    "UPDATE papers SET status='SENT_TO_CENTRE' WHERE paper_id=?",
                    (curr["paper_id"],),
                )
            paper = db.execute("SELECT * FROM papers WHERE paper_id=?", (curr["paper_id"],)).fetchone()
            overlap = 0

        pl = build_offline_payload(paper, q_count)
        channel = "OFFLINE_QR_200B" if paper["offline"] else "ONLINE_ENCRYPTED"
        ts_label = datetime.now(IST).strftime("%I:%M:%S %p IST")
        db.execute(
            """
            INSERT INTO dispatch_log(timestamp, centre, centre_name, paper_id, version, channel, action_type, sent_by, payload_bytes)
            VALUES(?,?,?,?,?,?,?,?,?)
            """,
            (
                ts_label,
                paper["centre"],
                paper["centre_name"],
                paper["paper_id"],
                paper["version"],
                channel,
                action_type,
                sent_by,
                pl["payloadBytes"],
            ),
        )
        win = get_window_state(paper["release_time"])

    return {
        "ok": True,
        "centre": paper["centre"],
        "centreName": paper["centre_name"],
        "paperId": paper["paper_id"],
        "version": paper["version"],
        "avgDifficulty": paper["avg_difficulty"],
        "overlap": overlap,
        "channel": channel,
        "status": paper["status"],
        "slotLabel": f"{win['startLabel']} – {win['endLabel']}",
        "payload": pl["payload"],
        "payloadBytes": pl["payloadBytes"],
        "qrSvg": pl["qrSvg"],
        "message": f"Paper {paper['paper_id']} (V{paper['version']}) assigned & sent to {paper['centre_name']} via {channel}!",
    }


def bulk_dispatch_all_centres(sent_by: str = "Trustee Quorum"):
    with DB_LOCK, connect() as db:
        cnt = db.execute("SELECT COUNT(*) FROM global_quorum").fetchone()[0]
        if cnt < QUORUM_REQUIRED:
            return {"ok": False, "error": f"Requires at least {QUORUM_REQUIRED} of {len(TRUSTEES)} Trustee approvals!"}
        db.execute("UPDATE papers SET status='SENT_TO_CENTRE' WHERE status IN ('LOCKED','DISPATCHED','REISSUED_PENDING_SEND')")
        ts_label = datetime.now(IST).strftime("%I:%M:%S %p IST")
        db.execute(
            """
            INSERT INTO dispatch_log(timestamp, centre, centre_name, paper_id, version, channel, action_type, sent_by, payload_bytes)
            VALUES(?,?,?,?,?,?,?,?,?)
            """,
            (ts_label, "ALL-500", "All 500 Examination Centres (400 Online + 100 Offline)", "BULK-500-SETS", 1, "HYBRID_ONLINE+QR", "BULK_DISPATCH_500", sent_by, 77),
        )
    return {"ok": True, "message": "All 500 Examination Centre papers officially assigned & sent (Time-Locked to Allotted Slots)!"}


# ==============================================================================
# 5. FORENSIC LEAK DETECTION (SequenceMatcher >= 0.72 + QIDs) & COUNTER-LEAK
# ==============================================================================
def detect_leaked_text(leaked_text: str):
    raw = (leaked_text or "").strip()
    if not raw:
        return {"ok": False, "error": "Paste leaked text or upload a leaked .txt file."}

    with DB_LOCK, connect() as db:
        all_questions = db.execute("SELECT id, question FROM questions").fetchall()
        q_lookup = {r["id"]: r["question"] for r in all_questions}

        explicit_ids = {
            m.upper() for m in re.findall(r"\bQ\d{4}\b", raw, re.IGNORECASE)
            if m.upper() in q_lookup
        }

        leaked_lines = [normalize(line) for line in raw.splitlines() if len(line.strip()) > 15]
        matches = set(explicit_ids)

        if leaked_lines and len(matches) < len(leaked_lines):
            cleaned_lines = [re.sub(r"^\d+\s+", "", ln) for ln in leaked_lines]
            norm_bank = [(qid, normalize(qtext)) for qid, qtext in q_lookup.items()]
            for leaked in cleaned_lines:
                best_qid = None
                best_sim = 0.0
                for qid, original in norm_bank:
                    if difflib.SequenceMatcher(None, original, leaked).quick_ratio() < 0.70:
                        continue
                    similarity = difflib.SequenceMatcher(None, original, leaked).ratio()
                    if similarity > best_sim:
                        best_sim = similarity
                        best_qid = qid
                if best_qid and best_sim >= 0.72:
                    matches.add(best_qid)

        if not matches:
            return {
                "ok": True,
                "isHoax": True,
                "matchedCount": 0,
                "matchedQids": [],
                "candidates": [],
                "warning": "No matching questions found in ghost_paper.db. Likely fabricated hoax — hold re-issue.",
            }

        placeholders = ",".join("?" for _ in matches)
        rows = db.execute(
            f"""
            SELECT p.paper_id, p.centre, p.centre_name, p.offline, p.version,
                   COUNT(pq.question_id) AS score
            FROM papers p
            JOIN paper_questions pq ON p.paper_id = pq.paper_id
            WHERE p.status != 'COMPROMISED'
              AND pq.question_id IN ({placeholders})
            GROUP BY p.paper_id
            ORDER BY score DESC, p.centre ASC
            LIMIT 10
            """,
            tuple(matches),
        ).fetchall()

    candidates = [
        {
            "paperId": r["paper_id"],
            "centre": r["centre"],
            "centreName": r["centre_name"],
            "offline": bool(r["offline"]),
            "version": r["version"],
            "score": r["score"],
            "coveragePct": round((r["score"] / len(matches)) * 100.0, 1),
        }
        for r in rows
    ]

    is_collusion = (
        len(candidates) >= 2
        and candidates[0]["coveragePct"] < 85.0
        and candidates[1]["score"] >= max(2, int(candidates[0]["score"] * 0.5))
    )

    top_score = candidates[0]["score"] if candidates else 0
    second_score = candidates[1]["score"] if len(candidates) > 1 else 0
    if is_collusion:
        confidence = min(96.5, round(60.0 + ((top_score + second_score) / len(matches)) * 30.0, 1))
        uncertainty = "±6.4% (Multi-Centre Collusion)"
    else:
        margin = top_score - second_score
        confidence = min(99.4, round(70.0 + (top_score / len(matches)) * 22.0 + margin * 2.0, 1))
        uncertainty = "±0.8% (Low)" if confidence >= 90 else "±4.5% (Moderate)"

    return {
        "ok": True,
        "isHoax": False,
        "isCollusion": is_collusion,
        "matchedCount": len(matches),
        "matchedQids": sorted(list(matches)),
        "confidence": confidence,
        "uncertainty": uncertainty,
        "candidates": candidates,
        "warning": "WARNING: Evidence-based candidate origins ranked by statistical overlap against all 500 centres.",
    }


def quarantine_reissue_and_reschedule(
    centre: str,
    leaked_qids=None,
    delay_minutes: int = 2,
    sent_by: str = "Admin Security Command",
    send_immediately: bool = True,
):
    """
    Full Counter-Leak Action:
      1. Quarantines leaked questions in SQLite `questions`
      2. Marks old paper `COMPROMISED`
      3. Generates a brand-new 0%-overlap equal-difficulty 90-Q paper (`V+1`)
      4. Assigns it directly to the leaked centre & reschedules its 3-hour slot
      5. If `send_immediately=True` and 3-of-4 quorum is met (or marks `SENT_TO_CENTRE`),
         logs both `audit_log` and `dispatch_log` so Student Portal receives it immediately.
    """
    rng = random.Random(secrets.randbits(64))
    with DB_LOCK, connect() as db:
        old_paper = get_active_paper_for_centre(db, centre)
        if not old_paper:
            return {"ok": False, "error": f"No paper found for {centre}."}

        old_qids = [
            r["question_id"]
            for r in db.execute(
                "SELECT question_id FROM paper_questions WHERE paper_id=?",
                (old_paper["paper_id"],),
            ).fetchall()
        ]

        to_quarantine = list(leaked_qids) if leaked_qids else old_qids[:8]
        db.executemany(
            "UPDATE questions SET status='QUARANTINED' WHERE id=?",
            [(qid,) for qid in to_quarantine],
        )
        db.execute("UPDATE papers SET status='COMPROMISED' WHERE paper_id=?", (old_paper["paper_id"],))

        new_questions = generate_one_paper(db, rng, excluded_qids=set(old_qids))
        new_version = old_paper["version"] + 1
        new_paper_id = f"PAPER-{secrets.token_hex(4).upper()}-V{new_version}"
        avg_d = round(sum(q["difficulty"] for q in new_questions) / len(new_questions), 3)
        qids_sorted = ",".join(sorted(q["id"] for q in new_questions))
        c_hash = "0x" + fast_hash(f"{new_paper_id}|{centre}|V{new_version}|{qids_sorted}")

        new_start = datetime.now(timezone.utc) + timedelta(minutes=delay_minutes)
        new_start_iso = new_start.isoformat()
        local_start = new_start.astimezone(IST).strftime("%I:%M %p IST")
        local_end = (new_start + timedelta(hours=3)).astimezone(IST).strftime("%I:%M %p IST")

        quorum_count = db.execute("SELECT COUNT(*) FROM global_quorum").fetchone()[0]
        dispatched_now = send_immediately and (quorum_count >= QUORUM_REQUIRED)
        new_status = "SENT_TO_CENTRE" if dispatched_now else "ASSIGNED_PENDING_SEND"

        note = (
            f"COUNTER-LEAK REPLACEMENT ASSIGNED: Old paper ({old_paper['paper_id']}) invalidated and {len(to_quarantine)} items quarantined. "
            f"Brand-new equal-difficulty paper ({new_paper_id}, 0% overlap, Avg Diff {avg_d:.3f}) assigned to {old_paper['centre_name']}. "
            f"Rescheduled 3-hour slot: {local_start} – {local_end}."
        )

        db.execute(
            "INSERT INTO papers VALUES(?,?,?,?,?,?,?,?,?,?)",
            (
                new_paper_id,
                centre,
                old_paper["centre_name"],
                old_paper["offline"],
                new_version,
                new_start_iso,
                new_status,
                avg_d,
                c_hash,
                note,
            ),
        )
        db.executemany(
            "INSERT INTO paper_questions VALUES(?,?)",
            [(new_paper_id, q["id"]) for q in new_questions],
        )

        for tr in db.execute("SELECT trustee, approved_at FROM global_quorum").fetchall():
            db.execute(
                "INSERT OR IGNORE INTO approvals VALUES(?,?,?)",
                (new_paper_id, tr["trustee"], tr["approved_at"]),
            )

        new_paper_row = db.execute("SELECT * FROM papers WHERE paper_id=?", (new_paper_id,)).fetchone()
        payload_info = build_offline_payload(new_paper_row, quorum_count)
        overlap = len(set(old_qids).intersection(q["id"] for q in new_questions))
        now_label = datetime.now(IST).strftime("%I:%M:%S %p IST")

        db.execute(
            """
            INSERT INTO audit_log(timestamp, centre, centre_name, old_paper_id, new_paper_id,
                                  quarantined_count, new_release_time, payload_bytes)
            VALUES(?,?,?,?,?,?,?,?)
            """,
            (
                now_label,
                centre,
                old_paper["centre_name"],
                old_paper["paper_id"],
                new_paper_id,
                len(to_quarantine),
                f"{local_start} (3h)",
                payload_info["payloadBytes"],
            ),
        )

        channel = "OFFLINE_QR_200B" if old_paper["offline"] else "ONLINE_ENCRYPTED"
        if dispatched_now:
            db.execute(
                """
                INSERT INTO dispatch_log(timestamp, centre, centre_name, paper_id, version, channel, action_type, sent_by, payload_bytes)
                VALUES(?,?,?,?,?,?,?,?,?)
                """,
                (
                    now_label,
                    centre,
                    old_paper["centre_name"],
                    new_paper_id,
                    new_version,
                    channel,
                    "COUNTER_LEAK_REISSUE_SEND",
                    sent_by,
                    payload_info["payloadBytes"],
                ),
            )

    return {
        "ok": True,
        "centre": centre,
        "centreName": old_paper["centre_name"],
        "oldPaperId": old_paper["paper_id"],
        "newPaperId": new_paper_id,
        "version": new_version,
        "status": new_status,
        "sentNow": dispatched_now,
        "quorumCount": quorum_count,
        "avgDifficulty": avg_d,
        "overlap": overlap,
        "quarantinedCount": len(to_quarantine),
        "newSlotLabel": f"{local_start} – {local_end}",
        "payload": payload_info["payload"],
        "payloadBytes": payload_info["payloadBytes"],
        "qrSvg": payload_info["qrSvg"],
    }


def get_demo_leak_text(scenario: str) -> dict:
    with DB_LOCK, connect() as db:
        if scenario == "partial":
            p = get_active_paper_for_centre(db, "CENTRE-001")
            qs = db.execute(
                "SELECT q.id, q.question FROM questions q JOIN paper_questions pq ON q.id=pq.question_id WHERE pq.paper_id=? LIMIT 8",
                (p["paper_id"],),
            ).fetchall()
            text = "\n".join(f"{i}. {r['question']}" for i, r in enumerate(qs, 1))
        elif scenario == "paraphrased":
            p = get_active_paper_for_centre(db, "CENTRE-005")
            qs = db.execute(
                "SELECT q.id, q.question FROM questions q JOIN paper_questions pq ON q.id=pq.question_id WHERE pq.paper_id=? LIMIT 8",
                (p["paper_id"],),
            ).fetchall()
            text = "\n".join(
                f"{i}. " + re.sub(r"\(Ref Q\d{4}\)", "(captured copy)", r["question"])
                for i, r in enumerate(qs, 1)
            )
        elif scenario == "collusion":
            p1 = get_active_paper_for_centre(db, "CENTRE-002")
            p2 = get_active_paper_for_centre(db, "CENTRE-003")
            q1 = db.execute(
                "SELECT q.id, q.question FROM questions q JOIN paper_questions pq ON q.id=pq.question_id WHERE pq.paper_id=? LIMIT 5",
                (p1["paper_id"],),
            ).fetchall()
            q2 = db.execute(
                "SELECT q.id, q.question FROM questions q JOIN paper_questions pq ON q.id=pq.question_id WHERE pq.paper_id=? LIMIT 5",
                (p2["paper_id"],),
            ).fetchall()
            text = "\n".join(f"{i}. {r['question']}" for i, r in enumerate(list(q1) + list(q2), 1))
        else:
            text = (
                "1. What is the fictional capital of Neptune in year 3099?\n"
                "2. Explain underwater volcano baking with imaginary banana trees.\n"
                "3. Calculate the color weight of musical rainbows in empty space."
            )
    return {"ok": True, "scenario": scenario, "text": text}


# ==============================================================================
# 5B. VISIBLE SANDBOX QUESTION-BY-QUESTION LEAK TRACER & AUTO-NEW-PAPER ENGINE
# ==============================================================================
def run_sandbox_leak_trace_and_reissue(
    source_centre: str = "RANDOM",
    num_questions: int = 10,
    mode: str = "exact",
    custom_text: str = None,
    auto_reissue: bool = True,
    sent_by: str = "Sandbox Auto-Responder",
) -> dict:
    sandbox_id = "SBX-" + secrets.token_hex(4).upper()
    sbx_path = os.path.join(SANDBOX_DIR, sandbox_id)
    os.makedirs(sbx_path, exist_ok=True)
    num_questions = max(1, min(90, int(num_questions or 10)))

    console_logs = [
        f"[{datetime.now(IST).strftime('%H:%M:%S IST')}] INIT isolated sandbox workspace -> {sbx_path}",
        "[SANDBOX] Loading read-only snapshot of 3,000 questions & 500 active centre papers from ghost_paper.db...",
    ]

    with DB_LOCK, connect() as db:
        q_rows = db.execute("SELECT id, topic, difficulty, question FROM questions").fetchall()
        latest_papers = db.execute(
            """
            SELECT p.paper_id, p.centre, p.centre_name, p.offline, p.version
            FROM papers p
            INNER JOIN (
                SELECT centre, MAX(version) AS mv FROM papers GROUP BY centre
            ) latest ON p.centre = latest.centre AND p.version = latest.mv
            WHERE p.status != 'COMPROMISED'
            ORDER BY p.centre ASC
            """
        ).fetchall()
        pq_rows = db.execute(
            """
            SELECT pq.paper_id, pq.question_id
            FROM paper_questions pq
            JOIN papers p ON pq.paper_id = p.paper_id
            INNER JOIN (
                SELECT centre, MAX(version) AS mv FROM papers GROUP BY centre
            ) latest ON p.centre = latest.centre AND p.version = latest.mv
            WHERE p.status != 'COMPROMISED'
            """
        ).fetchall()

    q_lookup = {r["id"]: r["question"] for r in q_rows}
    norm_bank = [(r["id"], normalize(r["question"])) for r in q_rows]

    paper_to_centre = {}
    centre_meta = {}
    for p in latest_papers:
        paper_to_centre[p["paper_id"]] = p["centre"]
        centre_meta[p["centre"]] = {
            "centre": p["centre"],
            "centreName": p["centre_name"],
            "paperId": p["paper_id"],
            "offline": bool(p["offline"]),
            "version": p["version"],
        }

    qid_to_centres = {}
    centre_to_qids = {}
    for row in pq_rows:
        cid = paper_to_centre.get(row["paper_id"])
        if not cid:
            continue
        qid = row["question_id"]
        qid_to_centres.setdefault(qid, set()).add(cid)
        centre_to_qids.setdefault(cid, []).append(qid)

    simulated_ground_truth = None
    blind_mode = False
    leaked_questions = []

    if custom_text and custom_text.strip():
        leaked_questions = [ln.strip() for ln in custom_text.strip().splitlines() if len(ln.strip()) > 4]
        console_logs.append(f"[SANDBOX] Staged {len(leaked_questions)} custom leaked lines into leaked_input.json")
    else:
        available_centres = sorted(centre_meta.keys())
        if not available_centres:
            return {"ok": False, "error": "No active examination centre papers available."}
        if not source_centre or source_centre.upper() == "RANDOM":
            blind_mode = True
            chosen_centre = random.Random(secrets.randbits(64)).choice(available_centres)
            console_logs.append(f"[SANDBOX] Blind mode ON -> Hidden leaked centre staged ({num_questions} Qs, mode={mode})")
        else:
            chosen_centre = source_centre.strip().upper()
            if chosen_centre not in centre_meta:
                return {"ok": False, "error": f"Unknown examination centre: {chosen_centre}"}
            console_logs.append(f"[SANDBOX] Staged {num_questions} leaked questions from {chosen_centre} (mode={mode})")

        simulated_ground_truth = chosen_centre
        sample_qids = list(centre_to_qids.get(chosen_centre, []))[:num_questions]
        for idx, qid in enumerate(sample_qids, 1):
            orig = q_lookup[qid]
            txt = re.sub(r"\(Ref Q\d{4}\)", "(sandbox photo leak)", orig) if mode == "paraphrased" else orig
            leaked_questions.append(f"{idx}. {txt}")

    if not leaked_questions:
        return {"ok": False, "error": "No leaked questions provided to iterate in sandbox."}

    with open(os.path.join(sbx_path, "leaked_input.json"), "w", encoding="utf-8") as f:
        json.dump(
            {"sandboxId": sandbox_id, "mode": mode, "blindMode": blind_mode, "leakedQuestions": leaked_questions},
            f,
            indent=2,
        )

    cumulative_hits = Counter()
    exact_intersection = set(centre_meta.keys())
    matched_qids = []
    matched_qid_set = set()
    iteration_steps = []
    isolated_at_step = None

    for step, raw_q in enumerate(leaked_questions, start=1):
        m_id = re.search(r"\bQ\d{4}\b", raw_q, re.IGNORECASE)
        matched_qid = None
        match_method = "UNMATCHED"
        similarity = 0.0

        if m_id and m_id.group(0).upper() in q_lookup:
            matched_qid = m_id.group(0).upper()
            match_method = "EXACT_QID"
            similarity = 1.0
        else:
            cleaned = re.sub(r"^\d+\s+", "", normalize(raw_q))
            if len(cleaned) >= 10:
                best_qid = None
                best_sim = 0.0
                for qid, norm_orig in norm_bank:
                    if difflib.SequenceMatcher(None, norm_orig, cleaned).quick_ratio() < 0.70:
                        continue
                    sim = difflib.SequenceMatcher(None, norm_orig, cleaned).ratio()
                    if sim > best_sim:
                        best_sim = sim
                        best_qid = qid
                if best_qid and best_sim >= 0.72:
                    matched_qid = best_qid
                    match_method = "SEQUENCE_MATCHER"
                    similarity = round(best_sim, 3)

        hit_centres = set()
        if matched_qid:
            if matched_qid not in matched_qid_set:
                matched_qid_set.add(matched_qid)
                matched_qids.append(matched_qid)
            hit_centres = qid_to_centres.get(matched_qid, set())
            for cid in hit_centres:
                cumulative_hits[cid] += 1
            if hit_centres:
                next_inter = exact_intersection.intersection(hit_centres)
                if next_inter:
                    exact_intersection = next_inter
                if isolated_at_step is None and len(exact_intersection) == 1:
                    isolated_at_step = step

        top_centre, top_hits = (cumulative_hits.most_common(1)[0] if cumulative_hits else (None, 0))
        step_status = "UNMATCHED" if not matched_qid else ("ISOLATED_EXACT" if len(exact_intersection) == 1 else "NARROWING")

        console_logs.append(
            f"  [ITER Q#{step:02d}] {matched_qid or 'NO_MATCH'} ({match_method}, sim={similarity}) "
            f"-> {len(hit_centres)}/500 centres | Narrowed: {len(exact_intersection) if matched_qids else 500} "
            f"| Lead: {top_centre or 'NONE'} [{step_status}]"
        )

        iteration_steps.append({
            "step": step,
            "leakedSnippet": raw_q[:110] + ("..." if len(raw_q) > 110 else ""),
            "matchedQid": matched_qid or "NO_MATCH",
            "matchMethod": match_method,
            "similarity": similarity,
            "centresWithQuestion": len(hit_centres),
            "remainingExactCentres": len(exact_intersection) if matched_qids else len(centre_meta),
            "topSuspectCentre": top_centre or "—",
            "topSuspectName": centre_meta[top_centre]["centreName"] if top_centre else "None",
            "topSuspectHits": top_hits,
            "status": step_status,
        })

    if not matched_qids or not cumulative_hits:
        console_logs.append("[VERDICT] 0 bank matches -> FABRICATED HOAX. No centre paper replaced.")
        report = {
            "ok": True,
            "sandboxId": sandbox_id,
            "sandboxPath": sbx_path,
            "isHoax": True,
            "totalIterated": len(leaked_questions),
            "matchedCount": 0,
            "iterationSteps": iteration_steps,
            "consoleLogs": console_logs,
            "message": "0 questions matched in ghost_paper.db. Fabricated hoax detected — no centre paper regenerated.",
        }
        with open(os.path.join(sbx_path, "sandbox_report.json"), "w", encoding="utf-8") as f:
            json.dump(report, f, indent=2)
        return report

    ranked = cumulative_hits.most_common(5)
    top_cid, top_score = ranked[0]
    second_score = ranked[1][1] if len(ranked) > 1 else 0
    margin = top_score - second_score
    confidence = min(99.6, round(72.0 + (top_score / len(matched_qids)) * 22.0 + margin * 2.0, 1))
    traced_info = centre_meta[top_cid]

    console_logs.append(
        f"[VERDICT] LEAKED CENTRE PINPOINTED -> {traced_info['centreName']} ({top_cid}) | "
        f"Old Paper: {traced_info['paperId']} | Confidence: {confidence}%"
    )

    reissue_result = None
    if auto_reissue:
        reissue_result = quarantine_reissue_and_reschedule(
            top_cid,
            leaked_qids=matched_qids,
            delay_minutes=2,
            sent_by=sent_by,
            send_immediately=True,
        )
        console_logs.append(
            f"[COUNTER-LEAK] Quarantined {reissue_result['quarantinedCount']} Qs -> Assigned NEW Paper "
            f"{reissue_result['newPaperId']} (V{reissue_result['version']}, Overlap={reissue_result['overlap']}%, "
            f"Status={reissue_result['status']}) to {top_cid}!"
        )

    report = {
        "ok": True,
        "sandboxId": sandbox_id,
        "sandboxPath": sbx_path,
        "isHoax": False,
        "mode": mode,
        "blindMode": blind_mode,
        "simulatedGroundTruth": simulated_ground_truth,
        "groundTruthVerified": (simulated_ground_truth == top_cid) if simulated_ground_truth else None,
        "totalIterated": len(leaked_questions),
        "matchedCount": len(matched_qids),
        "matchedQids": matched_qids,
        "isolatedAtStep": isolated_at_step,
        "tracedCentre": top_cid,
        "tracedCentreName": traced_info["centreName"],
        "tracedOldPaperId": traced_info["paperId"],
        "tracedOffline": traced_info["offline"],
        "confidence": confidence,
        "topCandidates": [
            {
                "centre": cid,
                "centreName": centre_meta[cid]["centreName"],
                "paperId": centre_meta[cid]["paperId"],
                "offline": centre_meta[cid]["offline"],
                "hits": score,
                "coveragePct": round((score / len(matched_qids)) * 100.0, 1),
            }
            for cid, score in ranked
        ],
        "iterationSteps": iteration_steps,
        "consoleLogs": console_logs,
        "autoReissued": bool(reissue_result and reissue_result.get("ok")),
        "newPaperResult": reissue_result,
    }

    SANDBOX_HISTORY.insert(0, {
        "sandboxId": sandbox_id,
        "time": datetime.now(IST).strftime("%I:%M:%S %p IST"),
        "tracedCentre": top_cid,
        "tracedCentreName": traced_info["centreName"],
        "isolatedAtStep": isolated_at_step,
        "totalIterated": len(leaked_questions),
        "newPaperId": reissue_result["newPaperId"] if reissue_result else "Pending",
        "status": reissue_result["status"] if reissue_result else "TRACED_ONLY",
    })
    del SANDBOX_HISTORY[15:]

    with open(os.path.join(sbx_path, "sandbox_report.json"), "w", encoding="utf-8") as f:
        json.dump(report, f, indent=2)

    return report

# ==============================================================================
# 6. CLEAN WHITE & ROYAL BLUE FLOATING-CARD UI + ALL 500 CENTRES EXPLORER
# ==============================================================================
HTML_UI = r"""<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate">
<meta http-equiv="Pragma" content="no-cache">
<meta http-equiv="Expires" content="0">
<title>Exam Control Panel | 500 Centres &amp; Traceable Examination Ecosystem</title>
<style>
  :root {
    --canvas: #F3F7FD;
    --card: #FFFFFF;
    --blue: #0F4CFE;
    --blue-dark: #1D4ED8;
    --blue-hover: #0B3ED6;
    --blue-soft: #EEF4FF;
    --blue-tint: #F5F8FF;
    --blue-border: #D6E4FF;
    --text: #111827;
    --text-sec: #6B7280;
    --text-muted: #9CA3AF;
    --border: #EAEEF6;
    --green: #16C768;
    --green-dark: #059669;
    --green-soft: #ECFDF5;
    --amber: #D97706;
    --amber-soft: #FFFBEB;
    --red: #EF4444;
    --red-soft: #FEF2F2;
    --radius-lg: 18px;
    --radius-md: 12px;
    --radius-sm: 10px;
    --shadow-card: 0 10px 30px rgba(15, 38, 95, 0.045);
    --shadow-hover: 0 14px 36px rgba(15, 76, 254, 0.09);
    --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    --font-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    background: var(--canvas);
    color: var(--text);
    font-family: var(--font-sans);
    line-height: 1.5;
    min-height: 100vh;
    padding: 24px 20px 64px;
    -webkit-font-smoothing: antialiased;
  }

  /* Bold Vivid Blue Examination Centre Names Everywhere */
  .centre-name { color: var(--blue-dark) !important; font-weight: 700 !important; }
  .centre-name-lg { color: var(--blue-dark) !important; font-weight: 800 !important; }
  .mono { font-family: var(--font-mono); }

  .shell { max-width: 1240px; margin: 0 auto; display: flex; flex-direction: column; gap: 20px; }

  /* ================= FLOATING WHITE TOP NAVBAR (MATCHING REFERENCE) ================= */
  header.nav-card {
    background: var(--card);
    border-radius: var(--radius-lg);
    padding: 14px 24px;
    box-shadow: var(--shadow-card);
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    position: sticky;
    top: 14px;
    z-index: 50;
  }
  .brand-box {
    display: flex; align-items: center; gap: 11px; cursor: pointer;
    border: none; background: none; text-align: left;
  }
  .brand-emblem {
    width: 36px; height: 36px; border-radius: 11px;
    background: var(--blue-soft); color: var(--blue);
    display: grid; place-items: center; flex-shrink: 0;
  }
  .brand-title { font-size: 15px; font-weight: 800; color: var(--text); line-height: 1.15; }
  .brand-sub { font-size: 11px; color: var(--text-muted); font-weight: 600; }

  nav.top-links {
    display: flex; align-items: center; gap: 6px; flex-wrap: wrap;
    padding-left: 16px; border-left: 1px solid var(--border);
  }
  .nav-link {
    border: none; background: transparent; color: var(--text-sec);
    font-size: 13.5px; font-weight: 600; padding: 8px 13px; border-radius: 10px;
    cursor: pointer; transition: all 0.15s ease; display: inline-flex; align-items: center; gap: 6px;
  }
  .nav-link:hover { color: var(--blue); background: var(--blue-tint); }
  .nav-link.active { color: var(--blue); background: var(--blue-soft); font-weight: 700; }
  .nav-count {
    font-size: 10.5px; font-weight: 800; padding: 1px 7px; border-radius: 999px;
    background: var(--blue); color: #fff;
  }

  .nav-right { display: flex; align-items: center; gap: 14px; }
  .ist-chip {
    background: var(--blue-tint); color: var(--blue-dark); border: 1px solid var(--blue-border);
    padding: 6px 11px; border-radius: 999px; font-size: 11.5px; font-weight: 700;
    display: inline-flex; align-items: center; gap: 6px;
  }
  .live-dot { width: 7px; height: 7px; border-radius: 50%; background: var(--green); animation: pulse 1.6s infinite; }
  @keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.35; } }

  .bell-btn {
    position: relative; width: 36px; height: 36px; border-radius: 50%;
    border: none; background: var(--blue-tint); color: var(--text);
    cursor: pointer; display: grid; place-items: center;
  }
  .bell-btn:hover { background: var(--blue-soft); color: var(--blue); }
  .bell-dot {
    position: absolute; top: 4px; right: 4px; min-width: 15px; height: 15px;
    border-radius: 999px; background: var(--blue); color: #fff;
    font-size: 9.5px; font-weight: 800; display: grid; place-items: center; padding: 0 3px;
  }

  .profile-pill {
    display: inline-flex; align-items: center; gap: 10px;
    background: none; border: none; cursor: pointer; padding: 3px 6px; border-radius: 999px;
  }
  .profile-pill:hover { background: var(--blue-tint); }
  .avatar-wrap { position: relative; width: 36px; height: 36px; }
  .avatar-circle {
    width: 36px; height: 36px; border-radius: 50%;
    background: linear-gradient(135deg, #0F4CFE, #3B82F6); color: #fff;
    display: grid; place-items: center; font-size: 12.5px; font-weight: 800;
  }
  .avatar-online {
    position: absolute; bottom: 0; right: 0; width: 10px; height: 10px;
    border-radius: 50%; background: var(--green); border: 2px solid #fff;
  }
  .profile-name { font-size: 13.5px; font-weight: 700; color: var(--text); }

  /* ================= FLOATING CARDS & LAYOUTS ================= */
  .panel { display: none; animation: fadeIn 0.18s ease-out; }
  .panel.active { display: flex; flex-direction: column; gap: 20px; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }

  .card {
    background: var(--card);
    border-radius: var(--radius-lg);
    padding: 22px 24px;
    box-shadow: var(--shadow-card);
  }
  .card-compact { padding: 16px 22px; }
  .card-blue-solid {
    background: var(--blue);
    color: #FFFFFF;
    border-radius: var(--radius-lg);
    padding: 18px 20px;
    box-shadow: 0 12px 28px rgba(15, 76, 254, 0.25);
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }
  .white-pill-badge {
    background: #FFFFFF; color: var(--blue); font-weight: 800; font-size: 11.5px;
    padding: 5px 12px; border-radius: 999px; flex-shrink: 0;
  }

  /* Grids matching the exact airy composition of images.jpg */
  .overview-main-grid {
    display: grid;
    grid-template-columns: 1fr 330px;
    gap: 20px;
    align-items: start;
  }
  @media (max-width: 1020px) { .overview-main-grid { grid-template-columns: 1fr; } }

  .left-stack { display: flex; flex-direction: column; gap: 20px; }
  .right-stack { display: flex; flex-direction: column; gap: 20px; }

  .grid-2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 20px; }
  .grid-3 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 20px; }
  .grid-4 { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 16px; }
  .grid-12 { display: grid; grid-template-columns: repeat(12, minmax(0, 1fr)); gap: 20px; }
  .col-5 { grid-column: span 5; } .col-7 { grid-column: span 7; }
  .col-8 { grid-column: span 8; } .col-4 { grid-column: span 4; }
  @media (max-width: 960px) {
    .grid-3, .grid-4 { grid-template-columns: repeat(2, 1fr); }
    .col-4, .col-5, .col-7, .col-8 { grid-column: span 12; }
  }
  @media (max-width: 640px) { .grid-2, .grid-3, .grid-4 { grid-template-columns: 1fr; } }

  /* Horizontal Spotlight Bar & Centre Row Cards (Matching reference strip cards) */
  .strip-row {
    background: var(--card);
    border-radius: var(--radius-lg);
    padding: 16px 22px;
    box-shadow: var(--shadow-card);
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    transition: transform 0.14s ease, box-shadow 0.14s ease;
  }
  .strip-row:hover { transform: translateY(-1px); box-shadow: var(--shadow-hover); }

  .green-plus-circle {
    width: 24px; height: 24px; border-radius: 50%;
    background: var(--green); color: #fff;
    display: inline-grid; place-items: center; font-weight: 800; font-size: 14px; flex-shrink: 0;
  }

  /* Pill Tags (Royal Blue Active + Soft Ice Blue Tags like reference card) */
  .pill-row { display: flex; flex-wrap: wrap; gap: 8px; }
  .pill {
    display: inline-flex; align-items: center; gap: 5px;
    padding: 6px 13px; border-radius: 999px; font-size: 12px; font-weight: 600;
    border: none; cursor: default; white-space: nowrap;
  }
  .pill-solid-blue { background: var(--blue); color: #FFFFFF; }
  .pill-soft-blue { background: var(--blue-soft); color: var(--blue-dark); }
  .pill-soft-green { background: var(--green-soft); color: var(--green-dark); }
  .pill-soft-amber { background: var(--amber-soft); color: var(--amber); }
  .pill-soft-red { background: var(--red-soft); color: var(--red); }
  .pill-btn { cursor: pointer; transition: all 0.14s; }
  .pill-btn:hover { filter: brightness(0.95); }

  /* Milestones Progress Bars (Emerald Green like "Pros milestones") */
  .ms-row { margin-bottom: 14px; }
  .ms-head { display: flex; justify-content: space-between; font-size: 12.5px; margin-bottom: 6px; }
  .ms-label { color: var(--text-sec); font-weight: 500; }
  .ms-val { color: var(--text); font-weight: 700; }
  .ms-track { height: 5px; background: #EEF2F7; border-radius: 999px; overflow: hidden; }
  .ms-fill { height: 100%; background: var(--green); border-radius: 999px; transition: width 0.35s ease; }

  /* Buttons & Inputs */
  .btn {
    display: inline-flex; align-items: center; justify-content: center; gap: 7px;
    padding: 10px 18px; border-radius: 10px; font-size: 13px; font-weight: 700;
    cursor: pointer; border: none; transition: all 0.15s ease; white-space: nowrap;
  }
  .btn:disabled { opacity: 0.45; cursor: not-allowed; }
  .btn-primary { background: var(--blue); color: #FFFFFF; box-shadow: 0 4px 14px rgba(15, 76, 254, 0.22); }
  .btn-primary:hover:not(:disabled) { background: var(--blue-hover); }
  .btn-soft { background: var(--blue-soft); color: var(--blue); }
  .btn-soft:hover:not(:disabled) { background: #DFEAFE; }
  .btn-ghost { background: #F5F7FB; color: var(--text-sec); }
  .btn-ghost:hover:not(:disabled) { background: #E9EEF7; color: var(--text); }
  .btn-success { background: var(--green-dark); color: #fff; }
  .btn-success:hover:not(:disabled) { background: #047857; }
  .btn-danger { background: var(--red); color: #fff; }
  .btn-danger:hover:not(:disabled) { background: #DC2626; }
  .btn-sm { padding: 7px 13px; font-size: 12px; border-radius: 8px; }
  .w-full { width: 100%; }

  .label {
    display: block; font-size: 11px; font-weight: 700; text-transform: uppercase;
    letter-spacing: 0.05em; color: var(--text-muted); margin-bottom: 6px;
  }
  .input, .select, .textarea {
    width: 100%; padding: 10px 13px; border: 1.5px solid var(--border); border-radius: 11px;
    background: #F9FBFF; color: var(--text); font-size: 13px; font-family: inherit; outline: none;
    transition: border-color 0.15s, background 0.15s;
  }
  .input:focus, .select:focus, .textarea:focus {
    border-color: var(--blue); background: #FFFFFF; box-shadow: 0 0 0 3px rgba(15, 76, 254, 0.10);
  }

  /* Drag-and-Drop Document Box (Matching bottom-right reference card) */
  .dropzone {
    border: 2px dashed var(--blue-border);
    background: var(--blue-tint);
    border-radius: 14px;
    padding: 20px 16px;
    text-align: center;
    cursor: pointer;
    transition: all 0.16s ease;
  }
  .dropzone:hover, .dropzone.dragover { border-color: var(--blue); background: var(--blue-soft); }

  /* 500-Centre Compact Grid Matrix Mode */
  .centres-grid-500 {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(225px, 1fr));
    gap: 12px;
  }
  .centre-tile {
    background: #FFFFFF;
    border-radius: 14px;
    padding: 14px 15px;
    box-shadow: var(--shadow-card);
    border: 1.5px solid transparent;
    transition: all 0.15s ease;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 10px;
  }
  .centre-tile:hover { border-color: var(--blue-border); transform: translateY(-2px); box-shadow: var(--shadow-hover); }

  /* Live Sandbox Terminal */
  .sandbox-console {
    background: #0F172A; color: #E2E8F0; border-radius: 14px;
    padding: 14px 16px; font-family: var(--font-mono); font-size: 12px;
    line-height: 1.65; max-height: 240px; overflow-y: auto;
  }
  .c-ok { color: #34D399; } .c-warn { color: #FBBF24; }
  .c-info { color: #60A5FA; } .c-alert { color: #F87171; font-weight: 700; }

  /* Clean Tables */
  .table-wrap { overflow-x: auto; width: 100%; border: 1px solid var(--border); border-radius: 12px; }
  table { width: 100%; border-collapse: collapse; text-align: left; background: #fff; }
  th { background: #F8FAFF; border-bottom: 1px solid var(--border); padding: 10px 13px; font-size: 11px; font-weight: 700; text-transform: uppercase; color: var(--text-muted); white-space: nowrap; }
  td { border-bottom: 1px solid #F3F6FB; padding: 10px 13px; font-size: 13px; vertical-align: middle; }
  tbody tr:hover { background: #F8FAFF; }

  /* Student Exam UI */
  .q-palette { display: grid; grid-template-columns: repeat(9, minmax(0,1fr)); gap: 5px; }
  .q-dot { height: 30px; border-radius: 7px; border: 1px solid var(--border); background: #fff; font-size: 11px; font-weight: 700; cursor: pointer; color: var(--text-sec); }
  .q-dot.current { border: 2px solid var(--blue); background: var(--blue-soft); color: var(--blue); }
  .q-dot.answered { background: var(--green-dark); border-color: var(--green-dark); color: #fff; }
  .option-row { display: flex; align-items: center; gap: 10px; padding: 12px 14px; border: 1.5px solid var(--border); border-radius: 12px; cursor: pointer; background: #fff; }
  .option-row.selected { border-color: var(--blue); background: var(--blue-soft); }

  /* Modals & Toasts */
  .modal-backdrop { position: fixed; inset: 0; background: rgba(15, 23, 42, 0.45); backdrop-filter: blur(4px); z-index: 90; display: none; align-items: center; justify-content: center; padding: 20px; }
  .modal-backdrop.open { display: flex; }
  .modal-box { background: #fff; border-radius: 20px; width: 100%; max-width: 960px; max-height: 88vh; display: flex; flex-direction: column; overflow: hidden; box-shadow: 0 24px 60px rgba(15, 23, 42, 0.22); }
  .modal-header { padding: 18px 24px; background: var(--blue-tint); border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; }
  .modal-body { padding: 20px 24px; overflow-y: auto; flex: 1; }

  #toast-wrap { position: fixed; bottom: 22px; right: 22px; z-index: 99; display: flex; flex-direction: column; gap: 8px; }
  .toast { padding: 12px 18px; border-radius: 12px; font-size: 13px; font-weight: 700; color: #fff; box-shadow: 0 10px 26px rgba(15, 23, 42, 0.2); }

  .flex { display: flex; } .flex-wrap { flex-wrap: wrap; } .items-center { align-items: center; }
  .justify-between { justify-content: space-between; } .gap-2 { gap: 8px; } .gap-3 { gap: 12px; }
  .mt-1 { margin-top: 4px; } .mt-2 { margin-top: 8px; } .mt-3 { margin-top: 12px; } .mt-4 { margin-top: 16px; }
  .mb-2 { margin-bottom: 8px; } .mb-3 { margin-bottom: 12px; } .mb-4 { margin-bottom: 16px; }
  .text-xs { font-size: 12px; } .text-sm { font-size: 13px; } .text-muted { color: var(--text-muted); } .text-sec { color: var(--text-sec); }
  .font-bold { font-weight: 700; } .font-extrabold { font-weight: 800; }
</style>
</head>
<body>

<div id="toast-wrap"></div>

<div class="shell">

  <!-- ================= FLOATING WHITE TOP NAVBAR ================= -->
  <header class="nav-card">
    <div class="flex items-center gap-3 flex-wrap">
      <button class="brand-box" onclick="switchPanel('overview')">
        <div class="brand-emblem">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
            <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
            <path d="M9 12l2 2 4-4"/>
          </svg>
        </div>
        <div>
          <div class="brand-title" id="hdr-brand-title">Exam Control Panel</div>
          <div class="brand-sub" id="hdr-brand-sub">GHOST PAPER • 500 Centres</div>
        </div>
      </button>

      <nav class="top-links">
        <button class="nav-link active" id="nav-overview" onclick="switchPanel('overview')">Explore</button>
        <button class="nav-link" id="nav-centres" onclick="switchPanel('centres')">All 500 Centres <span class="nav-count" id="nav-500-badge">500</span></button>
        <button class="nav-link" id="nav-sandbox" onclick="switchPanel('sandbox')">Leak Sandbox</button>
        <button class="nav-link" id="nav-dispatch" onclick="switchPanel('dispatch')">Assign &amp; Send</button>
        <button class="nav-link" id="nav-security" onclick="switchPanel('security')">Security <span class="nav-count" id="nav-q-badge" style="background:#16C768;">0/4</span></button>
        <button class="nav-link" id="nav-student" onclick="switchPanel('student')">Student Portal</button>
      </nav>
    </div>

    <div class="nav-right">
      <div class="ist-chip" title="Live IST Clock for Trustee SHA-256 Auth">
        <span class="live-dot"></span>
        <span class="mono" id="hdr-live-clock">00:00:00</span>
      </div>

      <button class="bell-btn" title="Counter-Leak Alerts" onclick="switchPanel('sandbox')">
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
        <span class="bell-dot" id="hdr-leak-dot">0</span>
      </button>

      <button class="profile-pill" onclick="openAdminLoginModal()" title="Trustee Sign-In (Gagan, Aditya, Rizwan, Hemanth)">
        <div class="avatar-wrap">
          <div class="avatar-circle" id="hdr-avatar">AD</div>
          <span class="avatar-online"></span>
        </div>
        <span class="profile-name" id="hdr-admin-name">Aditya</span>
        <span style="font-size:11px; color:var(--text-muted);">&#9662;</span>
      </button>
    </div>
  </header>

  <!-- =========================================================================
       PANEL 1: OVERVIEW (EXACT CLEAN WHITE & ROYAL BLUE CARD LAYOUT)
       ========================================================================= -->
  <section id="panel-overview" class="panel active">
    <div class="overview-main-grid">
      <!-- LEFT COLUMN (WIDE) -->
      <div class="left-stack">

        <!-- TOP HORIZONTAL SPOTLIGHT BAR (Matching Annette Black / $1000 + / Contact card) -->
        <div class="strip-row">
          <div>
            <div class="font-bold" style="font-size:15px;">VertechX 14 Examination Cycle 2026</div>
            <div class="text-xs text-muted mt-1">&#128337; Strict 3-Hour Window &bull; Equal Difficulty 0.00 Avg</div>
          </div>
          <div class="flex items-center gap-3">
            <div class="avatar-wrap" style="width:34px; height:34px;">
              <div class="avatar-circle" style="width:34px; height:34px; font-size:11px;">GP</div>
              <span class="avatar-online"></span>
            </div>
            <div>
              <div class="centre-name text-sm" id="spot-centre-name">MVJCE Bengaluru Centre-001</div>
              <div class="text-xs text-muted" id="spot-centre-sub">500 Centres (400 Online • 100 Offline)</div>
            </div>
          </div>
          <div class="flex items-center gap-2">
            <div>
              <div class="font-extrabold" style="font-size:16px;" id="spot-sent-val">0 / 500</div>
              <div class="text-xs text-muted">Papers dispatched</div>
            </div>
            <span class="green-plus-circle">+</span>
          </div>
          <button class="btn btn-primary" onclick="switchPanel('centres')">Browse All 500</button>
        </div>

        <!-- TWO SIDE-BY-SIDE CARDS (Matching "We use cookies!" + "Individual tax return 2019" Pill Card) -->
        <div class="grid-2">
          <!-- Left Card: Visible Sandbox Quick Action (Cookie Card Layout) -->
          <div class="card flex" style="flex-direction:column; justify-content:space-between; gap:16px;">
            <div>
              <div class="flex justify-between items-center mb-2">
                <h2 style="font-size:16px; font-weight:800;">Live Leak Sandbox!</h2>
                <span class="pill pill-soft-green" id="ov-sbx-pill">Ready</span>
              </div>
              <p class="text-sm text-sec" style="line-height:1.6;">
                Isolate any suspected leak in an isolated sandbox, iterate <strong>each leaked question 1-by-1</strong> across all 500 centres, pinpoint the exact centre, and automatically assign a fresh <strong>0%-overlap 90-Q paper</strong>.
              </p>
            </div>
            <div class="flex" style="flex-direction:column; gap:10px;">
              <button class="btn btn-soft w-full" onclick="switchPanel('sandbox')">Configure Sandbox (5–90 Qs)</button>
              <button class="btn btn-primary w-full" onclick="runQuickOverviewSandbox()">Run Blind 500-Centre Trace</button>
            </div>
          </div>

          <!-- Middle Card: Active Exam Blueprint & Quorum Tags (Tax Return Pill Card Layout) -->
          <div class="card flex" style="flex-direction:column; justify-content:space-between; gap:16px;">
            <div>
              <div class="flex justify-between items-start mb-1">
                <div>
                  <h2 style="font-size:16px; font-weight:800;" class="centre-name" id="ov-bp-centre">MVJCE Bengaluru Centre-001</h2>
                  <div class="text-xs text-muted mt-1">&#128337; <span id="ov-bp-paper">PAPER-V1</span> &bull; 90 Questions</div>
                </div>
                <button class="btn btn-ghost btn-sm" style="padding:4px 9px;" onclick="switchPanel('dispatch')">&#8942;</button>
              </div>

              <div class="pill-row mt-3">
                <span class="pill pill-solid-blue">Equal Difficulty 0.00</span>
                <span class="pill pill-soft-blue">3,000-Q Bank</span>
                <span class="pill pill-soft-blue">9 / Topic</span>
                <span class="pill pill-soft-blue">&le; 6 / Setter</span>
                <span class="pill pill-soft-blue">20% Offline &le;200B</span>
              </div>
            </div>

            <div class="flex justify-between items-center pt-2">
              <div>
                <div class="font-extrabold" style="font-size:17px;" id="ov-quorum-big">0 / 4</div>
                <div class="text-xs text-muted">Trustee Quorum (3 req.)</div>
              </div>
              <button class="btn btn-primary" onclick="quickAuthorizeAndDispatch()">Authorize 3/4 &amp; Send</button>
            </div>
          </div>
        </div>

        <!-- LIVE SANDBOX TERMINAL OUTPUT CARD -->
        <div class="card card-compact">
          <div class="flex flex-wrap justify-between items-center gap-2 mb-3">
            <div>
              <strong class="text-sm">Visible Sandbox Terminal</strong>
              <span class="text-xs text-muted" style="margin-left:8px;" id="ov-sbx-meta">Click "Run Blind 500-Centre Trace" above to watch live question-by-question isolation</span>
            </div>
            <button class="btn btn-soft btn-sm" onclick="switchPanel('sandbox')">Full Sandbox Table &rarr;</button>
          </div>
          <div class="sandbox-console" id="ov-sbx-console">
<div class="c-info">[SANDBOX READY] 500 examination centres x 3,000 questions indexed in ghost_paper.db.</div>
<div class="c-info">[INFO] Run a blind trace to iterate each question (500 -&gt; ~20 -&gt; 1) and assign a new 0%-overlap paper.</div>
          </div>
          <div id="ov-sbx-result" class="mt-3" style="display:none;"></div>
        </div>

      </div>

      <!-- RIGHT COLUMN (MILESTONES CARD + SOLID ROYAL BLUE BANNER) -->
      <div class="right-stack">
        <!-- PROS MILESTONES CARD (Matching green progress bars + blue area spline chart) -->
        <div class="card" style="padding-bottom:0; overflow:hidden;">
          <div class="flex justify-between items-center mb-4">
            <h2 style="font-size:16px; font-weight:800;">System Milestones</h2>
            <span class="text-muted" title="Live SQLite metrics">&#9432;</span>
          </div>

          <div class="ms-row">
            <div class="ms-head"><span class="ms-label">Trustee Quorum</span><span class="ms-val" id="ms-quorum-txt">0/4</span></div>
            <div class="ms-track"><div class="ms-fill" id="ms-quorum-bar" style="width:0%;"></div></div>
          </div>

          <div class="ms-row">
            <div class="ms-head"><span class="ms-label">Clean Question Bank</span><span class="ms-val" id="ms-bank-txt">3,000/3,000</span></div>
            <div class="ms-track"><div class="ms-fill" id="ms-bank-bar" style="width:100%;"></div></div>
          </div>

          <div class="ms-row">
            <div class="ms-head"><span class="ms-label">Centres Dispatched</span><span class="ms-val" id="ms-sent-txt">0/500</span></div>
            <div class="ms-track"><div class="ms-fill" id="ms-sent-bar" style="width:0%;"></div></div>
          </div>

          <!-- Smooth Blue Area Spline Chart (Matching reference image) -->
          <div style="margin: 18px -24px 0; position:relative;">
            <div style="position:absolute; top:14px; left:50%; transform:translateX(-50%); background:#111827; color:#fff; font-size:11px; font-weight:800; padding:4px 10px; border-radius:7px;" id="chart-tooltip-pill">500 Centres</div>
            <svg viewBox="0 0 330 120" width="100%" height="118" preserveAspectRatio="none" style="display:block;">
              <defs>
                <linearGradient id="blueAreaGrad" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="#0F4CFE" stop-opacity="0.24"/>
                  <stop offset="100%" stop-color="#0F4CFE" stop-opacity="0.01"/>
                </linearGradient>
              </defs>
              <path d="M0,78 C35,40 65,36 98,58 C128,76 146,52 165,52 C192,52 204,92 238,92 C270,92 294,76 330,96 L330,120 L0,120 Z" fill="url(#blueAreaGrad)"/>
              <path d="M0,78 C35,40 65,36 98,58 C128,76 146,52 165,52 C192,52 204,92 238,92 C270,92 294,76 330,96" fill="none" stroke="#1E3A8A" stroke-width="2"/>
              <circle cx="165" cy="52" r="4.5" fill="#FFFFFF" stroke="#0F4CFE" stroke-width="2.5"/>
            </svg>
          </div>
        </div>

        <!-- SOLID ROYAL BLUE ACCENT CARD (Matching [CPA] Certified Public Accountant card) -->
        <div class="card-blue-solid" style="cursor:pointer;" onclick="switchPanel('centres')">
          <div class="flex items-center gap-3">
            <span class="white-pill-badge">500</span>
            <div>
              <div style="font-size:13.5px; font-weight:700;">All 500 Centres Live</div>
              <div style="font-size:11px; opacity:0.82;">Click to inspect &amp; dispatch</div>
            </div>
          </div>
          <span style="width:26px; height:26px; border-radius:50%; background:rgba(255,255,255,0.2); display:grid; place-items:center; font-size:13px;">&rarr;</span>
        </div>
      </div>
    </div>

    <!-- FULL-WIDTH HORIZONTAL CENTRE SPOTLIGHT BAR (Matching bottom strip "← Individual tax return | Pass | Send offer") -->
    <div class="strip-row">
      <div class="flex items-center gap-3">
        <span style="color:var(--text-muted); font-size:18px;">&#127979;</span>
        <div>
          <div class="centre-name" style="font-size:15px;" id="bar2-centre-name">MSRIT Mathikere Centre-005 [OFFLINE 20%]</div>
          <div class="text-xs" style="color:var(--green-dark); font-weight:600;">Offline-Resilient &le;200B QR Enabled &bull; Instant Counter-Leak Ready</div>
        </div>
      </div>
      <div class="flex items-center gap-2">
        <div>
          <div class="font-extrabold mono" style="font-size:15px;" id="bar2-payload-bytes">77 / 200 B</div>
          <div class="text-xs text-muted">Signed offline payload</div>
        </div>
        <span class="green-plus-circle">+</span>
      </div>
      <div class="flex gap-2">
        <button class="btn btn-soft" onclick="openPaperModal('CENTRE-005')">Inspect 90 Qs</button>
        <button class="btn btn-primary" onclick="sendPaperDirect('CENTRE-005')">Send Paper</button>
      </div>
    </div>

    <!-- BOTTOM 3-CARD ROW (Matching CPA pill + Latest transactions + Drop document here) -->
    <div class="grid-3">
      <!-- Card A: 3-Member Gate Badge Card -->
      <div class="card flex" style="flex-direction:column; justify-content:space-between; gap:14px;">
        <div class="flex items-center justify-between gap-2">
          <div class="flex items-center gap-2">
            <span class="pill pill-solid-blue">SEC</span>
            <strong class="text-sm">3-Member Centre Gate</strong>
          </div>
          <span class="pill pill-soft-amber" id="ov-mg-pill">Locked</span>
        </div>
        <p class="text-xs text-sec">Verify 3 distinct passcodes (<code>ck7007</code>, <code>ks9009</code>, <code>ui1080</code>) + IST SHA-256 Trustees.</p>
        <button class="btn btn-soft btn-sm w-full" onclick="switchPanel('security')">Open Security Controls</button>
      </div>

      <!-- Card B: Latest Dispatches & Audits (Matching "Latest transactions +8.6%") -->
      <div class="card flex" style="flex-direction:column; justify-content:space-between; gap:12px;">
        <div class="flex justify-between items-center">
          <strong style="font-size:15px;">Latest Activity</strong>
          <span class="pill pill-soft-green" id="ov-audit-trend">&#8599; 0 Countered</span>
        </div>
        <div id="ov-latest-list" class="text-xs text-sec" style="display:flex; flex-direction:column; gap:7px;">
          <div>All 500 balanced papers generated in <code>ghost_paper.db</code>.</div>
        </div>
        <button class="btn btn-ghost btn-sm w-full" onclick="switchPanel('dispatch')">View Full Dispatch Log</button>
      </div>

      <!-- Card C: Drag-and-Drop Leaked .TXT Upload (Matching "Drop document here or upload manually") -->
      <div class="card">
        <div class="dropzone" id="ov-dropzone" onclick="document.getElementById('ov-file-input').click()"
             ondragover="event.preventDefault(); this.classList.add('dragover');"
             ondragleave="this.classList.remove('dragover');"
             ondrop="handleDroppedLeakFile(event)">
          <div style="font-size:22px; color:var(--blue); margin-bottom:4px;">&#128196;</div>
          <div class="font-bold text-sm">Drop leaked .txt here</div>
          <div class="text-xs text-muted mt-1">or click to upload manually for SequenceMatcher tracing</div>
          <input type="file" id="ov-file-input" accept=".txt" style="display:none;" onchange="handleSelectedLeakFile(this)">
        </div>
      </div>
    </div>
  </section>

  <!-- =========================================================================
       PANEL 2: ALL 500 EXAMINATION CENTRES EXPLORER (FULL 500 DISPLAY!)
       ========================================================================= -->
  <section id="panel-centres" class="panel">
    <!-- Top Search, Filter Pills & View Mode Bar -->
    <div class="card">
      <div class="flex flex-wrap justify-between items-center gap-3 mb-4">
        <div>
          <h1 style="font-size:21px; font-weight:800;">All 500 Examination Centres Directory</h1>
          <p class="text-xs text-sec mt-1">Every centre from <code>CENTRE-001</code> to <code>CENTRE-500</code> with bold blue names, live paper set, equal difficulty, and 1-click Send / Counter-Leak actions.</p>
        </div>
        <div class="flex gap-2 flex-wrap">
          <button class="btn btn-soft btn-sm" id="btn-view-rows" onclick="setCentresViewMode('rows')">Row Cards</button>
          <button class="btn btn-ghost btn-sm" id="btn-view-grid" onclick="setCentresViewMode('grid')">500 Grid Matrix</button>
          <button class="btn btn-primary btn-sm" onclick="bulkDispatchAll()">&#9993; Send to All 500</button>
        </div>
      </div>

      <!-- Filter Pills -->
      <div class="pill-row mb-4" id="centre-filter-pills">
        <button class="pill pill-solid-blue pill-btn" data-flt="all" onclick="setCentreFilter('all')">All Centres (<span id="fc-all">500</span>)</button>
        <button class="pill pill-soft-blue pill-btn" data-flt="online" onclick="setCentreFilter('online')">Online (<span id="fc-online">400</span>)</button>
        <button class="pill pill-soft-amber pill-btn" data-flt="offline" onclick="setCentreFilter('offline')">Offline 20% (<span id="fc-offline">100</span>)</button>
        <button class="pill pill-soft-green pill-btn" data-flt="sent" onclick="setCentreFilter('sent')">Sent (<span id="fc-sent">0</span>)</button>
        <button class="pill pill-soft-red pill-btn" data-flt="reissued" onclick="setCentreFilter('reissued')">Countered V2+ (<span id="fc-reissued">0</span>)</button>
        <button class="pill pill-soft-blue pill-btn" data-flt="locked" onclick="setCentreFilter('locked')">Locked (<span id="fc-locked">500</span>)</button>
      </div>

      <!-- Search & Per-Page Selector (Including Show All 500!) -->
      <div class="flex flex-wrap justify-between items-center gap-3">
        <div style="flex:1; min-width:240px;">
          <input id="reg-search" class="input" placeholder="Search any of 500 centres by ID (CENTRE-342), city (Bengaluru, Mumbai...), or Paper ID..." oninput="regPage=1; renderCentresRegistry();">
        </div>
        <div class="flex items-center gap-2 flex-wrap">
          <span class="text-xs text-muted font-bold">Show:</span>
          <select id="reg-per-page" class="select" style="width:155px;" onchange="regPage=1; renderCentresRegistry();">
            <option value="25">25 per page</option>
            <option value="50" selected>50 per page</option>
            <option value="100">100 per page</option>
            <option value="500">Show All 500 at Once</option>
          </select>
          <span class="pill pill-soft-blue mono" id="reg-range-label">1–50 of 500</span>
        </div>
      </div>
    </div>

    <!-- Pagination Top Bar -->
    <div class="flex justify-between items-center flex-wrap gap-2" id="reg-pager-bar">
      <div class="text-xs text-sec font-bold" id="reg-summary-txt">Showing 50 of 500 centres</div>
      <div class="flex gap-2">
        <button class="btn btn-soft btn-sm" id="pg-first" onclick="goRegPage(1)">&laquo; First</button>
        <button class="btn btn-soft btn-sm" id="pg-prev" onclick="goRegPage(regPage - 1)">&larr; Prev</button>
        <span class="pill pill-solid-blue mono" id="pg-num-pill">Page 1 / 10</span>
        <button class="btn btn-soft btn-sm" id="pg-next" onclick="goRegPage(regPage + 1)">Next &rarr;</button>
        <button class="btn btn-soft btn-sm" id="pg-last" onclick="goRegPage(regTotalPages)">Last &raquo;</button>
      </div>
    </div>

    <!-- Dynamic 500 Centres Container (Renders either Reference-Style Row Cards or 500-Tile Grid) -->
    <div id="centres-display-mount" style="display:flex; flex-direction:column; gap:12px;"></div>
  </section>

  <!-- =========================================================================
       PANEL 3: VISIBLE QUESTION-BY-QUESTION LEAK SANDBOX & FORENSICS
       ========================================================================= -->
  <section id="panel-sandbox" class="panel">
    <div class="card">
      <div class="flex flex-wrap justify-between items-center gap-3 mb-4">
        <div>
          <span class="pill pill-solid-blue mb-2">ISOLATED FORENSIC SANDBOX</span>
          <h1 style="font-size:21px; font-weight:800;">Question-by-Question Leak Tracer &amp; Auto-New-Paper Assigner</h1>
          <p class="text-xs text-sec mt-1">Iterates every leaked question one-by-one across all 500 centres, isolates the exact source centre, and automatically assigns a new 0%-overlap 90-Q paper.</p>
        </div>
        <span class="pill pill-soft-green" id="sbx-status-pill">Ready • 500-Centre Index</span>
      </div>

      <div class="grid-4 mb-3">
        <div>
          <label class="label">1. Leak Centre (All 500 Available)</label>
          <select id="sbx-centre-select" class="select centre-name">
            <option value="RANDOM">Blind Random Centre (Hidden — Any of 500)</option>
          </select>
        </div>
        <div>
          <label class="label">2. Questions to Iterate</label>
          <select id="sbx-count-select" class="select font-bold">
            <option value="5">5 Leaked Questions</option>
            <option value="10" selected>10 Leaked Questions</option>
            <option value="15">15 Leaked Questions</option>
            <option value="30">30 Leaked Questions</option>
            <option value="90">All 90 Questions (Full Paper)</option>
          </select>
        </div>
        <div>
          <label class="label">3. Capture Format</label>
          <select id="sbx-mode-select" class="select">
            <option value="exact" selected>Exact Question Text</option>
            <option value="paraphrased">Paraphrased Photo (SequenceMatcher &ge;0.72)</option>
          </select>
        </div>
        <div class="flex" style="flex-direction:column; justify-content:flex-end;">
          <button class="btn btn-primary w-full" id="sbx-run-btn" onclick="runFullSandbox()">&#9654; Start Sandbox Trace</button>
        </div>
      </div>

      <div class="mb-3">
        <label class="label">Optional: Paste Custom Leaked Questions or Upload .TXT</label>
        <textarea id="sbx-custom-input" class="textarea mono text-xs" rows="3" placeholder="Leave blank to stage from selected/random centre, or paste leaked lines here..."></textarea>
      </div>

      <div class="flex items-center gap-2 mb-4">
        <input type="checkbox" id="sbx-auto-reissue" checked style="accent-color:var(--blue); width:16px; height:16px;">
        <label for="sbx-auto-reissue" class="text-xs font-bold" style="cursor:pointer;">Automatically quarantine leaked questions, assign a brand-new 0%-overlap 90-Q paper to the leaked centre, and send if 3/4 Quorum is met</label>
      </div>

      <div id="sbx-verdict-box" style="display:none;" class="mb-4"></div>

      <div class="mb-4">
        <div class="flex justify-between items-center mb-1">
          <label class="label" style="margin-bottom:0;">Live Sandbox Console</label>
          <span class="mono text-xs text-muted" id="sbx-progress-meta">Waiting for run...</span>
        </div>
        <div class="sandbox-console" id="sbx-console-out">
<div class="c-info">[SANDBOX] Select any of the 500 centres (or Blind Random) and click "Start Sandbox Trace".</div>
        </div>
      </div>

      <div id="sbx-steps-wrap" style="display:none;">
        <label class="label">Question-by-Question Narrowing Table (500 Centres &rarr; 1 Exact Centre)</label>
        <div class="table-wrap" style="max-height:360px; overflow-y:auto;">
          <table>
            <thead><tr><th>Step</th><th>Iterated Question</th><th>Matched Q-ID</th><th>Method</th><th>Centres w/ Q</th><th>Narrowed</th><th>Leading Exam Centre</th><th>Status</th></tr></thead>
            <tbody id="sbx-steps-tbody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="flex justify-between items-center mb-3">
        <h2 style="font-size:16px; font-weight:800;">Recent Sandbox Runs &amp; Counter-Leak Audit Trail</h2>
        <span class="pill pill-soft-blue">Saved to sandbox_runs/</span>
      </div>
      <div class="table-wrap">
        <table>
          <thead><tr><th>Time</th><th>Leaked Centre</th><th>Old &rarr; New Paper</th><th>Quarantined</th><th>Rescheduled Slot</th><th>Payload</th></tr></thead>
          <tbody id="admin-audit-tbody"></tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- =========================================================================
       PANEL 4: ADMIN PORTAL — ASSIGN & SEND PAPERS
       ========================================================================= -->
  <section id="panel-dispatch" class="panel">
    <div class="strip-row">
      <div>
        <h1 style="font-size:20px; font-weight:800;">Admin Paper Assignment &amp; Dispatch</h1>
        <div class="text-xs text-sec mt-1">Assign current or fresh 0%-overlap papers to any of the 500 centres and send under 3-of-4 Trustee Quorum.</div>
      </div>
      <div class="flex gap-2 flex-wrap items-center">
        <span class="pill pill-soft-amber" id="disp-quorum-badge">Quorum: 0 / 4</span>
        <button class="btn btn-soft btn-sm" onclick="quickAuthorizeThree()">Authorize 3/4 Trustees</button>
        <button class="btn btn-primary btn-sm" id="btn-bulk-send-500" onclick="bulkDispatchAll()">&#9993; Send All 500 Papers</button>
      </div>
    </div>

    <div class="grid-12">
      <div class="col-7 card">
        <h2 style="font-size:16px; font-weight:800;" class="mb-3">Assign &amp; Send to Specific Centre (All 500 Selectable)</h2>
        <div class="grid-2 mb-3">
          <div>
            <label class="label">Target Examination Centre</label>
            <select id="disp-centre-select" class="select centre-name" onchange="renderDispatchPreview()"></select>
          </div>
          <div>
            <label class="label">Allotted 3-Hour Exam Slot</label>
            <select id="disp-slot-select" class="select">
              <option value="KEEP">Keep Current Allotted Slot</option>
              <option value="0" selected>Start Immediately (Active 3h Window)</option>
              <option value="15">Schedule +15 Minutes (Locked)</option>
              <option value="30">Schedule +30 Minutes (Rescheduled)</option>
              <option value="-240">Mark Expired (-4 Hours)</option>
            </select>
          </div>
        </div>
        <div class="flex items-center gap-2 mb-4">
          <input type="checkbox" id="disp-fresh-paper" style="accent-color:var(--blue); width:16px; height:16px;">
          <label for="disp-fresh-paper" class="text-xs font-bold" style="cursor:pointer;">Generate &amp; Assign a BRAND-NEW 90-Q equal-difficulty paper (0% overlap) before sending</label>
        </div>
        <div class="flex flex-wrap gap-2 mb-4">
          <button class="btn btn-primary" onclick="adminAssignAndSend(false)">&#9993; Assign &amp; Send Paper</button>
          <button class="btn btn-danger" onclick="adminAssignAndSend(true)">&#9889; Counter Leak: New Paper &amp; Send</button>
          <button class="btn btn-soft" onclick="downloadCentreTxt(document.getElementById('disp-centre-select').value)">Export .TXT</button>
        </div>
        <div id="disp-status-box" style="background:var(--blue-tint); border-radius:12px; padding:14px;" class="text-xs"></div>
      </div>

      <div class="col-5 card">
        <div class="flex justify-between items-center mb-3">
          <h2 style="font-size:16px; font-weight:800;">&le;200-Byte Offline QR</h2>
          <span class="pill pill-soft-green mono" id="off-bytes-badge">0 / 200 B</span>
        </div>
        <div class="flex justify-between items-center mb-2">
          <span class="centre-name text-sm" id="off-centre-title">--</span>
          <span class="pill pill-soft-blue" id="off-channel-badge">Online</span>
        </div>
        <div class="flex gap-2 mb-3">
          <input id="off-payload-input" class="input mono text-xs" readonly>
          <button class="btn btn-soft btn-sm" onclick="copyOfflinePayload()">Copy</button>
        </div>
        <div class="flex items-center gap-3" style="background:var(--blue-tint); border-radius:12px; padding:12px;">
          <div id="off-qr-box" style="width:88px; height:88px; flex-shrink:0;"></div>
          <div class="text-xs">
            <div class="font-bold mono" id="off-qr-title">--</div>
            <div class="mono text-muted mt-1" id="off-qr-hash">--</div>
            <div class="text-sec mt-1">Cryptographically signed for offline centres.</div>
          </div>
        </div>
      </div>
    </div>

    <div class="card">
      <h2 style="font-size:16px; font-weight:800;" class="mb-3">Paper Dispatch History (SQLite `dispatch_log`)</h2>
      <div class="table-wrap">
        <table>
          <thead><tr><th>Time</th><th>Examination Centre</th><th>Paper ID</th><th>Action</th><th>Channel</th><th>Payload</th><th>Sent By</th></tr></thead>
          <tbody id="dispatch-log-tbody"></tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- =========================================================================
       PANEL 5: SECURITY SYSTEM (3/4 TRUSTEES + 3-MEMBER GATE + IST MONITOR)
       ========================================================================= -->
  <section id="panel-security" class="panel">
    <div class="card">
      <div class="flex flex-wrap justify-between items-center gap-3 mb-4">
        <div>
          <h1 style="font-size:20px; font-weight:800;">3-of-4 Trustee Collective Authorization</h1>
          <p class="text-xs text-sec mt-1">Trustees: <strong>Gagan, Aditya, Rizwan, Hemanth</strong> &bull; Password = <code>Name + IST 12h Time</code> (e.g., <code>Aditya<span id="sec-ist-ex">1257</span></code>).</p>
        </div>
        <div class="flex gap-2 flex-wrap">
          <button class="btn btn-soft btn-sm" onclick="quickAuthorizeThree()">Demo: Authorize 3/4 Trustees</button>
          <button class="btn btn-primary btn-sm" id="sec-dispatch-btn" disabled onclick="bulkDispatchAll()">Send All 500 Papers</button>
          <button class="btn btn-ghost btn-sm" onclick="rebuildSqliteBank()">Rebuild 3,000 Qs &amp; 500 Papers</button>
        </div>
      </div>
      <div class="ms-row">
        <div class="ms-head"><span class="ms-label">Quorum Progress (<span id="quorum-count-text">0</span> / 4 Approved)</span><span class="ms-val" id="quorum-status-text">LOCKED</span></div>
        <div class="ms-track"><div class="ms-fill" id="quorum-bar" style="width:0%;"></div></div>
      </div>
      <div class="grid-4 mt-3" id="trustee-cards-grid"></div>
    </div>

    <div class="grid-2">
      <div class="card">
        <div class="flex justify-between items-center mb-3">
          <h2 style="font-size:16px; font-weight:800;">3-Member Centre Portal Gate</h2>
          <span class="pill pill-soft-amber" id="member-gate-badge">Locked</span>
        </div>
        <p class="text-xs text-sec mb-3">Verifies 3 distinct passcodes (<code>ck7007</code>, <code>ks9009</code>, <code>ui1080</code>) via SHA-256.</p>
        <div class="mb-2"><label class="label">Centre Name</label><input id="mg-center" class="input" value="MVJCE BENGALURU"></div>
        <div class="grid-3 mb-3" style="gap:8px;">
          <div><label class="label">Member 1</label><input id="mg-pw1" type="password" class="input mono text-xs" placeholder="ck7007"></div>
          <div><label class="label">Member 2</label><input id="mg-pw2" type="password" class="input mono text-xs" placeholder="ks9009"></div>
          <div><label class="label">Member 3</label><input id="mg-pw3" type="password" class="input mono text-xs" placeholder="ui1080"></div>
        </div>
        <div class="flex gap-2">
          <button class="btn btn-primary btn-sm" onclick="verifyMemberGate()">Verify 3 Members</button>
          <button class="btn btn-soft btn-sm" onclick="fillMemberDemo()">Auto-Fill Demo</button>
        </div>
        <div id="mg-feedback" class="text-xs font-bold mt-2"></div>
      </div>

      <div class="card">
        <div class="flex justify-between items-center mb-3">
          <h2 style="font-size:16px; font-weight:800;">3-Hour IST GitHub Portal Monitor</h2>
          <span class="pill pill-soft-blue" id="pm-state-badge">Checking</span>
        </div>
        <div class="mb-2"><label class="label">Monitored Portal URL</label><input id="pm-url" class="input mono text-xs" value="https://github.com/Hemanth54721/-scramblesquad.git"></div>
        <div class="grid-2 mb-3" style="gap:8px;">
          <div><label class="label">Window Start (IST)</label><input id="pm-start" type="datetime-local" class="input mono text-xs"></div>
          <div class="flex gap-2" style="align-items:flex-end;">
            <button class="btn btn-primary btn-sm" onclick="savePortalMonitorConfig()">Save</button>
            <button class="btn btn-soft btn-sm" onclick="pingPortalMonitor(true)">Ping Now</button>
          </div>
        </div>
        <div id="pm-log" class="sandbox-console" style="max-height:92px; padding:10px 12px;">Checking status...</div>
      </div>
    </div>
  </section>

  <!-- =========================================================================
       PANEL 6: STUDENT EXAMINATION PORTAL
       ========================================================================= -->
  <section id="panel-student" class="panel">
    <div id="student-login-gate" style="max-width:480px; margin:12px auto;">
      <div class="card" style="padding:28px;">
        <span class="pill pill-solid-blue mb-2">CANDIDATE PORTAL</span>
        <h1 style="font-size:24px; font-weight:800; color:var(--blue);">Examination Portal</h1>
        <p class="text-sm text-sec mt-1 mb-4">Login with your <strong>Name</strong> and Password = <strong>Name + Any Number</strong> (e.g., <code>Rahul101</code>).</p>
        <div class="mb-3"><label class="label">Student Name</label><input id="stu-login-name" class="input" value="Rahul"></div>
        <div class="mb-3"><label class="label">Password (Name + Any Number)</label><input id="stu-login-pw" class="input mono" value="Rahul101" onkeydown="if(event.key==='Enter') handleStudentLogin()"></div>
        <div class="mb-4"><label class="label">Assigned Examination Centre (All 500)</label><select id="stu-login-centre" class="select centre-name"></select></div>
        <div id="stu-login-err" class="text-xs font-bold mb-3" style="color:var(--red); display:none;"></div>
        <button class="btn btn-primary w-full" onclick="handleStudentLogin()">Enter Examination Portal &rarr;</button>
      </div>
    </div>

    <div id="student-dashboard" style="display:none; flex-direction:column; gap:18px;">
      <div class="strip-row">
        <div>
          <span class="pill pill-solid-blue mb-1">EXAMINATION PORTAL</span>
          <div id="stu-centre-banner" class="centre-name-lg mt-1" style="font-size:20px;"></div>
          <div class="text-xs text-sec mt-1">Candidate: <strong id="stu-name-disp"></strong> &bull; Paper: <strong id="stu-paper-disp" class="mono"></strong> &bull; Slot: <strong id="stu-slot-disp" class="mono"></strong></div>
        </div>
        <div class="flex items-center gap-3">
          <div style="background:var(--blue-soft); border-radius:12px; padding:10px 16px; text-align:center;">
            <div class="text-xs text-muted font-bold">3-HOUR TIMER</div>
            <div id="stu-timer-val" class="mono font-extrabold" style="font-size:20px; color:var(--blue);">03:00:00</div>
          </div>
          <button class="btn btn-ghost btn-sm" onclick="handleStudentLogout()">Logout</button>
        </div>
      </div>

      <div id="stu-reschedule-notice" style="display:none; background:var(--green-soft); border:1.5px solid #A7F3D0; border-radius:14px; padding:14px 18px;">
        <div class="flex justify-between items-center"><strong style="color:var(--green-dark); font-size:13.5px;">&check; New Equal-Difficulty Paper Assigned &amp; Sent to Your Centre</strong><span id="stu-resched-badge" class="pill pill-solid-blue mono"></span></div>
        <p id="stu-resched-text" class="text-xs mt-1" style="color:var(--green-dark);"></p>
      </div>

      <div id="stu-lock-screen" class="card" style="display:none; text-align:center; padding:44px 24px;">
        <div style="font-size:34px;">&#128274;</div>
        <h2 id="stu-lock-title" style="font-size:20px; font-weight:800; margin-top:8px;">Paper Sealed</h2>
        <p id="stu-lock-desc" class="text-sm text-sec mt-2" style="max-width:540px; margin:8px auto 0;"></p>
        <div id="stu-lock-countdown" class="mono font-extrabold mt-4" style="font-size:26px; color:var(--blue);"></div>
        <button class="btn btn-soft btn-sm mt-4" onclick="switchPanel('dispatch')">Admin: Authorize 3/4 Quorum &amp; Send Paper</button>
      </div>

      <div id="stu-exam-interface" style="display:none;" class="grid-12">
        <div class="col-8 card" style="display:flex; flex-direction:column; gap:14px;">
          <div class="flex justify-between items-center flex-wrap gap-2">
            <div class="pill-row"><span class="pill pill-solid-blue mono" id="exam-q-num">Q 1/90</span><span class="pill pill-soft-blue" id="exam-q-topic">Topic</span><span class="pill pill-soft-amber" id="exam-q-diff">Tier</span></div>
            <span class="text-xs mono text-muted" id="exam-q-id">Q0001</span>
          </div>
          <div id="exam-q-stem" style="font-size:16px; font-weight:700;"></div>
          <div id="exam-options-wrap" class="flex" style="flex-direction:column; gap:10px;"></div>
          <div class="flex justify-between mt-2" style="border-top:1px solid var(--border); padding-top:14px;">
            <button class="btn btn-ghost" onclick="moveExamQuestion(-1)">&larr; Previous</button>
            <button class="btn btn-danger" onclick="submitStudentExam(false)">Submit Exam</button>
            <button class="btn btn-primary" onclick="moveExamQuestion(1)">Next &rarr;</button>
          </div>
        </div>
        <div class="col-4 card" style="display:flex; flex-direction:column; gap:12px;">
          <div class="flex justify-between items-center"><strong class="text-sm">90-Question Palette</strong><span class="pill pill-soft-green" id="exam-answered-count">0 / 90</span></div>
          <div class="ms-track"><div id="exam-progress-bar" class="ms-fill" style="width:0%;"></div></div>
          <div class="q-palette" id="exam-palette"></div>
        </div>
      </div>

      <div id="stu-submitted-box" class="card" style="display:none; text-align:center; padding:38px 24px;">
        <span class="pill pill-soft-green mb-2">Submitted &amp; Saved in ghost_paper.db</span>
        <h2 style="font-size:22px; font-weight:800;">Examination Completed</h2>
        <p id="stu-submit-summary" class="text-sm text-sec mt-2"></p>
      </div>
    </div>
  </section>

</div>

<!-- ADMIN TRUSTEE LOGIN MODAL -->
<div class="modal-backdrop" id="admin-login-modal" onclick="if(event.target===this) closeAdminLoginModal()">
  <div class="modal-box" style="max-width:450px;">
    <div class="modal-header">
      <div><strong style="font-size:16px; color:var(--blue);">Trustee Sign-In</strong><div class="text-xs text-sec">Gagan, Aditya, Rizwan, Hemanth</div></div>
      <button class="btn btn-ghost btn-sm" onclick="closeAdminLoginModal()">&times;</button>
    </div>
    <div class="modal-body">
      <div style="background:var(--blue-soft); border-radius:10px; padding:11px 13px;" class="text-xs mb-3">
        <strong>Dynamic IST SHA-256 Password (Max 3 Attempts):</strong><br>
        Valid right now: <span class="mono font-bold" style="color:var(--blue);" id="admin-pw-hint">Aditya1257</span>
      </div>
      <div class="mb-3">
        <label class="label">Trustee Name</label>
        <select id="admin-login-name" class="select font-bold" onchange="updateAdminPwHint()">
          <option value="Gagan">Gagan</option>
          <option value="Aditya" selected>Aditya</option>
          <option value="Rizwan">Rizwan</option>
          <option value="Hemanth">Hemanth</option>
        </select>
      </div>
      <div class="mb-3">
        <label class="label">Password (Name + Current IST Time)</label>
        <input id="admin-login-pw" type="password" class="input mono" placeholder="e.g., Aditya1257" onkeydown="if(event.key==='Enter') handleAdminLogin()">
      </div>
      <div id="admin-login-err" class="text-xs font-bold mb-3" style="color:var(--red); display:none;"></div>
      <button class="btn btn-primary w-full" onclick="handleAdminLogin()">Authenticate Trustee</button>
      <button class="btn btn-soft btn-sm w-full mt-2" onclick="autoFillAdminLogin()">Auto-Fill Current IST Password (Demo)</button>
    </div>
  </div>
</div>

<!-- 90-QUESTION PAPER INSPECTOR MODAL -->
<div class="modal-backdrop" id="paper-modal" onclick="if(event.target===this) closePaperModal()">
  <div class="modal-box">
    <div class="modal-header">
      <div><div id="modal-centre-title" class="centre-name-lg" style="font-size:18px;"></div><div id="modal-paper-meta" class="text-xs text-sec mono mt-1"></div></div>
      <button class="btn btn-ghost btn-sm" onclick="closePaperModal()">Close &times;</button>
    </div>
    <div class="modal-body">
      <div class="table-wrap">
        <table>
          <thead><tr><th>#</th><th>Q-ID</th><th>Topic</th><th>Setter</th><th>Difficulty</th><th>Question</th></tr></thead>
          <tbody id="modal-tbody"></tbody>
        </table>
      </div>
    </div>
  </div>
</div>

<script>
let adminName = 'Aditya';
let regPage = 1;
let regTotalPages = 10;
let regFilter = 'all';
let centresViewMode = 'rows'; // 'rows' | 'grid'
let studentToken = null;
let studentData = null;
let currentQIndex = 0;

async function api(url, method = 'GET', body = null) {
  const opts = { method, headers: { 'Content-Type': 'application/json' } };
  if (body) opts.body = JSON.stringify(body);
  const res = await fetch(url, opts);
  return await res.json();
}

function showToast(msg, type = 'info') {
  const wrap = document.getElementById('toast-wrap');
  const el = document.createElement('div');
  el.className = 'toast';
  el.style.background = type === 'success' ? '#059669' : type === 'danger' ? '#EF4444' : '#0F4CFE';
  el.textContent = msg;
  wrap.appendChild(el);
  setTimeout(() => el.remove(), 3400);
}

function currentISTCode() {
  const now = new Date();
  const utcMs = now.getTime() + (now.getTimezoneOffset() * 60000);
  const ist = new Date(utcMs + (5.5 * 3600000));
  const h12 = ist.getHours() % 12 || 12;
  const mm = String(ist.getMinutes()).padStart(2, '0');
  return String(h12) + mm;
}

function formatHMS(ms) {
  const sec = Math.max(0, Math.floor(ms / 1000));
  return `${String(Math.floor(sec/3600)).padStart(2,'0')}:${String(Math.floor((sec%3600)/60)).padStart(2,'0')}:${String(sec%60).padStart(2,'0')}`;
}

function switchPanel(name) {
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  document.getElementById('panel-' + name).classList.add('active');
  document.querySelectorAll('.nav-link').forEach(b => b.classList.remove('active'));
  const nav = document.getElementById('nav-' + name);
  if (nav) nav.classList.add('active');

  if (name === 'student') {
    document.getElementById('hdr-brand-title').textContent = 'Examination Portal';
    document.getElementById('hdr-brand-sub').textContent = 'Candidate Assessment Interface';
    document.title = 'Examination Portal — Candidate Assessment';
    if (studentToken) refreshStudentDashboard();
  } else {
    document.getElementById('hdr-brand-title').textContent = 'Exam Control Panel';
    document.getElementById('hdr-brand-sub').textContent = 'GHOST PAPER • 500 Centres';
    document.title = 'Exam Control Panel | 500 Centres & Traceable Examination Ecosystem';
  }
  if (name === 'centres') renderCentresRegistry();
  if (name === 'dispatch') renderDispatchPreview();
  if (name === 'security') pingPortalMonitor(false);
}

/* ===== ADMIN LOGIN ===== */
function openAdminLoginModal() { updateAdminPwHint(); document.getElementById('admin-login-modal').classList.add('open'); }
function closeAdminLoginModal() { document.getElementById('admin-login-modal').classList.remove('open'); }
function updateAdminPwHint() {
  const n = document.getElementById('admin-login-name')?.value || 'Aditya';
  const code = currentISTCode();
  const h = document.getElementById('admin-pw-hint'); if (h) h.textContent = n + code;
  const ex = document.getElementById('sec-ist-ex'); if (ex) ex.textContent = code;
}
async function autoFillAdminLogin() {
  document.getElementById('admin-login-pw').value = document.getElementById('admin-login-name').value + currentISTCode();
  await handleAdminLogin();
}
async function handleAdminLogin() {
  const res = await api('/api/admin/login', 'POST', {
    name: document.getElementById('admin-login-name').value,
    password: document.getElementById('admin-login-pw').value,
  });
  const err = document.getElementById('admin-login-err');
  if (!res.ok) { err.textContent = res.error; err.style.display = 'block'; return; }
  err.style.display = 'none'; adminName = res.name;
  document.getElementById('hdr-admin-name').textContent = adminName;
  document.getElementById('hdr-avatar').textContent = adminName.slice(0,2).toUpperCase();
  closeAdminLoginModal(); showToast(`Signed in as Trustee ${adminName}!`, 'success');
}

/* ===== ALL 500 CENTRES EXPLORER ===== */
function setCentreFilter(flt) {
  regFilter = flt; regPage = 1;
  document.querySelectorAll('#centre-filter-pills button').forEach(b => {
    const active = b.dataset.flt === flt;
    b.className = 'pill pill-btn ' + (active ? 'pill-solid-blue' : 'pill-soft-blue');
  });
  renderCentresRegistry();
}

function setCentresViewMode(mode) {
  centresViewMode = mode;
  document.getElementById('btn-view-rows').className = 'btn btn-sm ' + (mode === 'rows' ? 'btn-primary' : 'btn-ghost');
  document.getElementById('btn-view-grid').className = 'btn btn-sm ' + (mode === 'grid' ? 'btn-primary' : 'btn-ghost');
  renderCentresRegistry();
}

function goRegPage(p) {
  regPage = Math.max(1, Math.min(regTotalPages, p));
  renderCentresRegistry();
}

async function renderCentresRegistry() {
  const q = document.getElementById('reg-search')?.value || '';
  const perPage = Number(document.getElementById('reg-per-page')?.value || 50);
  const res = await api(`/api/registry?q=${encodeURIComponent(q)}&filter=${encodeURIComponent(regFilter)}&page=${regPage}&per_page=${perPage}`);
  if (!res.ok) return;

  regPage = res.page;
  regTotalPages = res.totalPages;
  const c = res.counts;
  document.getElementById('fc-all').textContent = c.all;
  document.getElementById('fc-online').textContent = c.online;
  document.getElementById('fc-offline').textContent = c.offline;
  document.getElementById('fc-sent').textContent = c.sent;
  document.getElementById('fc-reissued').textContent = c.reissued;
  document.getElementById('fc-locked').textContent = c.locked;

  const startNum = res.totalMatched === 0 ? 0 : (res.page - 1) * res.perPage + 1;
  const endNum = Math.min(res.totalMatched, res.page * res.perPage);
  document.getElementById('reg-range-label').textContent = `${startNum}–${endNum} of ${res.totalMatched}`;
  document.getElementById('reg-summary-txt').textContent = `Displaying ${res.centres.length} centres (${startNum}–${endNum} of ${res.totalMatched} matched out of 500 total)`;
  document.getElementById('pg-num-pill').textContent = `Page ${res.page} / ${res.totalPages}`;
  document.getElementById('pg-first').disabled = res.page <= 1;
  document.getElementById('pg-prev').disabled = res.page <= 1;
  document.getElementById('pg-next').disabled = res.page >= res.totalPages;
  document.getElementById('pg-last').disabled = res.page >= res.totalPages;

  const mount = document.getElementById('centres-display-mount');
  if (res.centres.length === 0) {
    mount.className = '';
    mount.style.display = 'block';
    mount.innerHTML = `<div class="card text-center text-sec text-sm">No examination centres match your search/filter.</div>`;
    return;
  }

  if (centresViewMode === 'grid') {
    mount.className = 'centres-grid-500';
    mount.style.display = 'grid';
    mount.innerHTML = res.centres.map(item => `
      <div class="centre-tile">
        <div>
          <div class="flex justify-between items-center gap-2 mb-1">
            <span class="mono text-xs font-bold text-muted">${item.centre}</span>
            <span class="pill ${item.offline ? 'pill-soft-amber' : 'pill-soft-green'}" style="padding:2px 8px; font-size:10.5px;">${item.offline ? 'Offline' : 'Online'}</span>
          </div>
          <div class="centre-name text-sm" style="line-height:1.3;">${item.centreName}</div>
          <div class="mono text-xs text-muted mt-2">${item.paperId} (V${item.version}) &bull; Diff ${item.avgDifficulty}</div>
          <div class="mt-2">
            <span class="pill ${item.paperStatus==='SENT_TO_CENTRE'?'pill-soft-green':'pill-soft-blue'}" style="padding:2px 8px; font-size:10.5px;">${item.paperStatus}</span>
          </div>
        </div>
        <div class="flex gap-2">
          <button class="btn btn-soft btn-sm" style="flex:1;" onclick="openPaperModal('${item.centre}')">90 Qs</button>
          <button class="btn btn-primary btn-sm" style="flex:1;" onclick="sendPaperDirect('${item.centre}')">Send</button>
          <button class="btn btn-danger btn-sm" title="Counter Leak & Assign New Paper" onclick="counterLeakCentre('${item.centre}')">&#9889;</button>
        </div>
      </div>`).join('');
  } else {
    mount.className = '';
    mount.style.display = 'flex';
    mount.innerHTML = res.centres.map(item => `
      <div class="strip-row">
        <div style="min-width:260px; flex:1.4;">
          <div class="centre-name" style="font-size:15px;">${item.centreName}</div>
          <div class="text-xs text-muted mt-1 mono">${item.centre} &bull; ${item.slotLabel} (${item.windowState})</div>
        </div>
        <div class="pill-row" style="flex:1;">
          <span class="pill ${item.offline ? 'pill-soft-amber' : 'pill-soft-green'}">${item.offline ? 'Offline 20%' : 'Online'}</span>
          <span class="pill ${item.version > 1 ? 'pill-soft-red' : 'pill-soft-blue'} mono">${item.paperId} (V${item.version})</span>
          <span class="pill ${item.paperStatus==='SENT_TO_CENTRE'?'pill-soft-green':'pill-soft-blue'}">${item.paperStatus}</span>
        </div>
        <div class="flex items-center gap-2">
          <div>
            <div class="font-bold mono text-sm">${item.avgDifficulty}</div>
            <div class="text-xs text-muted">Equal Diff</div>
          </div>
          <span class="green-plus-circle">+</span>
        </div>
        <div class="flex gap-2 flex-wrap">
          <button class="btn btn-ghost btn-sm" onclick="openPaperModal('${item.centre}')">Inspect 90 Qs</button>
          <button class="btn btn-danger btn-sm" onclick="counterLeakCentre('${item.centre}')">Counter Leak</button>
          <button class="btn btn-primary btn-sm" onclick="sendPaperDirect('${item.centre}')">Send Paper</button>
        </div>
      </div>`).join('');
  }
}

/* ===== SANDBOX & DROPZONE ===== */
function colorizeLog(line) {
  if (line.includes('ISOLATED_EXACT') || line.includes('[COUNTER-LEAK]')) return `<div class="c-ok">${line}</div>`;
  if (line.includes('[VERDICT]')) return `<div class="c-alert">${line}</div>`;
  if (line.includes('NARROWING')) return `<div class="c-warn">${line}</div>`;
  return `<div class="c-info">${line}</div>`;
}

async function runQuickOverviewSandbox() {
  const con = document.getElementById('ov-sbx-console');
  const pill = document.getElementById('ov-sbx-pill');
  pill.className = 'pill pill-soft-amber'; pill.textContent = 'Iterating...';
  con.innerHTML = '<div class="c-info">[SANDBOX] Staging blind random centre &amp; iterating 10 questions across all 500 centres...</div>';

  const res = await api('/api/sandbox/trace_and_reissue', 'POST', {
    sourceCentre: 'RANDOM', numQuestions: 10, mode: 'exact', autoReissue: true, sentBy: adminName || 'Overview Sandbox',
  });
  if (!res.ok) { showToast(res.error, 'danger'); return; }

  con.innerHTML = '';
  for (const ln of (res.consoleLogs || [])) {
    con.innerHTML += colorizeLog(ln); con.scrollTop = con.scrollHeight;
    await new Promise(r => setTimeout(r, 35));
  }
  pill.className = 'pill pill-soft-green'; pill.textContent = `Traced ${res.tracedCentre}`;
  const np = res.newPaperResult;
  const rbox = document.getElementById('ov-sbx-result');
  rbox.style.display = 'block';
  rbox.innerHTML = `
    <div style="background:var(--green-soft); border:1.5px solid #A7F3D0; border-radius:12px; padding:13px 16px;" class="flex flex-wrap justify-between items-center gap-3">
      <div>
        <div class="text-xs font-bold" style="color:var(--green-dark);">&check; Isolated <span class="centre-name">${res.tracedCentreName} (${res.tracedCentre})</span> at Q#${res.isolatedAtStep}/${res.totalIterated}</div>
        <div class="text-xs text-sec mt-1">Assigned New Paper <strong class="mono" style="color:var(--blue);">${np.newPaperId}</strong> (0% Overlap, Diff ${np.avgDifficulty}, Status: ${np.status})</div>
      </div>
      <div class="flex gap-2">
        <button class="btn btn-soft btn-sm" onclick="openPaperModal('${np.centre}')">Inspect 90 Qs</button>
        <button class="btn btn-primary btn-sm" onclick="sendPaperDirect('${np.centre}')">Send Paper</button>
      </div>
    </div>`;
  await syncAllUI();
  showToast(`Traced ${res.tracedCentreName} & assigned ${np.newPaperId}!`, 'success');
}

function handleDroppedLeakFile(ev) {
  ev.preventDefault();
  document.getElementById('ov-dropzone').classList.remove('dragover');
  const file = ev.dataTransfer.files[0];
  if (file) traceUploadedTxt(file);
}
function handleSelectedLeakFile(input) {
  if (input.files[0]) traceUploadedTxt(input.files[0]);
}
function traceUploadedTxt(file) {
  const reader = new FileReader();
  reader.onload = async () => {
    switchPanel('sandbox');
    document.getElementById('sbx-custom-input').value = reader.result;
    await runFullSandbox();
  };
  reader.readAsText(file);
}

async function runFullSandbox() {
  const btn = document.getElementById('sbx-run-btn');
  const pill = document.getElementById('sbx-status-pill');
  btn.disabled = true; btn.textContent = 'Iterating Questions...';
  pill.className = 'pill pill-soft-amber'; pill.textContent = 'Running...';

  const res = await api('/api/sandbox/trace_and_reissue', 'POST', {
    sourceCentre: document.getElementById('sbx-centre-select').value,
    numQuestions: Number(document.getElementById('sbx-count-select').value),
    mode: document.getElementById('sbx-mode-select').value,
    customText: document.getElementById('sbx-custom-input').value.trim() || null,
    autoReissue: document.getElementById('sbx-auto-reissue').checked,
    sentBy: adminName || 'Admin Sandbox',
  });
  btn.disabled = false; btn.textContent = '▶ Start Sandbox Trace';
  if (!res.ok) { pill.className = 'pill pill-soft-red'; showToast(res.error, 'danger'); return; }
  pill.className = 'pill pill-soft-green'; pill.textContent = `${res.sandboxId} Complete`;

  const con = document.getElementById('sbx-console-out');
  const tbody = document.getElementById('sbx-steps-tbody');
  document.getElementById('sbx-steps-wrap').style.display = 'block';
  con.innerHTML = ''; tbody.innerHTML = '';
  for (const ln of (res.consoleLogs || [])) con.innerHTML += colorizeLog(ln);
  con.scrollTop = con.scrollHeight;

  for (const s of (res.iterationSteps || [])) {
    const b = s.status==='ISOLATED_EXACT' ? '<span class="pill pill-soft-green">ISOLATED</span>'
      : (s.status==='NARROWING' ? '<span class="pill pill-soft-blue">NARROWING</span>' : '<span class="pill pill-soft-red">UNMATCHED</span>');
    tbody.innerHTML += `<tr><td class="mono font-bold text-xs">Q#${s.step}</td><td class="text-xs" style="max-width:280px;">${s.leakedSnippet}</td>
      <td class="mono font-bold text-xs">${s.matchedQid}</td><td class="mono text-xs">${s.matchMethod} (${(s.similarity*100).toFixed(0)}%)</td>
      <td class="mono text-xs">${s.centresWithQuestion}/500</td><td class="mono font-bold text-xs" style="color:${s.remainingExactCentres===1?'#059669':'#0F4CFE'};">${s.remainingExactCentres}</td>
      <td><span class="centre-name text-xs">${s.topSuspectName}</span> <span class="mono text-xs text-muted">(${s.topSuspectCentre})</span></td><td>${b}</td></tr>`;
  }
  document.getElementById('sbx-progress-meta').textContent = `${res.sandboxId} • ${res.matchedCount}/${res.totalIterated} matched • ${res.sandboxPath}/sandbox_report.json`;

  const verdict = document.getElementById('sbx-verdict-box');
  verdict.style.display = 'block';
  if (res.isHoax) { verdict.innerHTML = `<div style="background:var(--amber-soft); border-radius:12px; padding:14px;" class="text-sm"><strong>Hoax Rejected:</strong> ${res.message}</div>`; return; }

  const np = res.newPaperResult;
  verdict.innerHTML = `
    <div style="background:var(--green-soft); border:1.5px solid #A7F3D0; border-radius:14px; padding:16px;">
      <div class="flex flex-wrap justify-between items-center gap-2 mb-2">
        <div class="pill-row">
          <span class="pill pill-soft-red">LEAKED CENTRE IDENTIFIED</span>
          ${res.isolatedAtStep ? `<span class="pill pill-solid-blue">Isolated at Q#${res.isolatedAtStep}/${res.totalIterated}</span>` : ''}
        </div>
        <span class="mono text-xs font-bold" style="color:var(--green-dark);">Confidence: ${res.confidence}%</span>
      </div>
      <div class="centre-name-lg" style="font-size:19px;">${res.tracedCentreName} (${res.tracedCentre})</div>
      ${np && np.ok ? `
        <div class="strip-row mt-3" style="box-shadow:none; border:1px solid var(--blue-border);">
          <div>
            <div class="text-sm font-bold">Old <span class="mono" style="text-decoration:line-through; color:var(--red);">${np.oldPaperId}</span> &rarr; New <span class="mono" style="color:var(--blue);">${np.newPaperId} (V${np.version})</span></div>
            <div class="text-xs text-sec mt-1">Quarantined: <strong>${np.quarantinedCount} Qs</strong> &bull; Overlap: <strong style="color:var(--green-dark);">0%</strong> &bull; Diff: <strong>${np.avgDifficulty}</strong> &bull; Slot: <strong class="mono">${np.newSlotLabel}</strong></div>
          </div>
          <div class="flex gap-2">
            <button class="btn btn-soft btn-sm" onclick="openPaperModal('${np.centre}')">Inspect 90 Qs</button>
            <button class="btn btn-primary btn-sm" onclick="sendPaperDirect('${np.centre}')">Send Paper</button>
          </div>
        </div>` : ''}
    </div>`;
  await syncAllUI();
}

/* ===== DISPATCH, SECURITY & ACTIONS ===== */
async function renderDispatchPreview() {
  const centre = document.getElementById('disp-centre-select')?.value || 'CENTRE-001';
  const res = await api('/api/scheduler?centre=' + encodeURIComponent(centre));
  if (!res.ok) return;
  const w = res.window;
  document.getElementById('disp-status-box').innerHTML = `
    <div class="flex justify-between items-center flex-wrap gap-2">
      <span class="centre-name">${res.centreName} (${res.centre})</span>
      <div class="pill-row">
        <span class="pill ${res.paperStatus==='SENT_TO_CENTRE'?'pill-soft-green':'pill-soft-amber'}">${res.paperStatus}</span>
        <span class="pill pill-soft-blue">${w.state}</span>
      </div>
    </div>
    <div class="text-sec mt-2">Paper: <strong class="mono">${res.paperId} (V${res.version})</strong> &bull; Diff: <strong>${res.avgDifficulty}</strong> &bull; Slot: <strong class="mono">${w.startLabel} – ${w.endLabel}</strong></div>`;
  document.getElementById('off-centre-title').textContent = `${res.centreName} (${res.centre})`;
  document.getElementById('off-channel-badge').textContent = res.offline ? 'Offline QR (20%)' : 'Online';
  document.getElementById('off-bytes-badge').textContent = res.quorumMet ? `${res.payloadBytes} / 200 B` : 'Locked (3/4)';
  document.getElementById('off-payload-input').value = res.payload;
  document.getElementById('off-qr-box').innerHTML = res.qrSvg;
  document.getElementById('off-qr-title').textContent = `${res.paperId} (V${res.version})`;
  document.getElementById('off-qr-hash').textContent = res.commitHash;
}

async function adminAssignAndSend(isCounter) {
  const centre = document.getElementById('disp-centre-select').value || 'CENTRE-001';
  const slotVal = document.getElementById('disp-slot-select').value;
  const res = await api('/api/admin/assign_send', 'POST', {
    centre,
    generateFresh: isCounter || document.getElementById('disp-fresh-paper').checked,
    offsetMinutes: slotVal === 'KEEP' ? null : Number(slotVal),
    actionType: isCounter ? 'COUNTER_LEAK_REISSUE_SEND' : 'ASSIGN_AND_SEND',
    sentBy: adminName || 'Admin Trustee',
  });
  if (!res.ok) { showToast(res.error, 'danger'); return; }
  await syncAllUI(); showToast(res.message, 'success');
}

async function sendPaperDirect(centre) {
  const res = await api('/api/admin/assign_send', 'POST', {
    centre, generateFresh: false, offsetMinutes: 0, actionType: 'ASSIGN_AND_SEND', sentBy: adminName || 'Admin Trustee',
  });
  if (!res.ok) { showToast(res.error, 'danger'); return; }
  await syncAllUI(); showToast(res.message, 'success');
}

async function quickAuthorizeAndDispatch() {
  await api('/api/trustee/quick3', 'POST', {});
  const res = await api('/api/paper/dispatch', 'POST', { sentBy: adminName || 'Trustee Quorum' });
  await syncAllUI();
  showToast(res.ok ? '3/4 Trustees authorized & all 500 papers dispatched!' : res.error, res.ok ? 'success' : 'danger');
}

async function bulkDispatchAll() {
  const res = await api('/api/paper/dispatch', 'POST', { sentBy: adminName || 'Trustee Quorum' });
  if (!res.ok) { showToast(res.error, 'danger'); return; }
  await syncAllUI(); showToast(res.message, 'success');
}

async function counterLeakCentre(centre) {
  const res = await api('/api/leak/reissue', 'POST', { centre, qids: null, sentBy: adminName || 'Admin Counter-Leak' });
  if (!res.ok) { showToast(res.error, 'danger'); return; }
  await syncAllUI(); showToast(`Countered leak at ${res.centreName}: Assigned ${res.newPaperId} (0% overlap)!`, 'success');
}

function copyOfflinePayload() {
  const el = document.getElementById('off-payload-input'); el.select(); document.execCommand('copy');
  showToast('Compact <=200B payload copied!', 'success');
}

async function downloadCentreTxt(centre) {
  const res = await api('/api/paper/download_txt', 'POST', { centre });
  if (!res.ok) { showToast(res.error, 'danger'); return; }
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([res.content], { type: 'text/plain;charset=utf-8' }));
  a.download = `${centre}_${res.paperId}.txt`; a.click();
  showToast(`Exported ${res.filename}!`, 'success');
}

async function openPaperModal(centre) {
  const res = await api('/api/paper?centre=' + encodeURIComponent(centre)); if (!res.ok) return;
  document.getElementById('modal-centre-title').textContent = `${res.centreName} (${res.centre})`;
  document.getElementById('modal-paper-meta').textContent = `${res.paperId} (V${res.version}) • Status: ${res.status} • Equal Diff: ${res.avgDifficulty} • Hash: ${res.commitHash}`;
  document.getElementById('modal-tbody').innerHTML = res.questions.map((q, i) => `
    <tr><td class="text-xs text-muted">${i+1}</td><td class="mono font-bold text-xs">${q.id}</td><td class="text-xs">${q.topic}</td>
    <td class="mono text-xs">${q.setter}</td><td><span class="pill pill-soft-blue" style="padding:2px 8px; font-size:11px;">${q.tier} (${q.difficulty})</span></td><td class="text-xs">${q.question}</td></tr>`).join('');
  document.getElementById('paper-modal').classList.add('open');
}
function closePaperModal() { document.getElementById('paper-modal').classList.remove('open'); }

async function authorizeTrustee(name) { const res = await api('/api/trustee/authorize','POST',{name, password:document.getElementById('tpw-'+name).value}); if(!res.ok){showToast(res.error,'danger');return;} await syncAllUI(); showToast(res.message,'success'); }
async function revokeTrustee(name) { await api('/api/trustee/revoke','POST',{name}); await syncAllUI(); }
async function quickAuthorizeThree() { const res = await api('/api/trustee/quick3','POST',{}); await syncAllUI(); showToast(res.message,'success'); }
async function fillMemberDemo() { document.getElementById('mg-pw1').value='ck7007'; document.getElementById('mg-pw2').value='ks9009'; document.getElementById('mg-pw3').value='ui1080'; await verifyMemberGate(); }
async function verifyMemberGate() {
  const res = await api('/api/centre/member_login','POST',{center:document.getElementById('mg-center').value, pw1:document.getElementById('mg-pw1').value, pw2:document.getElementById('mg-pw2').value, pw3:document.getElementById('mg-pw3').value});
  const fb = document.getElementById('mg-feedback'), b = document.getElementById('member-gate-badge'), ob = document.getElementById('ov-mg-pill');
  if(!res.ok){fb.style.color='#EF4444'; fb.textContent=res.error; b.className='pill pill-soft-red'; b.textContent='Denied'; return;}
  fb.style.color='#059669'; fb.textContent=res.message; b.className='pill pill-soft-green'; b.textContent=`Unlocked: ${res.centerName}`;
  if(ob){ob.className='pill pill-soft-green'; ob.textContent='Unlocked';}
  showToast(res.message,'success');
}
async function pingPortalMonitor(pingNet=false) {
  const res = await api('/api/portal/monitor?ping='+(pingNet?'1':'0')); if(!res.ok) return;
  const b = document.getElementById('pm-state-badge'); b.textContent = res.state;
  b.className = 'pill '+(res.state==='OPEN'?'pill-soft-green':(res.state==='NOT_OPEN_YET'?'pill-soft-amber':'pill-soft-red'));
  document.getElementById('pm-url').value = res.url;
  const st = document.getElementById('pm-start'); if(st && !st.value) st.value = res.startInput;
  document.getElementById('pm-log').textContent = res.statusLine;
}
async function savePortalMonitorConfig() {
  const res = await api('/api/portal/monitor_config','POST',{url:document.getElementById('pm-url').value, startInput:document.getElementById('pm-start').value});
  if(!res.ok){showToast(res.error,'danger');return;} await pingPortalMonitor(false); showToast('Monitor updated!','success');
}
async function rebuildSqliteBank() { showToast('Rebuilding 3,000 Qs & 500 centres...','info'); const res = await api('/api/admin/rebuild','POST',{}); await syncAllUI(); showToast(res.message,'success'); }

/* ===== STUDENT PORTAL ===== */
async function handleStudentLogin() {
  const res = await api('/api/student/login','POST',{name:document.getElementById('stu-login-name').value, password:document.getElementById('stu-login-pw').value, centre:document.getElementById('stu-login-centre').value});
  const err = document.getElementById('stu-login-err');
  if(!res.ok){err.textContent=res.error; err.style.display='block'; return;}
  err.style.display='none'; studentToken = res.token; currentQIndex = 0;
  document.getElementById('student-login-gate').style.display='none';
  document.getElementById('student-dashboard').style.display='flex';
  await refreshStudentDashboard(); showToast(`Welcome to Examination Portal, ${res.name}!`,'success');
}
function handleStudentLogout() { studentToken=null; studentData=null; document.getElementById('student-dashboard').style.display='none'; document.getElementById('student-login-gate').style.display='block'; }
async function refreshStudentDashboard() {
  if(!studentToken) return;
  const res = await api('/api/student/state?token='+encodeURIComponent(studentToken)); if(!res.ok) return;
  studentData = res; const w = res.window;
  document.getElementById('stu-centre-banner').textContent = `${res.centreName} (${res.centre})`;
  document.getElementById('stu-name-disp').textContent = res.name;
  document.getElementById('stu-paper-disp').textContent = `${res.paperId} (V${res.version})`;
  document.getElementById('stu-slot-disp').textContent = `${w.startLabel} – ${w.endLabel}`;

  const rBox = document.getElementById('stu-reschedule-notice');
  if(res.rescheduleNote){rBox.style.display='block'; document.getElementById('stu-resched-badge').textContent=res.paperId; document.getElementById('stu-resched-text').textContent=res.rescheduleNote;} else {rBox.style.display='none';}

  const lockEl=document.getElementById('stu-lock-screen'), examEl=document.getElementById('stu-exam-interface'), subEl=document.getElementById('stu-submitted-box');
  if(res.submitted){lockEl.style.display='none'; examEl.style.display='none'; subEl.style.display='block'; document.getElementById('stu-submit-summary').textContent=res.submitSummary; document.getElementById('stu-timer-val').textContent='SUBMITTED'; return;}
  subEl.style.display='none';

  if(res.quorumCount < 3 || res.paperStatus !== 'SENT_TO_CENTRE'){
    lockEl.style.display='block'; examEl.style.display='none';
    document.getElementById('stu-lock-title').textContent = res.quorumCount < 3 ? 'Awaiting 3-of-4 Trustee Quorum' : 'Awaiting Admin Paper Dispatch';
    document.getElementById('stu-lock-desc').textContent = 'Papers unlock once at least 3 of 4 Trustees authorize AND the Admin Portal sends the paper to your centre.';
    document.getElementById('stu-lock-countdown').textContent = `Quorum: ${res.quorumCount}/4 • Status: ${res.paperStatus}`;
    document.getElementById('stu-timer-val').textContent='LOCKED'; return;
  }
  if(w.state === 'PRE'){
    lockEl.style.display='block'; examEl.style.display='none';
    document.getElementById('stu-lock-title').textContent='Paper Locked Before Allotted Slot';
    document.getElementById('stu-lock-desc').textContent=`Unlocks strictly at ${w.startLabel} for 3 hours.`;
    document.getElementById('stu-lock-countdown').textContent=`Unlocks in ${formatHMS(w.remainingMs)}`;
    document.getElementById('stu-timer-val').textContent='PRE-EXAM'; return;
  }
  if(w.state === 'EXPIRED'){
    lockEl.style.display='block'; examEl.style.display='none';
    document.getElementById('stu-lock-title').textContent='3-Hour Exam Window Closed';
    document.getElementById('stu-lock-desc').textContent=`Slot (${w.startLabel} – ${w.endLabel}) expired.`;
    document.getElementById('stu-lock-countdown').textContent='00:00:00'; document.getElementById('stu-timer-val').textContent='EXPIRED'; return;
  }
  lockEl.style.display='none'; examEl.style.display='grid';
  document.getElementById('stu-timer-val').textContent = formatHMS(w.remainingMs);
  renderExamQuestion();
}
function renderExamQuestion() {
  if(!studentData || !studentData.questions) return;
  const q = studentData.questions[currentQIndex];
  document.getElementById('exam-q-num').textContent = `Q ${currentQIndex+1} / 90`;
  document.getElementById('exam-q-topic').textContent = q.topic;
  document.getElementById('exam-q-diff').textContent = `${q.tier} (${q.difficulty})`;
  document.getElementById('exam-q-id').textContent = q.id;
  document.getElementById('exam-q-stem').textContent = q.question;
  const letters=['A','B','C','D'], opts=[q.a,q.b,q.c,q.d], chosen=studentData.answers[q.id];
  document.getElementById('exam-options-wrap').innerHTML = opts.map((txt,i) => `
    <label class="option-row ${chosen===letters[i]?'selected':''}" onclick="selectExamOption('${q.id}','${letters[i]}')">
      <input type="radio" name="exam-opt" ${chosen===letters[i]?'checked':''} style="accent-color:#0F4CFE;">
      <span class="text-sm font-bold">${letters[i]}. ${txt}</span></label>`).join('');
  const c = Object.keys(studentData.answers).length;
  document.getElementById('exam-answered-count').textContent = `${c} / 90`;
  document.getElementById('exam-progress-bar').style.width = `${(c/90)*100}%`;
  document.getElementById('exam-palette').innerHTML = studentData.questions.map((it,i) =>
    `<button class="${i===currentQIndex?'q-dot current':(studentData.answers[it.id]?'q-dot answered':'q-dot')}" onclick="currentQIndex=${i};renderExamQuestion();">${i+1}</button>`).join('');
}
async function selectExamOption(qid,letter){studentData.answers[qid]=letter; renderExamQuestion(); await api('/api/student/answer','POST',{token:studentToken,qid,letter});}
function moveExamQuestion(d){currentQIndex=Math.max(0,Math.min(89,currentQIndex+d)); renderExamQuestion();}
async function submitStudentExam(auto=false){if(!studentToken)return; await api('/api/student/submit','POST',{token:studentToken,auto}); await refreshStudentDashboard(); showToast('Submitted & saved to ghost_paper.db!','success');}

/* ===== MASTER SYNC ===== */
async function syncAllUI() {
  const st = await api('/api/state');
  const qOk = st.quorumCount >= 3;

  document.getElementById('nav-q-badge').textContent = `${st.quorumCount}/4`;
  document.getElementById('nav-q-badge').style.background = qOk ? '#16C768' : '#0F4CFE';
  document.getElementById('hdr-leak-dot').textContent = st.reissuedCount;
  document.getElementById('spot-sent-val').textContent = `${st.sentCentresCount} / 500`;
  document.getElementById('ov-quorum-big').textContent = `${st.quorumCount} / 4`;

  // Milestones card
  document.getElementById('ms-quorum-txt').textContent = `${st.quorumCount}/4`;
  document.getElementById('ms-quorum-bar').style.width = `${(st.quorumCount/4)*100}%`;
  document.getElementById('ms-bank-txt').textContent = `${st.activeBank.toLocaleString()}/3,000`;
  document.getElementById('ms-bank-bar').style.width = `${(st.activeBank/3000)*100}%`;
  document.getElementById('ms-sent-txt').textContent = `${st.sentCentresCount}/500`;
  document.getElementById('ms-sent-bar').style.width = `${(st.sentCentresCount/500)*100}%`;
  document.getElementById('chart-tooltip-pill').textContent = `${st.sentCentresCount} / 500 Sent`;
  document.getElementById('ov-audit-trend').innerHTML = `&#8599; ${st.reissuedCount} Countered`;

  // Populate ALL 500 centres into dropdowns once
  const opts = st.dropdownCentres.map(c => `<option value="${c.centre}">${c.centre} — ${c.centreName}${c.offline?' [OFFLINE]':''}</option>`).join('');
  for (const id of ['disp-centre-select', 'stu-login-centre']) {
    const el = document.getElementById(id);
    if (el && el.options.length === 0) el.innerHTML = opts;
  }
  const sbxSel = document.getElementById('sbx-centre-select');
  if (sbxSel && sbxSel.options.length <= 1) {
    sbxSel.innerHTML = '<option value="RANDOM">Blind Random Centre (Hidden — Any of 500)</option>' + opts;
  }

  // Latest Activity card on Overview
  const lat = document.getElementById('ov-latest-list');
  if (st.dispatchLog.length > 0) {
    lat.innerHTML = st.dispatchLog.slice(0, 3).map(d =>
      `<div class="flex justify-between gap-2"><span class="centre-name" style="overflow:hidden; text-overflow:ellipsis; white-space:nowrap;">${d.centre_name}</span><span class="mono text-muted">${d.paper_id}</span></div>`
    ).join('');
  }

  // Quorum UI
  document.getElementById('disp-quorum-badge').textContent = `Quorum: ${st.quorumCount} / 4 ${qOk?'✓ Ready':'Locked'}`;
  document.getElementById('disp-quorum-badge').className = 'pill ' + (qOk ? 'pill-soft-green' : 'pill-soft-amber');
  document.getElementById('btn-bulk-send-500').disabled = !qOk;
  document.getElementById('sec-dispatch-btn').disabled = !qOk;
  document.getElementById('quorum-count-text').textContent = st.quorumCount;
  document.getElementById('quorum-bar').style.width = `${(st.quorumCount/4)*100}%`;
  document.getElementById('quorum-status-text').textContent = qOk ? 'QUORUM MET (3/4+)' : 'LOCKED (NEED 3 OF 4)';

  document.getElementById('trustee-cards-grid').innerHTML = st.trustees.map(t => `
    <div style="background:${t.approved?'var(--green-soft)':'var(--blue-tint)'}; border:1.5px solid ${t.approved?'#A7F3D0':'var(--blue-border)'}; border-radius:14px; padding:14px;">
      <div class="flex justify-between items-center mb-2"><strong class="text-sm">${t.name}</strong><span class="pill ${t.approved?'pill-soft-green':'pill-soft-blue'}" style="padding:2px 8px; font-size:10.5px;">${t.approved?'✓ Signed':'Pending'}</span></div>
      ${t.approved
        ? `<button class="btn btn-ghost btn-sm w-full" onclick="revokeTrustee('${t.name}')">Revoke</button>`
        : `<div class="flex gap-2"><input id="tpw-${t.name}" class="input mono text-xs" placeholder="${t.name}${currentISTCode()}"><button class="btn btn-primary btn-sm" onclick="authorizeTrustee('${t.name}')">Sign</button></div>`}
    </div>`).join('');

  document.getElementById('dispatch-log-tbody').innerHTML = st.dispatchLog.length === 0
    ? `<tr><td colspan="7" class="text-xs text-muted" style="text-align:center; padding:16px;">No papers sent yet. Authorize 3/4 trustees and click "Assign &amp; Send Paper".</td></tr>`
    : st.dispatchLog.map(d => `<tr><td class="mono text-xs">${d.timestamp}</td><td><span class="centre-name">${d.centre_name}</span></td><td class="mono font-bold text-xs">${d.paper_id}</td>
      <td><span class="pill ${d.action_type.includes('COUNTER')?'pill-soft-red':'pill-soft-green'}" style="padding:2px 8px; font-size:10.5px;">${d.action_type}</span></td><td class="mono text-xs">${d.channel}</td><td class="mono text-xs">${d.payload_bytes}/200 B</td><td class="text-xs font-bold">${d.sent_by}</td></tr>`).join('');

  document.getElementById('admin-audit-tbody').innerHTML = st.auditLog.length === 0
    ? `<tr><td colspan="6" class="text-xs text-muted" style="text-align:center; padding:16px;">No leaks countered yet.</td></tr>`
    : st.auditLog.map(a => `<tr><td class="mono text-xs">${a.timestamp}</td><td><span class="centre-name">${a.centre_name}</span></td><td class="mono text-xs">${a.old_paper_id} &rarr; <strong style="color:var(--blue);">${a.new_paper_id}</strong></td>
      <td><span class="pill pill-soft-red" style="padding:2px 8px; font-size:10.5px;">${a.quarantined_count} Qs</span></td><td class="mono text-xs font-bold">${a.new_release_time}</td><td class="mono text-xs">${a.payload_bytes}/200 B</td></tr>`).join('');

  await renderDispatchPreview();
  await renderCentresRegistry();
  await pingPortalMonitor(false);
  if (studentToken) await refreshStudentDashboard();
}

function tickClock() {
  const now = new Date();
  const utcMs = now.getTime() + (now.getTimezoneOffset() * 60000);
  const ist = new Date(utcMs + (5.5 * 3600000));
  document.getElementById('hdr-live-clock').textContent =
    `${String(ist.getHours()).padStart(2,'0')}:${String(ist.getMinutes()).padStart(2,'0')}:${String(ist.getSeconds()).padStart(2,'0')}`;
  updateAdminPwHint();
  if (studentData && !studentData.submitted && studentData.window && studentData.window.remainingMs > 0) {
    studentData.window.remainingMs = Math.max(0, studentData.window.remainingMs - 1000);
    if (studentData.window.state === 'ACTIVE') {
      document.getElementById('stu-timer-val').textContent = formatHMS(studentData.window.remainingMs);
      if (studentData.window.remainingMs === 0) submitStudentExam(true);
    } else if (studentData.window.state === 'PRE') {
      document.getElementById('stu-lock-countdown').textContent = `Unlocks in ${formatHMS(studentData.window.remainingMs)}`;
      if (studentData.window.remainingMs === 0) refreshStudentDashboard();
    }
  }
}

window.addEventListener('DOMContentLoaded', async () => {
  await syncAllUI();
  tickClock();
  setInterval(tickClock, 1000);
});
</script>
</body>
</html>
"""

# ==============================================================================
# 7. HTTP SERVER & REST API ROUTER
# ==============================================================================
def make_handler():
    html_bytes = HTML_UI.encode("utf-8")

    class GhostPaperHandler(BaseHTTPRequestHandler):
        def log_message(self, fmt, *args):
            print(f"[GhostPaper-SQLite] {self.address_string()} - {fmt % args}")

        def _json(self, data: dict, status: int = 200):
            raw = json.dumps(data).encode("utf-8")
            self.send_response(status)
            self.send_header("Content-Type", "application/json; charset=utf-8")
            self.send_header("Content-Length", str(len(raw)))
            self.send_header("Cache-Control", "no-store")
            self.end_headers()
            self.wfile.write(raw)

        def _body(self) -> dict:
            n = int(self.headers.get("Content-Length", "0"))
            return json.loads(self.rfile.read(n).decode("utf-8")) if n > 0 else {}

        def do_GET(self):
            parsed = urlparse(self.path)
            path = parsed.path
            qs = parse_qs(parsed.query)

            if path in ("/", "/index.html"):
                self.send_response(200)
                self.send_header("Content-Type", "text/html; charset=utf-8")
                self.send_header("Content-Length", str(len(html_bytes)))
                self.send_header("Cache-Control", "no-cache, no-store, must-revalidate")
                self.send_header("Pragma", "no-cache")
                self.send_header("Expires", "0")
                self.end_headers()
                self.wfile.write(html_bytes)
                return

            if path == "/api/state":
                with DB_LOCK, connect() as db:
                    q_active = db.execute("SELECT COUNT(*) FROM questions WHERE status='ACTIVE'").fetchone()[0]
                    q_quar = db.execute("SELECT COUNT(*) FROM questions WHERE status='QUARANTINED'").fetchone()[0]
                    approved_set = {r["trustee"] for r in db.execute("SELECT trustee FROM global_quorum").fetchall()}
                    sent_cnt = db.execute(
                        """
                        SELECT COUNT(*) FROM papers p
                        INNER JOIN (SELECT centre, MAX(version) AS mv FROM papers GROUP BY centre) l
                        ON p.centre=l.centre AND p.version=l.mv
                        WHERE p.status='SENT_TO_CENTRE'
                        """
                    ).fetchone()[0]
                    audit = [dict(r) for r in db.execute("SELECT * FROM audit_log ORDER BY id DESC LIMIT 30").fetchall()]
                    dispatches = [dict(r) for r in db.execute("SELECT * FROM dispatch_log ORDER BY id DESC LIMIT 30").fetchall()]
                    all_latest = db.execute(
                        """
                        SELECT p.centre, p.centre_name, p.offline
                        FROM papers p
                        INNER JOIN (SELECT centre, MAX(version) AS mv FROM papers GROUP BY centre) l
                        ON p.centre = l.centre AND p.version = l.mv
                        ORDER BY p.centre ASC
                        """
                    ).fetchall()
                    dropdown = [
                        {"centre": r["centre"], "centreName": r["centre_name"], "offline": bool(r["offline"])}
                        for r in all_latest
                    ]
                return self._json({
                    "ok": True,
                    "activeBank": q_active,
                    "quarantinedBank": q_quar,
                    "sentCentresCount": sent_cnt,
                    "reissuedCount": len(audit),
                    "trustees": [{"name": t, "approved": t in approved_set} for t in TRUSTEES],
                    "quorumCount": len(approved_set),
                    "auditLog": audit,
                    "dispatchLog": dispatches,
                    "sandboxHistory": SANDBOX_HISTORY,
                    "dropdownCentres": dropdown,
                })

            if path == "/api/scheduler":
                centre = qs.get("centre", ["CENTRE-001"])[0]
                with DB_LOCK, connect() as db:
                    p = get_active_paper_for_centre(db, centre)
                    q_count = db.execute("SELECT COUNT(*) FROM global_quorum").fetchone()[0]
                if not p:
                    return self._json({"ok": False, "error": "Centre not found"}, 404)
                pl = build_offline_payload(p, q_count)
                return self._json({
                    "ok": True,
                    "centre": p["centre"],
                    "centreName": p["centre_name"],
                    "offline": bool(p["offline"]),
                    "paperId": p["paper_id"],
                    "version": p["version"],
                    "paperStatus": p["status"],
                    "avgDifficulty": p["avg_difficulty"],
                    "commitHash": p["commit_hash"],
                    "window": get_window_state(p["release_time"]),
                    **pl,
                })

            if path == "/api/registry":
                q = (qs.get("q", [""])[0]).strip().lower()
                flt = qs.get("filter", ["all"])[0]
                page = max(1, int(qs.get("page", ["1"])[0] or "1"))
                per_page = max(1, min(500, int(qs.get("per_page", ["50"])[0] or "50")))
                with DB_LOCK, connect() as db:
                    rows = db.execute(
                        """
                        SELECT p.* FROM papers p
                        INNER JOIN (SELECT centre, MAX(version) AS mv FROM papers GROUP BY centre) latest
                        ON p.centre = latest.centre AND p.version = latest.mv
                        ORDER BY p.centre ASC
                        """
                    ).fetchall()
                counts = {
                    "all": len(rows),
                    "online": sum(1 for r in rows if not r["offline"]),
                    "offline": sum(1 for r in rows if r["offline"]),
                    "sent": sum(1 for r in rows if r["status"] == "SENT_TO_CENTRE"),
                    "reissued": sum(1 for r in rows if r["version"] > 1),
                    "locked": sum(1 for r in rows if r["status"] != "SENT_TO_CENTRE"),
                }
                filtered = []
                for p in rows:
                    if flt == "online" and p["offline"]:
                        continue
                    if flt == "offline" and not p["offline"]:
                        continue
                    if flt == "sent" and p["status"] != "SENT_TO_CENTRE":
                        continue
                    if flt == "reissued" and p["version"] <= 1:
                        continue
                    if flt == "locked" and p["status"] == "SENT_TO_CENTRE":
                        continue
                    if q and q not in p["centre"].lower() and q not in p["centre_name"].lower() and q not in p["paper_id"].lower():
                        continue
                    filtered.append(p)

                total_matched = len(filtered)
                total_pages = max(1, (total_matched + per_page - 1) // per_page)
                page = min(page, total_pages)
                start_i = (page - 1) * per_page
                page_rows = filtered[start_i : start_i + per_page]

                out = []
                for p in page_rows:
                    w = get_window_state(p["release_time"])
                    out.append({
                        "centre": p["centre"],
                        "centreName": p["centre_name"],
                        "offline": bool(p["offline"]),
                        "paperId": p["paper_id"],
                        "version": p["version"],
                        "paperStatus": p["status"],
                        "avgDifficulty": p["avg_difficulty"],
                        "commitHash": p["commit_hash"],
                        "slotLabel": f"{w['startLabel']} – {w['endLabel']}",
                        "windowState": w["state"],
                    })
                return self._json({
                    "ok": True,
                    "centres": out,
                    "page": page,
                    "perPage": per_page,
                    "totalMatched": total_matched,
                    "totalPages": total_pages,
                    "counts": counts,
                })

            if path == "/api/paper":
                centre = qs.get("centre", ["CENTRE-001"])[0]
                with DB_LOCK, connect() as db:
                    p = get_active_paper_for_centre(db, centre)
                    if not p:
                        return self._json({"ok": False, "error": "Not found"}, 404)
                    qs_rows = db.execute(
                        """
                        SELECT q.id, q.topic, q.setter, q.difficulty, q.question
                        FROM questions q JOIN paper_questions pq ON q.id = pq.question_id
                        WHERE pq.paper_id = ?
                        """,
                        (p["paper_id"],),
                    ).fetchall()
                return self._json({
                    "ok": True,
                    "centre": p["centre"],
                    "centreName": p["centre_name"],
                    "paperId": p["paper_id"],
                    "version": p["version"],
                    "status": p["status"],
                    "avgDifficulty": p["avg_difficulty"],
                    "commitHash": p["commit_hash"],
                    "questions": [{**dict(r), "tier": diff_tier(r["difficulty"])} for r in qs_rows],
                })

            if path == "/api/leak/demo":
                return self._json(get_demo_leak_text(qs.get("scenario", ["partial"])[0]))

            if path == "/api/portal/monitor":
                return self._json(check_portal_monitor(ping_network=(qs.get("ping", ["0"])[0] == "1")))

            if path == "/api/student/state":
                token = qs.get("token", [""])[0]
                sess = STUDENT_SESSIONS.get(token)
                if not sess:
                    return self._json({"ok": False, "error": "Invalid session"}, 401)
                with DB_LOCK, connect() as db:
                    p = get_active_paper_for_centre(db, sess["centre"])
                    q_count = db.execute("SELECT COUNT(*) FROM global_quorum").fetchone()[0]
                    win = get_window_state(p["release_time"])
                    unlocked = (
                        q_count >= QUORUM_REQUIRED
                        and p["status"] == "SENT_TO_CENTRE"
                        and win["state"] == "ACTIVE"
                        and not sess["submitted"]
                    )
                    questions = None
                    if unlocked:
                        q_rows = db.execute(
                            """
                            SELECT q.id, q.topic, q.difficulty, q.question, q.a, q.b, q.c, q.d
                            FROM questions q JOIN paper_questions pq ON q.id = pq.question_id
                            WHERE pq.paper_id = ?
                            """,
                            (p["paper_id"],),
                        ).fetchall()
                        questions = [{**dict(r), "tier": diff_tier(r["difficulty"])} for r in q_rows]
                return self._json({
                    "ok": True,
                    "name": sess["name"],
                    "centre": p["centre"],
                    "centreName": p["centre_name"],
                    "paperId": p["paper_id"],
                    "version": p["version"],
                    "paperStatus": p["status"],
                    "avgDifficulty": p["avg_difficulty"],
                    "rescheduleNote": p["reschedule_note"],
                    "quorumCount": q_count,
                    "window": win,
                    "submitted": sess["submitted"],
                    "submitSummary": sess["submitSummary"],
                    "answers": sess["answers"],
                    "questions": questions,
                })

            self._json({"ok": False, "error": "Not found"}, 404)

        def do_POST(self):
            path = urlparse(self.path).path
            try:
                body = self._body()
            except Exception:
                return self._json({"ok": False, "error": "Invalid JSON"}, 400)

            if path == "/api/admin/login":
                name = (body.get("name") or "").strip()
                pw = (body.get("password") or "").strip()
                matched = ALLOWED_TEAM_LOWER.get(name.lower())
                key = matched or name.lower() or "unknown"
                fails = ADMIN_LOGIN_ATTEMPTS.get(key, 0)
                if fails >= MAX_LOGIN_ATTEMPTS:
                    return self._json({"ok": False, "error": f"Too many failed attempts ({MAX_LOGIN_ATTEMPTS}/{MAX_LOGIN_ATTEMPTS}). Access denied."}, 403)
                if not matched or not validate_trustee_password(matched, pw):
                    ADMIN_LOGIN_ATTEMPTS[key] = fails + 1
                    rem = max(0, MAX_LOGIN_ATTEMPTS - ADMIN_LOGIN_ATTEMPTS[key])
                    return self._json({"ok": False, "error": f"Invalid name or IST password (e.g. {matched or 'Aditya'}{current_time_str()}). Attempts left: {rem}"}, 401)
                ADMIN_LOGIN_ATTEMPTS[key] = 0
                tok = secrets.token_hex(16)
                ADMIN_SESSIONS[tok] = matched
                return self._json({"ok": True, "token": tok, "name": matched})

            if path == "/api/admin/assign_send":
                res = assign_and_send_paper_to_centre(
                    centre=body.get("centre", "CENTRE-001"),
                    sent_by=body.get("sentBy", "Admin Trustee"),
                    generate_fresh=bool(body.get("generateFresh", False)),
                    slot_offset_minutes=body.get("offsetMinutes"),
                    action_type=body.get("actionType", "ASSIGN_AND_SEND"),
                )
                return self._json(res, 200 if res["ok"] else 403)

            if path == "/api/centre/member_login":
                res = verify_centre_member_gate(body.get("center",""), body.get("pw1",""), body.get("pw2",""), body.get("pw3",""))
                return self._json(res, 200 if res["ok"] else 401)

            if path == "/api/portal/monitor_config":
                if body.get("url"):
                    PORTAL_MONITOR_CONFIG["url"] = body["url"].strip()
                if body.get("startInput"):
                    try:
                        PORTAL_MONITOR_CONFIG["start_ist"] = datetime.fromisoformat(body["startInput"]).replace(tzinfo=IST)
                    except ValueError:
                        return self._json({"ok": False, "error": "Invalid start datetime."}, 400)
                return self._json(check_portal_monitor(ping_network=False))

            if path == "/api/admin/rebuild":
                generate_question_bank()
                count = generate_all_papers()
                return self._json({"ok": True, "message": f"Rebuilt 3,000 questions & {count} balanced papers in {DB}!"})

            if path == "/api/trustee/authorize":
                name, pw = body.get("name", ""), body.get("password", "")
                if not validate_trustee_password(name, pw):
                    return self._json({"ok": False, "error": f"Invalid IST password for {name}."}, 401)
                ts = datetime.now(timezone.utc).isoformat()
                with DB_LOCK, connect() as db:
                    db.execute("INSERT OR REPLACE INTO global_quorum VALUES(?,?)", (name, ts))
                    db.execute(
                        "INSERT OR IGNORE INTO approvals(paper_id, trustee, approved_at) SELECT paper_id, ?, ? FROM papers WHERE status != 'COMPROMISED'",
                        (name, ts),
                    )
                return self._json({"ok": True, "message": f"{name} authorized release in ghost_paper.db!"})

            if path == "/api/trustee/revoke":
                name = body.get("name", "")
                with DB_LOCK, connect() as db:
                    db.execute("DELETE FROM global_quorum WHERE trustee=?", (name,))
                    db.execute("DELETE FROM approvals WHERE trustee=?", (name,))
                    if db.execute("SELECT COUNT(*) FROM global_quorum").fetchone()[0] < QUORUM_REQUIRED:
                        db.execute("UPDATE papers SET status='LOCKED' WHERE status='SENT_TO_CENTRE'")
                return self._json({"ok": True})

            if path == "/api/trustee/quick3":
                ts = datetime.now(timezone.utc).isoformat()
                with DB_LOCK, connect() as db:
                    for t in TRUSTEES[:3]:
                        db.execute("INSERT OR REPLACE INTO global_quorum VALUES(?,?)", (t, ts))
                        db.execute(
                            "INSERT OR IGNORE INTO approvals(paper_id, trustee, approved_at) SELECT paper_id, ?, ? FROM papers WHERE status != 'COMPROMISED'",
                            (t, ts),
                        )
                return self._json({"ok": True, "message": "3 of 4 Trustees (Gagan, Aditya, Rizwan) authorized! Ready to Assign & Send Papers."})

            if path == "/api/paper/dispatch":
                res = bulk_dispatch_all_centres(sent_by=body.get("sentBy", "Trustee Quorum"))
                return self._json(res, 200 if res["ok"] else 403)

            if path == "/api/schedule/preset":
                centre = body.get("centre", "CENTRE-001")
                new_t = (datetime.now(timezone.utc) + timedelta(minutes=int(body.get("offsetMinutes", 0)))).isoformat()
                with DB_LOCK, connect() as db:
                    p = get_active_paper_for_centre(db, centre)
                    if p:
                        db.execute("UPDATE papers SET release_time=? WHERE paper_id=?", (new_t, p["paper_id"]))
                return self._json({"ok": True, "message": f"Updated 3-hour slot for {centre}!"})

            if path == "/api/paper/download_txt":
                res = export_centre_paper_txt(body.get("centre", "CENTRE-001"))
                return self._json(res, 200 if res["ok"] else 403)

            if path == "/api/leak/detect":
                return self._json(detect_leaked_text(body.get("text", "")))

            if path == "/api/leak/reissue":
                res = quarantine_reissue_and_reschedule(
                    body.get("centre", "CENTRE-001"),
                    leaked_qids=body.get("qids"),
                    sent_by=body.get("sentBy", "Admin Counter-Leak"),
                    send_immediately=True,
                )
                return self._json(res, 200 if res["ok"] else 400)

            if path == "/api/sandbox/trace_and_reissue":
                res = run_sandbox_leak_trace_and_reissue(
                    source_centre=body.get("sourceCentre", "RANDOM"),
                    num_questions=int(body.get("numQuestions", 10)),
                    mode=body.get("mode", "exact"),
                    custom_text=body.get("customText"),
                    auto_reissue=bool(body.get("autoReissue", True)),
                    sent_by=body.get("sentBy", "Sandbox Auto-Responder"),
                )
                return self._json(res, 200 if res["ok"] else 400)

            if path == "/api/student/login":
                name = (body.get("name") or "").strip()
                pw = (body.get("password") or "").strip()
                centre = body.get("centre", "CENTRE-001")
                if not name or not validate_student_password(name, pw):
                    return self._json({"ok": False, "error": f"Invalid password. Must be Name + any number (e.g. {name or 'Rahul'}101)."}, 401)
                tok = secrets.token_hex(16)
                STUDENT_SESSIONS[tok] = {"name": name, "centre": centre, "answers": {}, "submitted": False, "submitSummary": ""}
                return self._json({"ok": True, "token": tok, "name": name})

            if path == "/api/student/answer":
                sess = STUDENT_SESSIONS.get(body.get("token", ""))
                if not sess or sess["submitted"]:
                    return self._json({"ok": False, "error": "Session closed"}, 403)
                sess["answers"][body.get("qid")] = body.get("letter")
                return self._json({"ok": True})

            if path == "/api/student/submit":
                sess = STUDENT_SESSIONS.get(body.get("token", ""))
                if not sess:
                    return self._json({"ok": False, "error": "Invalid session"}, 401)
                with DB_LOCK, connect() as db:
                    p = get_active_paper_for_centre(db, sess["centre"])
                    q_ans = {
                        r["id"]: r["answer"]
                        for r in db.execute(
                            "SELECT q.id, q.answer FROM questions q JOIN paper_questions pq ON q.id=pq.question_id WHERE pq.paper_id=?",
                            (p["paper_id"],),
                        ).fetchall()
                    }
                    score = sum(1 for qid, ans in sess["answers"].items() if q_ans.get(qid) == ans)
                    db.execute(
                        "INSERT INTO submissions(student_name, centre, paper_id, answered_count, score, submitted_at) VALUES(?,?,?,?,?,?)",
                        (sess["name"], sess["centre"], p["paper_id"], len(sess["answers"]), score, datetime.now(timezone.utc).isoformat()),
                    )
                sess["submitted"] = True
                sess["submitSummary"] = f"Candidate {sess['name']} answered {len(sess['answers'])}/90 (Score: {score}/90) for {p['centre_name']} ({p['paper_id']})."
                return self._json({"ok": True, "submitSummary": sess["submitSummary"]})

            self._json({"ok": False, "error": "Not found"}, 404)

    return GhostPaperHandler


# ==============================================================================
# 8. CLI MODE (--cli) & 3-MEMBER PORTAL MONITOR (--portal)
# ==============================================================================
def run_cli():
    initialize()
    while True:
        print(
            "\n=================================================\n"
            "  EXAM CONTROL PANEL — CLI MODE (ghost_paper.db)\n"
            "=================================================\n"
            "1. Generate 3,000 Questions (SQLite)\n"
            "2. Generate 500 Balanced Papers (SQLite)\n"
            "3. Authorize Trustees (3-of-4 IST SHA-256)\n"
            "4. Admin: Assign & Send Paper to Centre\n"
            "5. Visible Sandbox: Iterate Leaked Qs -> Trace Centre -> Assign New Paper\n"
            "6. Counter Leak from TXT File & Send New Paper\n"
            "7. Export Centre Paper (.txt)\n"
            "8. Exit\n"
        )
        ch = input("Select option: ").strip()
        try:
            if ch == "1":
                print(f"{generate_question_bank()} questions generated.")
            elif ch == "2":
                print(f"{generate_all_papers()} balanced papers generated.")
            elif ch == "3":
                name = input(f"Trustee ({', '.join(TRUSTEES)}): ").strip()
                pw = input(f"Password (Name+IST, e.g. {name}{current_time_str()}): ").strip()
                if not validate_trustee_password(name, pw):
                    print("Invalid password!")
                    continue
                with DB_LOCK, connect() as db:
                    db.execute("INSERT OR REPLACE INTO global_quorum VALUES(?,?)", (name, datetime.now(timezone.utc).isoformat()))
                    cnt = db.execute("SELECT COUNT(*) FROM global_quorum").fetchone()[0]
                print(f"Approvals: {cnt}/4")
            elif ch == "4":
                c = input("Centre (e.g. CENTRE-001 or ALL): ").strip().upper()
                if c == "ALL":
                    print(bulk_dispatch_all_centres("CLI Admin"))
                else:
                    fresh = input("Generate fresh 0%-overlap paper? (y/n): ").lower() == "y"
                    print(assign_and_send_paper_to_centre(c, "CLI Admin", generate_fresh=fresh, slot_offset_minutes=0))
            elif ch == "5":
                c = input("Centre (blank=BLIND RANDOM): ").strip().upper() or "RANDOM"
                n = int(input("Questions to iterate (default 10): ").strip() or "10")
                res = run_sandbox_leak_trace_and_reissue(c, n, "exact", auto_reissue=True, sent_by="CLI Sandbox")
                for line in res.get("consoleLogs", []):
                    print(line)
            elif ch == "6":
                fn = input("Leaked TXT file: ").strip()
                with open(fn, encoding="utf-8") as f:
                    tr = detect_leaked_text(f.read())
                if tr.get("isHoax"):
                    print(tr["warning"])
                else:
                    top = tr["candidates"][0]["centre"]
                    print(quarantine_reissue_and_reschedule(top, tr["matchedQids"], sent_by="CLI Counter-Leak"))
            elif ch == "7":
                c = input("Centre (e.g. CENTRE-001): ").strip().upper()
                res = export_centre_paper_txt(c)
                print(res.get("filename") if res["ok"] else res["error"])
            elif ch == "8":
                break
        except Exception as exc:
            print("ERROR:", exc)


def run_portal_monitor():
    center = input("Enter center name: ").strip().upper()
    print(f"\nWELCOME TO {center} LOGIN PORTAL\n" + "-" * 40)
    res = verify_centre_member_gate(
        center,
        input("Enter member 1 password: ").strip(),
        input("Enter member 2 password: ").strip(),
        input("Enter member 3 password: ").strip(),
    )
    if not res["ok"]:
        print(res["error"])
        raise SystemExit(1)
    print(res["message"])

    attempts = MAX_LOGIN_ATTEMPTS
    logged = None
    while attempts > 0:
        nm = input("Name (Hemanth/Rizwan/Aditya/Gagan): ").strip()
        pw = input(f"Password (IST e.g. {nm or 'Aditya'}{current_time_str()}): ").strip()
        matched = ALLOWED_TEAM_LOWER.get(nm.lower())
        if matched and validate_trustee_password(matched, pw):
            logged = matched
            print(f"Access granted. Welcome, {matched}!")
            break
        attempts -= 1
        print(f"Invalid credentials. Attempts remaining: {attempts}")
    if not logged:
        raise SystemExit(1)

    try:
        while True:
            st = check_portal_monitor(ping_network=True)
            print(st["statusLine"])
            if st["state"] == "CLOSED":
                break
            time.sleep(10)
    except KeyboardInterrupt:
        print("\nPortal monitor stopped.")


def run_web_server():
    ensure_bootstrapped()
    host = os.environ.get("HOST", "0.0.0.0")
    port = int(os.environ.get("PORT", "5000"))
    server = ThreadingHTTPServer((host, port), make_handler())
    browser_host = "127.0.0.1" if host == "0.0.0.0" else host
    url = f"http://{browser_host}:{port}/?v={int(time.time())}"
    print("=" * 74)
    print("  EXAM CONTROL PANEL & EXAMINATION PORTAL (SQLite + Visible Sandbox v2)")
    print(f"  Database  : {os.path.abspath(DB)}")
    print(f"  Web App   : {url}")
    print(f"  Trustees  : Gagan, Aditya, Rizwan, Hemanth (IST e.g. Aditya{current_time_str()})")
    print("  3-Member  : ck7007, ks9009, ui1080 (All 3 distinct passcodes)")
    print("  Student   : Name + Any Number (e.g., Rahul / Rahul101)")
    print("  CLI Modes : python ghost_paper_app.py --cli  |  --portal")
    print("=" * 74)
    if os.environ.get("NO_BROWSER") != "1":
        threading.Timer(0.7, lambda: webbrowser.open(url)).start()
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print("\nStopping Exam Control Panel...")
        server.server_close()


if __name__ == "__main__":
    if "--cli" in sys.argv:
        run_cli()
    elif "--portal" in sys.argv:
        run_portal_monitor()
    else:
        run_web_server()
