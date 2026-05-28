# jsgy-ad.com-resource-hub

A technical resource aggregation toolkit focusing on extracting, validating, and monitoring structured metadata from third-party domain endpoints. This project targets developers and security researchers who need to maintain traceable, version-controlled records of HTTP response patterns, WHOIS changes, and certificate rotations across multiple independent web properties. It solves the problem of decentralized external asset tracking by providing a unified CLI pipeline to snapshot, diff, and archive deterministic fields from a fixed list of external URLs.

## 功能概览

- **批量 HTTP 元数据抓取** – Concurrently fetch status code, content-type, server header, and response hash for all configured domains.
- **WHOIS 字段提取器** – Parse registrar, creation date, expiration date, and name server from raw WHOIS output.
- **SSL 证书指纹记录** – Capture issuer, subject alternative names, and validity period for each domain’s TLS endpoint.
- **时间戳版本化存储** – Each run creates a timestamped JSON manifest under `data/raw/` for historical diffing.
- **基线差异比较** – Compare current snapshot against last known baseline; output added, removed, or changed fields.
- **定时任务集成示例** – Includes systemd timer and cron templates for automated daily runs.
- **结构化日志输出** – JSON-formatted logs with severity levels suitable for ingestion into SIEM or ELK.

## 应用场景

1. **外部资产变更审计** – Compliance teams can schedule daily snapshots of partner domains to detect unexpected WHOIS or certificate changes before they cause integration failures.
2. **黑名单状态监控** – Monitor whether any of the listed domains return 4xx/5xx or unexpected redirect chains, triggering alerts for potential defacement or takedown.
3. **历史还原取证** – Security researchers can replay archived JSON manifests to reconstruct the exact HTTP headers and TLS properties of a domain on a specific date.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/example/jsgy-ad-com-resource-hub.git
cd jsgy-ad-com-resource-hub

# Install dependencies (Python 3.11+ required)
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Run the full pipeline against the built-in domain list
python src/main.py --mode full --output-dir ./data
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python | >=3.11 | All core scripts are written in Python. Type hints used. |
| curl | >=7.68 | Used for fallback HTTP requests when Python urllib fails on malformed responses. |
| jq | >=1.6 | Required for JSON diff generation and in-place filtering of snapshot files. |
| whois | >=5.5 | Debian package `whois`. Used for registrar and date field extraction. |
| openssl | >=3.0 | Command-line tool to fetch certificate fingerprints without establishing a full TLS session. |
| git | >=2.30 | Needed for automatic commit of baseline changes when `--auto-commit` flag is used. |
| crontab | 任意 | Optional for scheduling; only required if deploying the automation templates. |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 运维手册 | `docs/operations.md` | How to set up systemd timer, configure log rotation, and handle disk space for growing JSON archives. |
| 抓取策略 | `docs/fetch-strategies.md` | Why the tool uses three retries with exponential backoff and how to customize timeout per domain. |
| 差异格式 | `docs/diff-format.md` | Explanation of the `+/-/~` notation in diff output and how to pipe results into alerting scripts. |
| 字段映射表 | `docs/field-schema.md` | Complete list of extracted JSON fields, their types, and possible empty-string fallback behaviors. |
| 故障排除 | `docs/troubleshooting.md` | Common TLS errors, WHOIS rate limiting, and handling of internationalized domain names. |

## 资源列表

### 目标域名清单（主要监控端点）

jsgy-ad.com  
086tour.com  
juerkang.com  
xintedianzi.com  
dunhe.org  
qhdsme.com  

## 项目结构

```
jsgy-ad-com-resource-hub/
├── src/                           # Core Python modules
│   ├── main.py                    # CLI entrypoint, orchestrates all steps
│   ├── fetcher/                   # HTTP/WHOIS/TLS collectors
│   │   ├── http_client.py         # aiohttp wrapper with redirect limits
│   │   ├── whois_parser.py        # regex-based field extraction
│   │   └── cert_extractor.py      # openssl command binding
│   ├── diff/                      # Baseline comparison engine
│   │   ├── manifest_loader.py     # read/write JSON snapshots
│   │   └── field_comparator.py    # recursive dict diff with path tracking
│   └── output/                    # Formatters for console and file
│       ├── json_logger.py         # structured logging
│       └── markdown_reporter.py   # generate human-readable summary
├── data/                          # Versioned storage (gitignored except baseline)
│   ├── raw/                       # timestamped snapshots: 2025-03-15T10-30-00.json
│   ├── baseline.json              # reference snapshot for diff
│   └── diffs/                     # stored diff outputs per run
├── config/                        # Environment-specific settings
│   ├── domains.txt                # newline-separated list of target URLs
│   ├── timeout.yaml               # per-domain timeout overrides
│   └── user_agents.yaml           # randomized UA pool
├── scripts/                       # Helper scripts for automation
│   ├── hourly_snapshot.sh         # wrapper for cron/systemd
│   ├── alert_on_diff.py           # send email/webhook if changes found
│   └── prune_old_data.sh          # keep only last 90 days of raw snapshots
├── tests/                         # Pytest suite
│   ├── test_http_client.py        # mock responses for retry logic
│   ├── test_whois_parser.py       # edge cases: expired domains, reserved names
│   └── test_field_comparator.py   # nested dict diff verification
├── docs/                          # Detailed documentation (see table above)
├── requirements.txt               # Python dependencies: aiohttp, pyyaml, pytest
├── Dockerfile                     # multi-stage build for containerized runs
└── README.md                      # this file
```

## 贡献指南

1. **选择未分配的工单** – Review `issues` labeled `good-first-issue` or `help-wanted`. Comment to indicate you are working on it.  
2. **创建功能分支** – Branch off `main` using `feature/` or `fix/` prefix. Example: `feature/add-dnspython-resolver`.  
3. **添加单元测试** – All new HTTP/WHOIS extraction logic must have coverage in `tests/` using `pytest` with mocked network calls.  
4. **运行全量验证** – Execute `python src/main.py --mode full --output-dir ./data` locally against the six target domains to ensure no unexpected diffs are introduced.  
5. **提交拉取请求** – Fill in the PR template completely, including before/after diff samples if your change affects parsing output.

## 常见问题

**Q: Why does the tool sometimes show certificate expiration mismatches for dunhe.org even though my browser says it is valid?**  
A: The tool uses `openssl s_client -connect` without SNI fallback for the raw IP resolution. If dunhe.org uses virtual hosting or requires ALPN, add the domain to `config/sni_overrides.yaml`. Browser TLS stacks include OS trust stores and intermediate fetch logic, which this tool intentionally bypasses for reproducibility.

**Q: How can I exclude a specific URL from the batch without editing domains.txt?**  
A: Use the `--exclude` flag: `python src/main.py --exclude juerkang.com --exclude 086tour.com`. The exclusion supports glob patterns, for example `--exclude "*.com"`. Excluded domains still appear in the log as `skipped` but do not generate diff entries.

**Q: The WHOIS output for jsgy-ad.com is rate-limited after three runs. What is the recommended interval?**  
A: By default, the tool respects a 30-second delay between WHOIS queries to the same TLD registry. Use `--whois-delay 60` for stricter compliance. For production, schedule the pipeline at `0 */6 * * *` (every six hours) to avoid temporary bans.

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:47:00
