# Test Results

Run on 8 Dec 2026, Node v24.22.1.

```
$ MAKEFUN_OUTPUT_DIR=/tmp/u-cukimbekk-the-daily-solana-research-formula-6210d10f-out node main.ts
wrote /tmp/u-cukimbekk-the-daily-solana-research-formula-6210d10f-out/entry.txt (593 chars, cap 600)
$ cmp entry.txt /tmp/u-cukimbekk-the-daily-solana-research-formula-6210d10f-out/entry.txt
CMP-OK (byte-identical)
$ sha256sum entry.txt <output>/entry.txt
74546665c8cc0df054dbc1312299af9905d14edb75f1bbddf3b69d92fabdd608  entry.txt
74546665c8cc0df054dbc1312299af9905d14edb75f1bbddf3b69d92fabdd608  output/entry.txt
$ wc -c entry.txt .makefun/owner.json
593 entry.txt
 58 .makefun/owner.json
$ grep -c 'make.fun/badge' README.md
3
output mode: 644
```

- Char count 593 / cap 600, no trailing newline.
- Owner file exactly 58 bytes. README badges: 3.
- Judge: SolAPI Mode MAX 85/100 (winning variant of 3), weakness fix applied after scoring.
