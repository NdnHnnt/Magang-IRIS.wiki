# Rangkuman Pointer (Intern 13/04/2021)
**Pointer** adalah variabel yang menunjuk suatu alamat memori. Pointer sendiri tidak berisi nilai dari suatu data, hanya alamat memori dari data tersebut. 
## Alamat Memori
### Operator Address-Of (&)
Setiap variabel atau objek lain di dalam suatu program memiliki lokasi memori masing-masing yang disimpan dalam alamat memori tertentu.
**Contoh**
variabel yang bernama `myVariable` dapat diketahui alamat memorinya dengan _Operator Address-Of_
```c
int myVariable=1;
printf("%d\n", myVariable);
printf("%p\n", &myVariable);
```
**Output:**
```c
1
000000000065FE1C
```
000000000065FE1C merupakan alamat memori dari variabel `myVariable`
## Pointer
Pointer ditujukan kepada alamat memori (untuk menyimpan alamat memori). 
### Deklarasi Pointer
Pointer dapat dideklarasikan dengan format sebagai berikut
<br>
`type *name;`
Sehingga, penulisan pointer bisa berupa
```c
int * number;
char * character;
double * decimals;
```
Sebagai contoh untuk penempatan `*`, ialah
```c
int *pointer;
```
atau 
```c
int* pointer;
```
atau 
```c
int * pointer;
```
Sementara untuk pendeklarasian pointer yang berjumlah lebih dari satu secara tidak terpisah, dapat digunakan:
```c
int *pointer1,*pointer2;
```
Kode di atas berbeda dengan kode di bawah ini
```c
int *pointer1, pointer2;
```

### Inisialisasi Variabel Pointer
Variabel `pointer` adalah variabel pointer yang bertipe int dan menyimpan alamat memori. Inisialisasi variabel pointer harus berupa alamat memori, bisa dari variabel lain. 
Contohnya ialah sebagai berikut menggunakan variabel `myVariable` dan variabel pointer `pointer`
```c
int myVariable = 2;
int *pointer = &myVariable; //menggunakan alamat dari myVariable
```
Namun, ada pula contoh salah penggunaan dalam inisialisasi variabel pointer, yaitu sebagai berikut
```c
// ERROR
int *ptr  = 5;
// UNDEFINED BEHAVIOUR
int *ptr2 = 0x7fffdeb3ed84;
```
Hal di atas menyebabkan hasil ERROR atau _Undefined behaviour_
## Assignment Variabel Pointer