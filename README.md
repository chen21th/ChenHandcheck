# ChenHandcheck

WPA/WPA2 Handshake Security Testing — ทดสอบความปลอดภัยของรหัสผ่าน Wi-Fi ในสภาพแวดล้อมที่ควบคุม

## About

โปรเจกต์นี้เป็นการทดสอบความแข็งแกร่งของรหัสผ่าน Wi-Fi (WPA/WPA2) บนเครือข่ายที่เราเป็นเจ้าของ เพื่อศึกษาและประเมินความปลอดภัย

## Files

- `hs-01.cap` — Captured handshake file สำหรับการทดสอบ
- `hs-01.hc22000` — Converted hash file (hashcat format)
- `dict_0815.txt` — Dictionary file สำหรับทดสอบ

## Tools Used

- **hashcat** — Password recovery utility (GPU-accelerated)
- **hcxpcapngtool** — Cap file conversion

## Disclaimer

This project is for **educational and authorized security testing purposes only**. All tests were conducted on networks owned by the author. Unauthorized access to computer networks is illegal.
