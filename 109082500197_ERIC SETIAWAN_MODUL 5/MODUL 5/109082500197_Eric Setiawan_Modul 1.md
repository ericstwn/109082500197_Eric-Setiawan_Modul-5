# <h1 align="center">Laporan Praktikum Modul 5 - SINGLY LINKED LIST (BAGIAN 2)</h1>

<p align="center">Eric Setiawan - 109082500197</p>

## Dasar Teori

Singly Linked List adalah struktur data linier yang terdiri dari kumpulan node yang saling terhubung melalui pointer satu arah. Setiap node memiliki dua bagian, yaitu data untuk menyimpan informasi dan next untuk menunjuk ke node berikutnya.

Struktur data ini bersifat dinamis, sehingga jumlah node dapat bertambah atau berkurang sesuai kebutuhan. Node pertama disebut Head atau First, sedangkan node terakhir memiliki pointer next bernilai NULL.

Operasi dasarnya meliputi createList, alokasi, dealokasi, insertFirst, insertLast, insertAfter, dan printList untuk mengelola serta menampilkan data.

### A. Struktur Data <br/>

Struktur data merupakan cara mengorganisir dan menyimpan data dalam komputer sehingga dapat diakses dan dimodifikasi secara efisien. Struktur data yang baik memungkinkan program berjalan dengan lebih cepat dan menggunakan memori lebih optimal. Beberapa contoh struktur data dasar antara lain array, linked list, stack, queue, tree, dan graph. Dalam pembelajaran struktur data, bahasa C++ digunakan karena memberikan kontrol langsung terhadap memori melalui pointer dan efisiensi tinggi dalam eksekusi program.

#### 1. Variabel dan Tipe Data
Tipe data adalah kategorisasi untuk menentukan jenis nilai yang dapat disimpan variabel. Bahasa C++ menyediakan tipe data dasar seperti int (bilangan bulat), float dan double (bilangan desimal), char (karakter), dan bool (nilai benar/salah). Variabel harus dideklarasikan terlebih dahulu sebelum digunakan dengan format: tipe_data nama_variabel;

#### 2. Pointer
Pointer merupakan variabel yang menyimpan alamat memori dari variabel lain. Pointer dideklarasikan dengan tanda asterisk (*) dan menggunakan operator & untuk mendapatkan alamat. Pointer sangat penting dalam struktur data karena memungkinkan pembuatan linked list dan struktur dinamis lainnya. Operator * digunakan untuk mengakses nilai yang ditunjuk pointer (dereferencing).

#### 3. Array dan Function
Array adalah kumpulan elemen bertipe sama yang tersimpan dalam lokasi memori bersebelahan. Fungsi (function) adalah blok kode yang dapat dipanggil berkali-kali untuk melakukan tugas tertentu. Fungsi dalam C++ dapat menerima parameter dan mengembalikan nilai. Penggunaan fungsi membuat kode lebih terstruktur, mudah dipahami, dan dapat digunakan kembali.


## guided
### File Header (list.h)
```C++
#ifndef List_h
#define List_h
#define Nil NULL

#include <iostream>
using namespace std;

struct mahasiswa
{
    string nama, nim;
    int umur;
};

typedef mahasiswa dataMahasiswa;
typedef struct node *address;

struct node
{
    dataMahasiswa isidata;
    address next;
};

struct linkedlist
{
    address first;
};

bool isEmpty(linkedlist List);
void createList(linkedlist &List);
address alokasi(string nama, string nim, int umur);
void dealokasi(address &node);
void printList(linkedlist list);
void insertFirst(linkedlist &list, address nodeBaru);
void insertAfter(linkedlist &list, address nodeBaru, address prev);
void insertLast(linkedlist &list, address nodeBaru);

void delFirst(linkedlist &list);
void delLast(linkedlist &list);
void delAfter(linkedlist &list, address nodeHapus, address nodePrev);
int nbList(linkedlist list);
void deleteList(linkedlist &list);

void updateFirst(linkedlist &list);
void updateLast(linkedlist &list);
void updateAfter(linkedlist list, address &prev);
void updateByNim(linkedlist &list, string nim);

address FindNodeByData(linkedlist List, string data);
#endif
```
### File Implementasi (list.cpp)
```C++
#include "list.h"
#include <iostream>
using namespace std;

bool isEmpty(linkedlist List)
{
    if (List.first == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createList(linkedlist &List)
{

    List.first = Nil;
}

address alokasi(string nama, string nim, int umur)
{

    address nodeBaru = new node;
    nodeBaru->isidata.nama = nama;
    nodeBaru->isidata.nim = nim;
    nodeBaru->isidata.umur = umur;
    nodeBaru->next = Nil;
    return nodeBaru;
}

void dealokasi(address &node)
{

    node->next = Nil;
    delete node;
}

void insertFirst(linkedlist &List, address nodeBaru)
{

    nodeBaru->next = List.first;
    List.first = nodeBaru;
}

void insertAfter(linkedlist &List, address nodeBaru, address Prev)
{
    if (Prev != Nil)
    {
        nodeBaru->next = Prev->next;
        Prev->next = nodeBaru;
    }
    else
    {
        cout << "Node sebelumnya tidak valid!" << endl;
    }
}

void insertLast(linkedlist &List, address nodeBaru)
{

    if (isEmpty(List))
    {
        List.first = nodeBaru;
    }
    else
    {
        address nodeBantu = List.first;
        while (nodeBantu->next != Nil)
        {
            nodeBantu = nodeBantu->next;
        }
        nodeBantu->next = nodeBaru;
    }
}

void delFirst(linkedlist &List)
{

    address nodeHapus;
    if (isEmpty(List) == false)
    {
        nodeHapus = List.first;
        List.first = List.first->next;
        nodeHapus->next = Nil;
        dealokasi(nodeHapus);
    }
    else
    {
        cout << "List kosong!" << endl;
    }
}

void delLast(linkedlist &List)
{

    address nodeHapus, nodePrev;
    if (isEmpty(List) == false)
    {
        nodeHapus = List.first;
        if (nodeHapus->next == Nil)
        {
            List.first->next = Nil;
            dealokasi(nodeHapus);
        }
        else
        {
            while (nodeHapus->next != Nil)
            {
                nodePrev = nodeHapus;
                nodeHapus = nodeHapus->next;
            }
            nodePrev->next = Nil;
            dealokasi(nodeHapus);
        }
    }
    else
    {
        cout << "list kosong" << endl;
    }
}

void delAfter(linkedlist &List, address nodeHapus, address nodePrev)
{

    if (isEmpty(List) == true)
    {
        cout << "List kosong!" << endl;
    }
    else
    {
        if (nodePrev != Nil && nodePrev->next != Nil)
        {
            nodeHapus = nodePrev->next;
            nodePrev->next = nodeHapus->next;
            nodeHapus->next = Nil;
            dealokasi(nodeHapus);
        }
        else
        {
            cout << "Node sebelumnya (prev) tidak valid!" << endl;
        }
    }
}

// prosedur untuk menampilkan isi list
void printList(linkedlist List)
{
    /* I.S. list mungkin kosong
       F.S. jika list tidak kosong menampilkan semua info yang ada pada list */
    if (isEmpty(List))
    {
        cout << "List kosong." << endl;
    }
    else
    {
        address nodeBantu = List.first;
        while (nodeBantu != Nil)
        {
            cout << "Nama : " << nodeBantu->isidata.nama << ", NIM : " << nodeBantu->isidata.nim << ", Usia : " << nodeBantu->isidata.umur << endl;
            nodeBantu = nodeBantu->next;
        }
    }
}

// function untuk menampilkan jumlah node didalam list
int nbList(linkedlist List)
{
    /* I.S. list sudah ada
       F.S. menampilkan jumlah node didalam list*/
    int count = 0;
    address nodeBantu = List.first;
    while (nodeBantu != Nil)
    {
        count++;
        nodeBantu = nodeBantu->next;
    }
    return count;
}

// prosedur untuk menghapus list (menghapus semua node didalam list)
void deleteList(linkedlist &List)
{
    address nodeBantu, nodeHapus;
    nodeBantu = List.first;
    while (nodeBantu != Nil)
    {
        nodeHapus = nodeBantu;
        nodeBantu = nodeBantu->next;
        dealokasi(nodeHapus);
    }
    List.first = Nil;
    cout << "List sudah terhapus!" << endl;
}

// prosedur-prosedur untuk melakukan update data node
void updateFirst(linkedlist &list)
{
    dataMahasiswa newData;
    cout << "Masukan nama baru : ";
    cin >> newData.nama;
    cout << "Masukan nim baru : ";
    cin >> newData.nim;
    cout << "Masukan umur baru : ";
    cin >> newData.umur;
    list.first->isidata = newData;
}

void updateLast(linkedlist &list)
{
    if (isEmpty(list))
    {
        cout << "List kosong!" << endl;
        return;
    }else{
    dataMahasiswa newData;
    cout << "Masukan nama baru : ";
    cin >> newData.nama;
    cout << "Masukan nim baru : ";
    cin >> newData.nim;
    cout << "Masukan umur baru : ";
    cin >> newData.umur;

    address nodeBantu = list.first;
    while (nodeBantu->next != Nil)
    {
        nodeBantu = nodeBantu->next;
    }

    nodeBantu->isidata = newData;
    }
}

void updateAfter(linkedlist list, address &prev)
{
    if (isEmpty(list))
    {
        cout << "List kosong!" << endl;
    }else{
    dataMahasiswa newData;
    cout << "Masukan nama baru : ";
    cin >> newData.nama;
    cout << "Masukan nim baru : ";
    cin >> newData.nim;
    cout << "Masukan umur baru : ";
    cin >> newData.umur;

    prev->next->isidata = newData;
    }
}

void updateByNim(linkedlist &list, string nim)
{
    if (!isEmpty(list))
    {
        address nodeBantu = FindNodeByData(list, nim);

        if (nodeBantu != Nil)
        {
            dataMahasiswa newData;
            cout << "Masukan nama baru : ";
            cin >> newData.nama;
            cout << "Masukan nim baru : ";
            cin >> newData.nim;
            cout << "Masukan umur baru : ";
            cin >> newData.umur;

            nodeBantu->isidata = newData;
        }
    }else
    {
        cout << "List kosong!" << endl;
    }
}

address FindNodeByData(linkedlist List, string data)
{
    if (isEmpty(List) == true)
    {
        cout << "List kosong!" << endl;
    }
    else
    {
        address nodeBantu = List.first;
        int posisi = 0;
        bool found = false;
        while (nodeBantu != Nil)
        {
            posisi++;
            if (nodeBantu->isidata.nama == data || nodeBantu->isidata.nim == data)
            {
                cout << "Data " << data << " ditemukan pada posisi ke-" << posisi << "!" << endl;
                cout << "Nama : " << nodeBantu->isidata.nama << ", NIM : " << nodeBantu->isidata.nim << ", Usia : " << nodeBantu->isidata.umur << endl;
                found = true;
                return nodeBantu;
            }
            nodeBantu = nodeBantu->next;
        }
        if (found == false)
        {
            cout << "Node dengan data " << data << " tidak ditemukan!" << endl;
        }
    }
    cout << endl;
    return Nil;
}

void FindNodeByAddress(linkedlist List, address node)
{
    if (isEmpty(List) == true)
    {
        cout << "List kosong!" << endl;
    }
    else
    {
        address nodeBantu = List.first;
        int posisi = 0;
        bool found = false;
        while (nodeBantu != Nil)
        {
            posisi++;
            if (nodeBantu == node)
            {
                cout << "Node ditemukan pada posisi ke-" << posisi << "!" << endl;
                cout << "Alamat Node : " << nodeBantu << endl;
                cout << "Nama : " << nodeBantu->isidata.nama << ", NIM : " << nodeBantu->isidata.nim << ", Usia : " << nodeBantu->isidata.umur << endl;
                found = true;
                break;
            }
            nodeBantu = nodeBantu->next;
        }
        if (found == false)
        {
            cout << "Node dengan alamat " << node  << " tidak ditemukan dalam list!" << endl;
        }
    }
    cout << endl;
}

void FindNodeByRange(linkedlist List, int nilaiAwal, int nilaiAkhir)
{
    if (isEmpty(List) == true)
    {
        cout << "List kosong!" << endl;
    }
    else
    {
        address nodeBantu = List.first;
        int posisi = 0;
        bool found = false;
        cout << "--- Data diatas usia " << nilaiAwal << " dan dibawah " << nilaiAkhir << " ---" << endl;
        while (nodeBantu != Nil)
        {
            posisi++;
            int umur = nodeBantu->isidata.umur;
            if (umur > nilaiAwal && umur < nilaiAkhir)
            {
                cout << "Data ditemukan pada posisi ke-" << posisi << " :" << endl;
                cout << "Nama : " << nodeBantu->isidata.nama << ", NIM : " << nodeBantu->isidata.nim << ", Usia : " << umur << endl;
                found = true;
            }
            nodeBantu = nodeBantu->next;
        }
        if (found == false)
        {
            cout << "Tidak ada data node dalam range tersebut!" << endl;
        }
    }
    cout << endl;
}
```

### File main.cpp
```C++
#include "list.h"
#include <iostream>
using namespace std;

int main(){
		linkedlist List;
    address nodeA, nodeB, nodeC, nodeD, nodeE = Nil;
    createList(List);

    nodeA = alokasi("Dhimas", "2311102151", 20);
    nodeB = alokasi("Arvin", "2211110014", 21);
    nodeC = alokasi("Rizal", "2311110029", 20);
    nodeD = alokasi("Satrio", "2211102173", 21);
    nodeE = alokasi("Joshua", "2311102133", 21);

    insertFirst(List, nodeA);
    insertLast(List, nodeB);
    insertAfter(List, nodeC, nodeA);
    insertAfter(List, nodeD, nodeC);
    insertLast(List, nodeE);

    cout << "--- ISI LIST SETELAH DILAKUKAN INSERT ---" << endl;
    printList(List);
    cout << "jumlah node : " << nbList(List) << endl;
    cout << endl;

    // updateFirst(List);
    // cout << "--- ISI LIST SETELAH DILAKUKAN UPDATE FIRST ---" << endl;
    // printList(List);

    // updateLast(List);
    // cout << "--- ISI LIST SETELAH DILAKUKAN UPDATE LAST ---" << endl;
    // printList(List);

    updateAfter(List, nodeC);
    cout << "--- ISI LIST SETELAH DILAKUKAN UPDATE AFTER ---" << endl;
    printList(List);

    updateByNim(List, "2211102173");
    cout << "--- ISI LIST SETELAH DILAKUKAN UPDATE BY NIM ---" << endl;
    printList(List);
    return 0;
}
```
### 1. Implementasi ADT dan Operasi Dasar Singly Linked List
## source code unguided 1
## singlylist2.h 
```C++
#ifndef SINGLYLIST_H
#define SINGLYLIST_H

#define Nil NULL

typedef int infotype;

typedef struct elmlist *address;

struct elmlist {
    infotype info;
    address next;
};

struct List {
    address first;
};

void createList(List &L);
address alokasi(infotype x);
void dealokasi(address &P);
void printInfo(List L);
void insertFirst(List &L, address P);

address findElm(List L, infotype x);
int sumInfo(List L);

#endif
```
## singlylist2.cpp
```C++
#include <iostream>
#include "singlylist2.h"

using namespace std;

void createList(List &L) {
    L.first = Nil;
}

address alokasi(infotype x) {
    address P = new elmlist;
    if (P != Nil) {
        P->info = x;
        P->next = Nil;
    }
    return P;
}

void dealokasi(address &P) {
    delete P;
    P = Nil;
}

void printInfo(List L) {
    address P = L.first;
    while (P != Nil) {
        cout << P->info << " ";
        P = P->next;
    }
    cout << endl;
}

void insertFirst(List &L, address P) {
    P->next = L.first;
    L.first = P;
}

address findElm(List L, infotype x) {
    address P = L.first;
    while (P != Nil) {
        if (P->info == x) {
            return P;
        }
        P = P->next;
    }
    return Nil;
}

int sumInfo(List L) {
    int total = 0;
    address P = L.first;
    while (P != Nil) {
        total += P->info;
        P = P->next;
    }
    return total;
}
```
## main1.cpp
```C++
#include <iostream>
#include "singlylist2.h"

using namespace std;

int main() {
    List L;
    address P1, P2, P3, P4, P5;
    
    createList(L);
    
    P1 = alokasi(2);
    insertFirst(L, P1);
    
    P2 = alokasi(0);
    insertFirst(L, P2);
    
    P3 = alokasi(8);
    insertFirst(L, P3);
    
    P4 = alokasi(12);
    insertFirst(L, P4);
    
    P5 = alokasi(9);
    insertFirst(L, P5);
    
    cout << "=== LATIHAN 2: PRINT INFO ===" << endl;
    printInfo(L);
    cout << endl;
    
    cout << "=== LATIHAN 3: SEARCHING ===" << endl;
    address found = findElm(L, 8);
    if (found != Nil) {
        cout << "8 ditemukan dalam list" << endl;
    } else {
        cout << "8 tidak ditemukan dalam list" << endl;
    }
    cout << endl;
    
    cout << "=== LATIHAN 4: TOTAL INFO ===" << endl;
    int total = sumInfo(L);
    cout << "Total info dari kelima elemen adalah " << total << endl;
    
    return 0;
}
```
### Output unguided 1 :

##### Output Soal 1

![Screenshot Output Unguided 1_1](https://github.com/ericstwn/109082500197_Eric-Setiawan_Modul-5/blob/main/109082500197_ERIC%20SETIAWAN_MODUL%205/MODUL%205/Output/soal1.png)

## penjelasan unguided 1
Program ini lanjutan dari singly linked list sebelumnya, sekarang ditambah fitur cari data dan jumlahin isinya. Kodenya dipecah jadi tiga file. singlylist2.h isinya struct elmlist, struct List, dan daftar fungsi. File .cpp fungsinya berisi createList, alokasi, insertFirst, dan printInfo buat bikin dan nampilin list, ditambah findElm buat nyari angka satu per satu dari depan, dan sumInfo buat jumlahin semua isinya. main.cpp masukin angka 2, 0, 8, 12, dan 9 dari depan, jadi yang tampil 9 12 8 0 2. Setelah itu program nyari angka 8 (ketemu), lalu ngitung totalnya yaitu 31.

## Kesimpulan

Berdasarkan praktikum ini, dapat disimpulkan bahwa Singly Linked List dapat digunakan untuk mengelola data secara dinamis menggunakan pointer. Melalui implementasi bahasa C++, praktikum ini memberikan pemahaman tentang proses penambahan, penghapusan, perubahan, pencarian, dan penjumlahan data pada node. Dengan memahami operasi tersebut, pengelolaan data menjadi lebih fleksibel dan terstruktur sesuai kebutuhan program.

## Referensi

[1] Website Pembelajaran C++
cplusplus.com - Tutorial komprehensif C++ dengan referensi library standar
learncpp.com - Panduan pembelajaran C++ dari dasar hingga tingkat lanjut
geeksforgeeks.org - Tutorial C++, struktur data, dan algoritma dengan contoh kode
tutorialspoint.com - Tutorial interaktif C++ dan struktur data untuk pemula

<br>[2] Buku Referensi
Malik, D.S. (2017). Data Structures Using C++ - Fokus pada implementasi struktur data dengan C++
Lippman, B.E. dkk. (2012). C++ Primer - Panduan komprehensif untuk belajar C++
Horton, I. (2013). Ivor Horton's Beginning C++ - Pengenalan C++ dari dasar dengan mudah
Cormen, T.H., dkk. (2009). Introduction to Algorithms - Referensi algoritma dan struktur data

[3] Video Pembelajaran C++
Programming with Mosh - Tutorial C++ interaktif untuk pemula
Jenny's Lectures CS IT - Tutorial struktur data menggunakan C++ dengan penjelasan detail
The Cherno - Penjelasan mendalam tentang C++ dan konsep programming

