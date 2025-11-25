# Praktikum-5
### Implementasi Kode Program (Python)
Berikut adalah contoh implementasi programnya dalam bahasa pemrograman (Python):

# Dictionary untuk menyimpan data nilai mahasiswa. NIM sebagai key.
data_nilai_mahasiswa = {}

# Fungsi untuk menghitung Nilai Akhir
def hitung_nilai_akhir(tugas, uts, uas):
    """Menghitung Nilai Akhir dengan bobot Tugas:30%, UTS:35%, UAS:35%"""
    na = (tugas * 0.30) + (uts * 0.35) + (uas * 0.35)
    return round(na, 2)

# Fungsi untuk Menambah Data
def tambah_data():
    print("\n--- Tambah Data ---")
    nim = input("Masukkan NIM\t: ")
    # Cek apakah NIM sudah ada
    if nim in data_nilai_mahasiswa:
        print(f"ERROR: Data dengan NIM {nim} sudah ada.")
        return

    nama = input("Masukkan Nama\t: ")
    try:
        tugas = float(input("Nilai Tugas\t: "))
        uts = float(input("Nilai UTS\t: "))
        uas = float(input("Nilai UAS\t: "))
    except ValueError:
        print("ERROR: Input nilai harus berupa angka.")
        return

    nilai_akhir = hitung_nilai_akhir(tugas, uts, uas)

    # Tambahkan data ke dictionary
    data_nilai_mahasiswa[nim] = {
        'Nama': nama,
        'Tugas': tugas,
        'UTS': uts,
        'UAS': uas,
        'Akhir': nilai_akhir
    }
    print(" Data mahasiswa berhasil ditambahkan!")

# Fungsi untuk Mengubah Data
def ubah_data():
    print("\n--- Ubah Data ---")
    nim = input("Masukkan NIM mahasiswa yang akan diubah: ")

    if nim not in data_nilai_mahasiswa:
        print(f"ERROR: Data dengan NIM {nim} tidak ditemukan.")
        return

    # Tampilkan data lama
    data_lama = data_nilai_mahasiswa[nim]
    print(f"\nData Lama untuk NIM {nim} (Nama: {data_lama['Nama']}):")
    print(f"  Tugas: {data_lama['Tugas']}, UTS: {data_lama['UTS']}, UAS: {data_lama['UAS']}")

    # Input data baru
    print("\nMasukkan nilai baru (kosongkan jika tidak ingin diubah):")
    try:
        tugas_str = input(f"Nilai Tugas Baru ({data_lama['Tugas']}): ")
        uts_str = input(f"Nilai UTS Baru ({data_lama['UTS']}): ")
        uas_str = input(f"Nilai UAS Baru ({data_lama['UAS']}): ")

        tugas = float(tugas_str) if tugas_str else data_lama['Tugas']
        uts = float(uts_str) if uts_str else data_lama['UTS']
        uas = float(uas_str) if uas_str else data_lama['UAS']

    except ValueError:
        print("ERROR: Input nilai harus berupa angka.")
        return

    # Hitung nilai akhir baru
    nilai_akhir = hitung_nilai_akhir(tugas, uts, uas)

    # Update data
    data_nilai_mahasiswa[nim].update({
        'Tugas': tugas,
        'UTS': uts,
        'UAS': uas,
        'Akhir': nilai_akhir
    })
    print(" Data mahasiswa berhasil diubah!")

# Fungsi untuk Hapus Data
def hapus_data():
    print("\n--- Hapus Data ---")
    nim = input("Masukkan NIM mahasiswa yang akan dihapus: ")

    if nim in data_nilai_mahasiswa:
        nama = data_nilai_mahasiswa[nim]['Nama']
        del data_nilai_mahasiswa[nim]
        print(f"🗑️ Data mahasiswa NIM {nim} (Nama: {nama}) berhasil dihapus!")
    else:
        print(f"ERROR: Data dengan NIM {nim} tidak ditemukan.")

# Fungsi untuk Menampilkan Data
def tampilkan_data():
    print("\n--- Daftar Nilai Mahasiswa ---")

    if not data_nilai_mahasiswa:
        print("| TIDAK ADA DATA |")
        return

    # Header Tabel
    print("-" * 75)
    header = "| {:<4} | {:<10} | {:<20} | {:<6} | {:<6} | {:<6} | {:<7} |".format("NO", "NIM", "NAMA", "TUGAS", "UTS", "UAS", "AKHIR")
    print(header)
    print("-" * 75)

    no = 1
    # Iterasi melalui dictionary
    for nim, data in data_nilai_mahasiswa.items():
        row = "| {:<4} | {:<10} | {:<20} | {:<6} | {:<6} | {:<6} | {:<7.2f} |".format(
            no,
            nim,
            data['Nama'],
            data['Tugas'],
            data['UTS'],
            data['UAS'],
            data['Akhir']
        )
        print(row)
        no += 1

    print("-" * 75)

# Fungsi untuk Cari Data
def cari_data():
    print("\n--- Cari Data ---")
    keyword = input("Masukkan NIM atau Nama untuk mencari: ").lower()
    
    hasil_cari = {}
    for nim, data in data_nilai_mahasiswa.items():
        # Cek kesamaan NIM atau Nama
        if keyword in nim.lower() or keyword in data['Nama'].lower():
            hasil_cari[nim] = data

    if not hasil_cari:
        print(f"Data dengan keyword '{keyword}' tidak ditemukan.")
        return

    # Tampilkan hasil pencarian
    print(f"\n--- Hasil Pencarian ({len(hasil_cari)} data ditemukan) ---")
    print("-" * 75)
    header = "| {:<4} | {:<10} | {:<20} | {:<6} | {:<6} | {:<6} | {:<7} |".format("NO", "NIM", "NAMA", "TUGAS", "UTS", "UAS", "AKHIR")
    print(header)
    print("-" * 75)

    no = 1
    for nim, data in hasil_cari.items():
        row = "| {:<4} | {:<10} | {:<20} | {:<6} | {:<6} | {:<6} | {:<7.2f} |".format(
            no,
            nim,
            data['Nama'],
            data['Tugas'],
            data['UTS'],
            data['UAS'],
            data['Akhir']
        )
        print(row)
        no += 1
    print("-" * 75)


# Fungsi Menu Utama
def main_menu():
    while True:
        # os.system('cls' if os.name == 'nt' else 'clear') # Bersihkan layar (opsional)
        print("\n=============================================")
        print("  SISTEM PENGELOLAAN NILAI MAHASISWA (DICT)")
        print("=============================================")
        print("Menu Pilihan:")
        print(" (L)ihat Data")
        print(" (T)ambah Data")
        print(" (U)bah Data")
        print(" (H)apus Data")
        print(" (C)ari Data")
        print(" (K)eluar")
        print("---------------------------------------------")

        pilihan = input("Pilih menu [L/T/U/H/C/K]: ").upper()

        if pilihan == 'L':
            tampilkan_data()
        elif pilihan == 'T':
            tambah_data()
        elif pilihan == 'U':
            ubah_data()
        elif pilihan == 'H':
            hapus_data()
        elif pilihan == 'C':
            cari_data()
        elif pilihan == 'K':
            print("Terima kasih, program selesai.")
            break
        else:
            print("Pilihan tidak valid. Silakan coba lagi.")

# Jalankan Program
if __name__ == "__main__":
    main_menu()



# Penjelasan Program dan Flowchart
###  Sistem Pengelolaan Nilai Mahasiswa (Dictionary)

## Deskripsi Proyek

Proyek ini merupakan implementasi sederhana dari **CRUD** (Create, Read, Update, Delete/Hapus) data nilai mahasiswa menggunakan struktur data **Dictionary** pada bahasa pemrograman Python.

Tujuan dari program ini adalah mengelola daftar nilai mahasiswa [cite_start], mencakup penambahan, pengubahan, penghapusan, pencarian, dan penayangan data melalui menu interaktif.

##  Struktur Data dan Perhitungan

### 1. Struktur Dictionary

Program ini menggunakan satu dictionary utama (`data_nilai_mahasiswa`) di mana:

* **Key:** Menggunakan **NIM** (Nomor Induk Mahasiswa) karena sifatnya yang unik.
* **Value:** Adalah dictionary lain yang berisi detail mahasiswa, yaitu `Nama`, `Tugas`, `UTS`, `UAS`, dan `Akhir`.

### 2. Perhitungan Nilai Akhir (NA)

Nilai Akhir diambil dari perhitungan 3 komponen nilai dengan bobot yang telah ditetapkan

| Komponen Nilai | Bobot |
| :------------- | :---- |
| Nilai Tugas | 30% |
| Nilai UTS | 35% |
| Nilai UAS | 35% |

Rumus yang digunakan untuk menghitung Nilai Akhir (NA):
$$NA = (Tugas \times 0.30) + (UTS \times 0.35) + (UAS \times 0.35)$$

##  Flowchart Program

Berikut adalah diagram alir (flowchart) yang menjelaskan alur kerja program


[Image of Flowchart here]


### Penjelasan Alur Kerja

1.  **Start:** Program dimulai dan inisialisasi *dictionary* (`data_nilai_mahasiswa`) dilakukan.
2.  **Tampilkan Menu:** Menu utama program (L, T, U, H, C, K) akan terus ditampilkan dalam sebuah *loop* utama.
3.  **Pilihan User:** Program menunggu input pilihan dari pengguna.
4.  **Percabangan:**
    * Jika input adalah **L, T, U, H, atau C**, fungsi yang sesuai (Lihat Data, Tambah Data, Ubah Data, Hapus Data, atau Cari Data) akan dipanggil untuk memanipulasi dictionary.
    * Jika input adalah **K** (Keluar), program akan dihentikan.
5.  **Loop Kembali:** Setelah fungsi data selesai dijalankan, program akan kembali ke **Tampilkan Menu**.

##  Cara Menjalankan Program

1.  Pastikan Anda telah menginstal **Python** pada sistem Anda.
2.  Simpan kode program Anda (misalnya: `main.py`) dan *file* ini (`README.md`) dalam satu folder.
3.  Buka terminal atau Command Prompt.
4.  Arahkan ke direktori folder proyek Anda.
5.  Jalankan program menggunakan perintah:

    ```bash
    python main.py
    ```
6.  Pilih opsi di menu (L/T/U/H/C/K) untuk mulai mengelola data nilai mahasiswa

---
