# Workflow Sessions (LuckyCat)

Dokumen ini adalah SOP ringkas alur laporan terjadwal agar mudah diaudit.

## Jadwal Utama (WIB)
- 08:46 → Pre-open briefing
- 09:13 → Opening confirmation
- 12:00 (Mon-Thu) / 11:30 (Fri) → End Session 1 summary
- 15:33 → Late-session update
- 16:10 → End Session 2 (market close) summary

## Engine Pengiriman
Semua laporan terjadwal dikirim lewat:
- `scripts/send_scheduled_report.py`

Tujuan:
1. Satu jalur kirim (single sender)
2. Sanitasi output konsisten
3. Validasi sebelum kirim
4. Audit trail tiap run

## Validasi Sebelum Kirim
Validasi aktif saat ini:
- **Blokir level S/R invalid**
  - Jika `support_invalid=true`, pesan tidak boleh memuat level support lama.
  - Jika `resistance_invalid=true`, pesan tidak boleh memuat level resistance lama.
- Jika gagal validasi → **jangan kirim** (NO_OUTPUT) dan catat ke audit log.

## Audit Trail
Setiap eksekusi sender ditulis ke:
- `performance/reports/scheduled_delivery_audit.jsonl`

Field utama:
- `timestamp`
- `mode`
- `status` (`NO_OUTPUT`, `SENT`, `VALIDATION_FAILED`, `SEND_FAILED`)
- `reason`
- `message_preview`

## Catatan Operasional
- Gaya bahasa: profesional, netral, siap dibagikan ke grup.
- Dilarang hashtag dalam pesan rutin.
- Ringkasan penutupan pasar hanya boleh setelah close window yang valid.
