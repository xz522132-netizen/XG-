baseline-xg-suite/
├── public/
│   ├── index.html                  # 合并后的单文件控制台（5 个 Tab + XG 加密聊天室）
│   └── assets/
│       ├── logo-xg.png
│       └── banner_640x360.jpg
├── supabase/
│   └── migrations/
│       ├── 001_xg_dead_drops.sql   # 前文离线密文信箱表、RLS、consume RPC、pg_cron
│       └── 002_baseline_ops.sql    # 监控地址、加密链接元数据、匿名 inline 指标表
├── src/
│   ├── inline-feedback.ts          # 或保留 Python 版 inline_feedback.py（二选一为主）
│   └── webhook-server.ts           # 验签 + update_id 幂等 + 写入 Supabase
└── README.md
