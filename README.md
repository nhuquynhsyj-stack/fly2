XEP TAI TAXI XANH - SAN BAY CAN THO (VCA) - STYLE XANH SM - GON, BAO QUAT
Phat hanh: CONG TY TNHH LAL SOLUTION - Giam doc Giang A Hung - m.lal.vn - Hotline 0912824468 - Zalo https://zalo.me/0912824468

GIAO DIEN MOI: Style Xanh SM - xanh la #00A651, nen trang / mint, bo tron 20px, sach, gon.
- Bao quat 4 o: Chuyen sap toi / Nhom chac chan / Tong chuyen / Nen len san bay
- Nhom chac chan: the xanh la, timeline doc co cham tron + duong noi, de hinh dung
- Timeline: 1 hang 1 chuyen, cot trai gio ha canh, cot phai ma + tu dau + badge

TU DONG LAY DU LIEU KHONG BI CHAN:
GitHub Actions chay tren may chu GitHub moi 10 phut, lay gio bay tu Airportia -> FlightRadar24 -> FlightAware, ghi flights.json.
App chi doc ./flights.json cung domain -> KHONG BI CHAN CORS.

CAU TRUC FILE:
- index.html : app 1 file (doc flights.json truoc, fallback proxy)
- flights.json : gio bay that do Actions cap nhat
- scripts/fetch_flights.py
- .github/workflows/update-flights.yml
- .nojekyll

CACH UP LEN GIT:
1. Vao repo, XOA het file cu (nhat la .zip cu)
2. Upload TOAN BO file trong zip nay, giu dung cau truc: index.html + flights.json o GOC, scripts/fetch_flights.py, .github/workflows/update-flights.yml, .nojekyll
3. Settings > Pages > Deploy from a branch > Branch main > Folder / (root) > Save
4. Tab Actions > bat workflow "Update flights.json" > Run workflow 1 lan
5. Mo https://<ten-ban>.github.io/<ten-repo>/ - phai hien "Da lay gio that tu GitHub Actions"
6. Tro m.lal.vn ve link GitHub Pages la xong.
