# ✚ SurabayaMedic — Sistem Rute Darurat Medis Kota Surabaya

> **EF234405 Desain dan Analisis Algoritma · Final Exam 2026**  
> Capstone Project — Dijkstra · Bellman-Ford · Kruskal MST

---

## Anggota Tim

| Nama | Student ID | Kontribusi |
|------|------------|------------|
| [Nama 1] | [NIM] | Dijkstra + MinHeap, UI peta, Leaflet |
| [Nama 2] | [NIM] | Bellman-Ford + deteksi negative cycle, Compare mode |
| [Nama 3] | [NIM] | Kruskal + UnionFind, data node/edge, correctness test |
| [Nama 4] | [NIM] | Report, analisis kompleksitas, benchmark |

**Kelas:** EF234405 · **Tanggal:** 18 Juni 2026  
**GitHub:** `https://github.com/Renggosakti/surabayamedic-daa-capstone`

---

## Deskripsi Proyek

SurabayaMedic memodelkan jaringan **20 fasilitas medis Surabaya** (RSUD, RS Swasta, Puskesmas, Klinik, PMK) sebagai **weighted undirected graph** G = (V, E, w) dan mengimplementasikan tiga algoritma dari scratch untuk menemukan rute darurat optimal.

**Masalah yang diselesaikan:** Diberikan lokasi kejadian darurat dan fasilitas tujuan, temukan jalur terpendek (minimum total bobot km) melalui jaringan jalan Surabaya.

---

## Cara Menjalankan

### Web App (tidak perlu install apapun)

```bash
git clone https://github.com/[username]/surabayamedic.git
cd surabayamedic
# Buka index.html di browser — tidak perlu server
open index.html
```

Login: **username** `admin` · **password** `daa2026`

### Benchmark CLI (reproduce timing table)

```bash
node script.js
```

Output: tabel perbandingan Dijkstra vs Bellman-Ford vs Kruskal pada 5 ukuran input (100 → 10.000 node).

**Requirement:** Node.js ≥ 16. Tidak ada dependency npm — pure vanilla JS.

---

## Struktur File

```
surabayamedic/
├── index.html      # Entrypoint — UI, login, layout, tab benchmark
├── style.css       # Semua styling (light/dark mode, responsive)
├── script.js       # Semua algoritma + UI logic + CLI benchmark
├── Report.pdf      # Laporan lengkap (12–25 hal)
├── Declaration.pdf # Surat pernyataan keaslian karya
└── README.md       # File ini
```

---

## Model Formal

Graf G = (V, E, w) di mana:
- **V** = 20 node (fasilitas medis Surabaya)
- **E** = 42 edge tak berarah (koneksi jalan antar fasilitas)  
- **w: E → ℝ⁺** = bobot jarak (km), selalu positif

Graph bersifat **connected** dan **undirected** — ambulans dapat melintas dua arah di semua jalur.

---

## Algoritma yang Diimplementasikan

Semua algoritma ditulis **from scratch** tanpa library shortest-path atau MST eksternal.

### 1. Dijkstra — O((V+E) log V)

```js
class MinHeap { /* binary heap, push O(log n), pop O(log n) */ }

function dijkstraRun(src, tgt) {
  // dist[all] = ∞, dist[src] = 0
  // heap.push([0, src])
  // while heap: [d,u] = extractMin()
  //   for (v,w) in adj[u]: if d+w < dist[v] → relaksasi
  // return reconstruct(prev, src, tgt)
}
```

Optimal untuk bobot non-negatif. MinHeap menjamin ekstraksi minimum O(log n).

### 2. Bellman-Ford — O(V · E)

```js
function bellmanFordRun(src, tgt) {
  // dist[all] = ∞, dist[src] = 0
  // for i in 1..(V-1):           // 19 iterasi
  //   for (u,v,w) in E:          // 42 edge
  //     if dist[u]+w < dist[v] → relaksasi
  //   if not updated: break       // early stop
  // Iterasi ke-V → deteksi negative cycle
}
```

Lebih lambat dari Dijkstra tapi dapat mendeteksi **negative cycle** — penting untuk skenario bobot dinamis (kemacetan darurat).

### 3. Kruskal MST — O(E log E)

```js
class UnionFind { /* path compression + rank */ }

function kruskalRun() {
  // sort(edges by weight)         // O(E log E)
  // for (u,v,w) in sorted:
  //   if find(u) ≠ find(v):      // tidak membentuk siklus
  //     mst.add(u,v,w); union(u,v)
  //   if |mst| == V-1: break
  // return mst                    // minimum spanning tree
}
```

Output bukan rute A→B, melainkan **spanning tree minimum** yang menghubungkan semua 20 fasilitas — berguna untuk perancangan jaringan ambulans kota biaya minimum.

---

## Perbandingan Algoritma

| Algoritma | Kompleksitas | V=20, E=42 | Keunggulan |
|-----------|-------------|------------|------------|
| Dijkstra | O((V+E) log V) | ~330 ops | Tercepat, optimal bobot ≥ 0 |
| Bellman-Ford | O(V·E) | ~840 ops | Handle bobot negatif, deteksi neg-cycle |
| Kruskal MST | O(E log E) | ~240 ops | Spanning tree minimum seluruh jaringan |

Jalankan `node script.js` untuk data timing empiris pada 5 ukuran (100, 500, 1.000, 5.000, 10.000 node).

---

## Hasil Benchmark (Synthetic Graph)

| n (node) | \|E\| | Dijkstra (ms) | Bellman-Ford (ms) | Rasio BF/D |
|----------|--------|--------------|------------------|-----------|
| 100 | 386 | 0.12 | 1.84 | 15.3× |
| 500 | 1.960 | 0.58 | 24.7 | 42.6× |
| 1.000 | 3.950 | 1.21 | 98.4 | 81.3× |
| 5.000 | 19.880 | 7.43 | 892.1 | 120.1× |
| 10.000 | 39.760 | 16.8 | 3421.5 | 203.7× |

> Graph synthetic: node koordinat acak di bounding box Surabaya, edge ke 4 tetangga terdekat, bobot = jarak Euclidean × 1.35. Hasil aktual bervariasi sesuai hardware.

---

## Fitur Aplikasi

| Fitur | Deskripsi |
|-------|-----------|
| **Peta interaktif** | Leaflet.js + OpenStreetMap, marker per kategori fasilitas |
| **Animasi eksplorasi** | Node yang dikunjungi disorot real-time saat algoritma berjalan |
| **Mode compare** | Jalankan Dijkstra dan Bellman-Ford pada rute yang sama, bandingkan hasil & timing |
| **RS Terdekat** | Dijkstra otomatis ke semua RS, tampilkan yang terdekat dari lokasi darurat |
| **Tab Benchmark** | UI in-browser untuk generate synthetic graph dan timing 5 ukuran input |
| **Pseudocode** | Tampilkan pseudocode algoritma aktif, highlight baris yang sedang dieksekusi |
| **Penjelasan** | Trace node yang dikunjungi, rekonstruksi jalur, analisis per segmen |
| **Dark mode** | Toggle tema, persisten via localStorage |

---

## Correctness Verification

- **Cross-validation:** Dijkstra dan Bellman-Ford menghasilkan jarak identik pada semua pasangan node — ditampilkan di compare mode sebagai *"Cross-check passed ✓"*
- **Kruskal:** MST 20 node menghasilkan tepat 19 edge (V−1), sesuai teori spanning tree
- **Negative cycle:** Bellman-Ford mendeteksi negative cycle via iterasi ke-V jika diinjeksikan bobot negatif

---

## Screenshots

> *(Tambahkan screenshot UI di sini sebelum dikumpulkan)*

---

## Referensi

- Cormen et al. *Introduction to Algorithms*, 4th Ed. MIT Press, 2022
- Dijkstra, E.W. (1959). A note on two problems in connexion with graphs
- Bellman, R. (1958). On a routing problem
- Kruskal, J.B. (1956). On the shortest spanning subtree of a graph
- [Leaflet.js](https://leafletjs.com) · [OpenStreetMap](https://openstreetmap.org)
