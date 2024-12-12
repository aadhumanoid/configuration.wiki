# Game Control Wiki

## Wireshark Filter
- `Frame.len == 158`
- Length = 158
- Leng = 116

## Game Control Version
- Version = 7

---

## A. Pertandingan

### a) Buf[4]: Versi Game Control
- Versi = 7
- Versi = 8

### b) Buf[9]: Status Permainan
- Initial = 0
- Ready = 1
- Set = 2
- Play = 3
- Finish = 4

### c) Buf[10]: Tipe Permainan
- Babak Pertama = 1
- Babak Kedua = 0

### d) Buf[12]: Status Penalty
- Penalty = 1

### e) Buf[17]: Jenis Pertandingan
- Babak Pertama = 2
- Babak Kedua = 2
- Penalty = 0

---

## B. Team Blue

### a) Buf[11]: Status Kickoff
- Cyan = 0
- Mage = 1

### b) Buf[20]: Nomor Tim Blue
- Nomor Tim pada Game Control = (AAD = 7)

### c) Buf[21]: Warna Tim Blue
- Blue = 0

### d) Buf[23]: Jumlah Goal Team Blue
- Jumlah Goal

### e) Buf[24]: Kondisi Blue 1
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

### f) Buf[28]: Kondisi Blue 2
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

### g) Buf[32]: Kondisi Blue 3
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

### h) Buf[36]: Kondisi Blue 4
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

### i) Buf[40]: Kondisi Blue 5
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

### j) Buf[44]: Kondisi Blue 6
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

---

## C. Team Red

### a) Buf[11]: Status Kickoff
- Cyan = 1
- Mage = 0

### b) Buf[68]: Nomor Tim Red
- Nomor Tim pada Game Control = (AAD = 7)

### c) Buf[69]: Warna Tim Red
- Red = 1

### d) Buf[71]: Jumlah Goal Team Red
- Jumlah Goal

### e) Buf[72]: Kondisi Red 1
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

### f) Buf[76]: Kondisi Red 2
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

### g) Buf[80]: Kondisi Red 3
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

### h) Buf[84]: Kondisi Red 4
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

### i) Buf[88]: Kondisi Red 5
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

### j) Buf[92]: Kondisi Red 6
- Pemain Netral = 0
- Pemain Pengganti = 0e
- Ball Manipulation = 1
- Physical Contact = 2
- Illegal Attack = 3
- Illegal Defense = 4
- Pickup/Incapable = 5
- Service = 6

