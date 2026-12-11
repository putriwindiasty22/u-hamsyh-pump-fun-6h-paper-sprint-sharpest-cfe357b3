# SharpBurst — Catatan Strategi

SharpBurst adalah bot paper-trading untuk sprint enam jam di pump.fun.
Ia tidak mengejar semua coin baru; ia menunggu ledakan beli yang singkat,
masuk kecil, lalu keluar cepat sebelum momentum habis.

## Alur protokol

Bot berkomunikasi lewat tiga jenis pesan: `hello`, `batch`, dan `orders`.
Setiap slot, server mengirim satu `batch` berisi event trade terbaru.
Bot menilai batch itu dalam satu lintasan, memperbarui state per coin,
lalu membalas dengan daftar `orders` untuk slot berikutnya.
Tidak ada polling tambahan dan tidak ada keputusan di luar batch tersebut.

## Sinyal burst

Filter masuk memakai jendela bergeser 60 detik per coin.
Tiga hal harus sejalan: arus beli bersih (net buy flow) positif kuat,
jumlah buyer unik yang cukup banyak, dan kenaikan harga dalam jendela
yang menandakan ledakan cepat, bukan kenaikan lambat.
Coin yang hanya naik pelan atau didorong satu-dua wallet dilewati.
Intinya sederhana: hanya coin yang meledak cepat yang dibeli.

## Ukuran posisi

Fee mendominasi hasil bila ukuran terlalu besar, jadi posisi dijaga kecil.
Stake pertama sebesar 0.03 SOL. Bila momentum berlanjut setelah masuk,
bot boleh menambah maksimal dua kali add-on, masing-masing 0.04 SOL.
Total cost per coin dibatasi cap 0.12 SOL, sehingga satu coin yang gagal
tidak bisa menggerus modal sendirian.

## Aturan keluar

Ada tiga jalur keluar. Pertama, stop-loss sekitar -0.12 (fraksi dari cost)
memotong posisi yang langsung berbalik arah. Kedua, take-profit dan
trailing stop mengunci keuntungan saat momentum mulai melemah.
Ketiga, menjelang akhir jendela enam jam semua posisi dijual paksa,
agar tidak ada posisi menggantung yang dinilai di harga sembarang.

## Guard keamanan

Sebelum menghitung PnL atau mengirim order, bot memeriksa posisi kosong
dan reserves nol; keduanya dilewati begitu saja. Guard ini mencegah
pembagian dengan nol dan PnL NaN yang bisa merusak keputusan berikutnya.

## Hasil grade lokal (dev)

Pada grade lokal dev, bot mencatat net PnL -0.1589 SOL dengan guardrails
terpenuhi: 66 coin mencapai round-trip >= 0.01 SOL, total 132 round trips,
win rate sekitar 11%, dan max drawdown 0.0439 SOL.
Catatan jujur: dev window ini satu sampel kecil, bukan ramalan.
Strateginya memang mengandalkan sedikit pemenang besar untuk menutup
banyak kekalahan kecil, jadi hasil satu jendela mudah berayun.

Referral code: j9d1a2d9
