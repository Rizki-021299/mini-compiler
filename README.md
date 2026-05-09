README.md
# Tugas Mandiri Teknik Kompilasi

## Nama
Rizki

## Mata Kuliah
Teknik Kompilasi

## Topik
Lexer, Parser (EBNF), AST, dan TAC

---

# Deskripsi

Program Mini Compiler ini mendukung:

- Lexical Analysis
- Parser
- Abstract Syntax Tree (AST)
- Three Address Code (TAC)
- Operator Pangkat (^)

---

# Struktur Folder

mini-compiler/
│
├── mini_compiler.py
├── README.md
└── screenshot-output.png

---

# Output Program

t1 = a ^ 2
t2 = b * c
t3 = t1 + t2

---

# Jawaban Pertanyaan Refleksi

## 1. Mengapa power() dipanggil di dalam term()?

Karena operator pangkat memiliki prioritas lebih tinggi dibanding perkalian dan pembagian.

## 2. Apa yang terjadi jika variabel tidak ada di symbol_table?

Compiler akan menghasilkan Semantic Error.

## 3. Mengapa TAC a ^ 2 muncul lebih dulu?

Karena operator pangkat harus dihitung terlebih dahulu sesuai aturan prioritas operator.