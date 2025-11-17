#!/usr/bin/env python3
"""
Judul      : Kuis Makanan Jawa Timur
Versi      : 1.0
Deskripsi  : Program kuis berbasis teks mengenai makanan khas Jawa Timur.
Penulis    : (Isi Nama Peserta)
"""

# ====== IMPORT DASAR ======
import sys

# ====== METADATA ======
APP_NAME = "Kuis Makanan Jawa Timur"
APP_VERSION = "1.0"

# ====== DATA 10 SOAL ======
questions = [
    {"q": "Kota apa yang terkenal dengan Tahu Kuning?", "a": "kediri"},
    {"q": "Kota mana yang dikenal dengan julukan Kota Apel?", "a": "batu"},
    {"q": "Kota apa yang menjadi pusat pembuatan Kerupuk Rambak di Jatim?", "a": "malang"},
    {"q": "Daerah mana yang terkenal dengan Rawon Setan?", "a": "surabaya"},
    {"q": "Kota apa yang terkenal dengan berbagai olahan ikan dan Sentra UKM Pindang?", "a": "sidoarjo"},
    {"q": "Kota yang dikenal sebagai penghasil Sambal Pecel terenak di Jatim adalah?", "a": "madiun"},
    {"q": "Daerah mana yang terkenal dengan Jenang Mirah?", "a": "ponorogo"},
    {"q": "Kota apa yang menjadi tempat asal rujak cingur?", "a": "surabaya"},
    {"q": "Kota yang dikenal sebagai pusat industri Bakpia di Jatim adalah?", "a": "blitar"},
    {"q": "Kota mana yang terkenal dengan Prol Tape?", "a": "bondowoso"}
]

# ====== PEMERIKSAAN JAWABAN PALING SEDERHANA ======
def is_correct(user_answer, correct_answer):
    ua = user_answer.lower().strip()
    ca = correct_answer.lower().strip()
    return ca in ua  # toleran: cukup mengandung nama kota

# ====== LOGIKA UTAMA KUIS ======
def run_quiz():
    score = 0

    for idx, item in enumerate(questions, start=1):
        print(f"\nSoal {idx}: {item['q']}")
        user_answer = input("Jawab: ")

        if is_correct(user_answer, item["a"]):
            print("Benar!")
            score += 1
        else:
            print(f"Salah! Jawaban yang benar: {item['a'].capitalize()}")

    return score

# ====== PENILAIAN ======
def show_result(score, total):
    print("\n=== HASIL AKHIR ===")
    print(f"Skor Anda: {score}/{total}")

    percent = (score / total) * 100
    print(f"Persentase: {percent:.1f}%")

    if percent == 100:
        print("Sempurna! Kamu benar semua!")
    elif percent >= 70:
        print("Mantap! Pengetahuanmu bagus.")
    elif percent >= 40:
        print("Lumayan, masih perlu belajar.")
    else:
        print("Tetap semangat! Masih bisa lebih baik!")

# ====== FUNGSI UTAMA ======
def main():
    print(f"{APP_NAME} v{APP_VERSION}")
    print("Selamat datang di kuis makanan khas Jawa Timur!")
    print("----------------------------------------------")
    print("Panduan:")
    print("- Jawablah dengan nama kota.")
    print("- Jawaban boleh panjang (contoh: 'kota kediri', 'kediri jatim').")
    print("- Sistem akan mengenali inti jawabannya.")
    input("\nTekan Enter untuk memulai kuis...")

    score = run_quiz()
    show_result(score, len(questions))

# ====== EKSEKUSI PROGRAM ======
if __name__ == "__main__":
    main()

