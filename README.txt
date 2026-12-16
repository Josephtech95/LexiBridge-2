LexiBridge PWA responsive - demo offline

FILES: index.html, app.js, sw.js, manifest.webmanifest, icon.svg, icon-192.png, icon-512.png.

CACH SU DUNG:
1. Giai nen ZIP va upload TOAN BO file len GitHub Pages, Azure Static Web Apps, Netlify hoac host HTTPS.
2. Mo dia chi HTTPS tren Chrome Android hoac Safari iPhone.
3. Android: menu > Install app / Add to Home screen. iPhone: Share > Add to Home Screen.
4. Sau lan tai dau tien, tu dien mau va email mau hoat dong offline.

TEST TREN PC: python3 -m http.server 8000 (trong thu muc da giai nen), mo http://localhost:8000.

GIOI HAN: Chi co 4 tu demo; Email Editor chi xu ly email mau; chua ket noi AI/API. Khong nhap thong tin mat cua cong ty vao dich vu AI chua duoc phe duyet.

V2: Email Editor co them Chinese proofreading, Chinese business rewrite, Chinese-Vietnamese translation via Copy Prompt + Open Copilot. Chon mode, nhap van ban, nhan Edit with Copilot, paste prompt vao Copilot Chat.
