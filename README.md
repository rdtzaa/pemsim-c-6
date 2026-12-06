# Simulasi Lini Perakitan Gizmo (JaamSim)

Konfigurasi JaamSim 2026-05 untuk Final Project Pemodelan dan Simulasi (C).
Setiap konfigurasi menjalankan 20 replikasi (pemanasan 2 jam + 120 jam / 15 shift)
dengan common random numbers.

Penamaan: `fifo`/`prio` = aturan pelayanan operator S4–S5 (FIFO atau prioritas V1),
`o1`/`o2` = jumlah operator S4–S5, `rABCDE` = kapasitas rak 2, 3, 4, 5, 6.

| Skenario | File | Throughput (gizmo/shift) |
|---|---|---|
| S0-FIFO (model awal) | `config/fifo_S0.cfg` | 382,19 |
| S0 baseline (prioritas V1) | `config/prio_S0.cfg` | 372,10 |
| Rak 2 +1 | `config/prio_FK_o1_r32212.cfg` | 375,46 |
| Rak 3 +1 | `config/prio_FK_o1_r23212.cfg` | 375,66 |
| Rak 4 +1 | `config/prio_FK_o1_r22312.cfg` | 376,97 |
| Rak 5 +1 | `config/prio_FK_o1_r22222.cfg` | 372,63 |
| Rak 6 +1 | `config/prio_FK_o1_r22213.cfg` | 372,10 |
| A: operator kedua S4–S5 | `config/prio_FK_o2_r22212.cfg` | 385,79 |
| **K1 (rekomendasi)**: 2 operator, rak (2,3,2,2,2) | `config/prio_FK_o2_r23222.cfg` | 392,43 |
| K2: 2 operator, rak (3,3,2,1,2) | `config/prio_FK_o2_r33212.cfg` | 395,49 |
| K3 (konfigurasi buku): 2 operator, rak (3,3,2,2,2) | `config/prio_FK_o2_r33222.cfg` | 397,21 |

Menjalankan dalam mode batch:

```
JaamSim2026-05.exe "<path absolut>\config\prio_S0.cfg" -b
```

Hasil per replikasi ditulis ke berkas `.dat` di folder yang sama.
