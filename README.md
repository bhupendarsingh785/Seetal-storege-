# Seetal-storege-

SEETAL ka **multimodal data storage** — video, audio, images (main repo halka rehta hai).

## Kya yahan hai
- `videos/` — 36 videos (322 MB, ~2,325 s) — naam = `sha256_16` (manifest se)
- `audio/` — 674 audio clips (51 MB, ~6,127 s)
- `meta/manifest.jsonl` — har file ka record: kind, path, name, source, licence, sha256_16, duration_s, date

## Video training ke liye
- `kaggle/video-kernel` (seetal-video-train) in files ko use karta hai
- `data/video-sft.jsonl` (180 grounded Q&A pairs) se SFT
- Plan: `docs/VIDEO-TRAINING-PLAN-2026.md` (seetal-llm-2 repo me)

## Rule
- Bade files yahan (main repo me nahi)
- Model weights ke liye `Seetal-store` repo (releases)
