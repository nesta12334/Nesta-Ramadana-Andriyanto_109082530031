# <h1 align="center">Laporan Praktikum Modul 10 - Tree (Bagian Pertama)</h1>
<p align="center">Nesta Ramadana Andriyanto - 109082530031</p>

## Dasar Teori

Berbeda dengan struktur data linear seperti *linked list*, *stack*, dan *queue*, **Tree** merupakan struktur data non-linear yang merepresentasikan hubungan hierarkis antar elemen. Secara matematis, *tree* digambarkan sebagai suatu graf tak berarah terhubung yang tidak mengandung sirkuit (*acyclic*) [2]. Sebuah *tree* memiliki karakteristik utama: dapat berupa *empty tree* (kosong), memiliki tepat satu simpul tanpa pendahulu yang disebut akar (*root*), dan setiap simpul lainnya hanya memiliki tepat satu simpul pendahulu (*parent*).

### A. Rekursif dalam Struktur Data Tree
Operasi pada struktur data *tree* umumnya diimplementasikan menggunakan fungsi **rekursif**, yaitu sub-program yang memanggil dirinya sendiri selama kondisi pemanggilan dipenuhi. Sebuah sub-program rekursif harus memiliki:
1. **Kondisi Khusus (*Base Case*):** Kondisi yang menyebabkan pemanggilan dirinya berhenti (misalnya saat nilai mencapai `0` atau pointer mencapai `Nil`).
2. **Pemanggilan Diri (*Recursive Step*):** Pemanggilan kembali sub-program dengan parameter yang mendekati kondisi berhenti.

Meskipun penggunaan memori pada rekursif lebih besar untuk menyimpan *activation record* pada *call stack*, pendekatan ini membuat logika penelusuran cabang *tree* jauh lebih ringkas dan mudah dibaca.

### B. Binary Search Tree (BST)
**Binary Tree** adalah jenis *tree* yang setiap simpulnya memiliki maksimal dua anak (*left child* dan *right child*). **Binary Search Tree (BST)** adalah *binary tree* terurut dengan ketentuan:
1. Semua *left child* harus lebih kecil dari *parent*-nya.
2. Semua *right child* harus lebih besar dari *parent*-nya dan *left child*-nya.

### C. Operasi Dasar dan Traversal pada BST
#### 1. Alokasi dan Insert (`alokasi` dan `insertNode`)
Fungsi `alokasi` membuat node baru menggunakan `new`, mengisi data (`info`), dan mengatur pointer `left` serta `right` ke `Nil`. Prosedur `insertNode` menyisipkan node baru ke dalam *tree* secara rekursif dengan membandingkan nilainya terhadap node saat ini: jika lebih kecil diarahkan ke *left subtree*, jika lebih besar diarahkan ke *right subtree*.
#### 2. Searching (`findNode`) dan Ekstremum (`mostLeft`, `mostRight`)
Pencarian pada BST dilakukan dengan menelusuri cabang kiri jika nilai yang dicari lebih kecil dari node saat ini, atau cabang kanan jika lebih besar, hingga nilai ditemukan atau pointer menunjuk `Nil`. Sementara itu, `mostLeft` menelusuri anak kiri terus-menerus untuk mendapatkan nilai terkecil, dan `mostRight` menelusuri anak kanan terus-menerus untuk mendapatkan nilai terbesar.
#### 3. Traversal (*Pre-order*, *In-order*, *Post-order*)
*Traversal* adalah proses mengunjungi seluruh simpul dalam *tree* secara rekursif:
* **Pre-order:** Kunjungi *root*, lalu *subtree* kiri, lalu *subtree* kanan.
* **In-order:** Kunjungi *subtree* kiri, lalu *root*, lalu *subtree* kanan. Pada BST, *in-order traversal* akan menampilkan data secara terurut menaik.
* **Post-order:** Kunjungi *subtree* kiri, lalu *subtree* kanan, lalu *root*.

## Guided

### 1. Rekursif (`rekursif.h`, `rekursif.cpp`, `main1.cpp`)

**rekursif.h**
```c++
#ifndef REKURSIF_H
#define REKURSIF_H


int pangkat_2(int x);

#endif
```

**rekursif.cpp**
```c++
#include "rekursif.h"

int pangkat_2(int x){

    if (x == 0){
        return 1;
    }

    else {
        return 2 * pangkat_2(x - 1);
    }
}
```

**main1.cpp**
```c++
#include <iostream>
#include "rekursif.h"

using namespace std;

int main() {
    int x;

    cout << "Menghitung pangkat 2 secara rekursif" << endl;
    cout << "Masukkan nilai x : ";
    cin >> x;

    if (x < 0) {
        cout << "Nilai x harus lebih besar atau sama dengan 0 " << endl;
    } else {
        cout << "2" << x << "=" << pangkat_2(x) << endl;
    }


    return 0;
}
```
Penjelasan Guided 1
Program ini merupakan implementasi ADT fungsi rekursif untuk menghitung nilai $2^x$ yang dipisah ke dalam tiga file (`rekursif.h`, `rekursif.cpp`, dan `main1.cpp`). Fungsi `pangkat_2` menggunakan `x == 0` sebagai *base case* yang mengembalikan `1`, dan memanggil dirinya sendiri (`2 * pangkat_2(x - 1)`) selama `x > 0`.

### 2. Binary Search Tree (`bst.h`, `bst.cpp`, `main.cpp`)

**bst.h**
```c++
#ifndef BST_H
#define BST_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef struct BST *node;

struct BST
{

    int angka;
    node left, right;
};

typedef node BinTree;
bool isEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preOrder(BinTree tree);
void inOrder(BinTree tree);
void postOrder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deleteTree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif
```

**bst.cpp**
```c++
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}
```

**main.cpp**
```c++
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);
}
```
Penjelasan Guided 2
Program ini mengimplementasikan ADT *Binary Search Tree* secara lengkap menggunakan menu interaktif, meliputi pembuatan *tree*, penyisipan node, penghapusan node (menangani kasus *leaf*, satu *child*, hingga dua *child* menggunakan *successor* `mostLeft`), pencarian data beserta informasi *parent*, *sibling*, dan *child*, traversal (*PreOrder*, *InOrder*, *PostOrder*), serta perhitungan jumlah node (`size`) dan tinggi *tree* (`height`).

## Unguided

### 1. Buatlah ADT Binary Search Tree menggunakan Linked list di dalam file "bstree.h", implementasinya pada file "bstree.cpp", dan cobalah hasil implementasi ADT pada file "main.cpp"

**bstree.h**
```C++
#ifndef BSTREE_H
#define BSTREE_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

#endif
```

**bstree.cpp**
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address nodeBaru = new Node;
    nodeBaru->info = x;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
}

address findNode(infotype x, address root) {
    if (root == Nil) {
        return Nil;
    } else if (x == root->info) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root == Nil) {
        return;
    }
    printInorder(root->left);
    cout << root->info << " - ";
    printInorder(root->right);
}
```

**main.cpp**
```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    printInorder(root);
    return 0;
}
```
### Output Unguided 1 :

##### Output 1
<img width="734" height="93" alt="image" src="https://github.com/user-attachments/assets/62b82e1f-d334-4fa4-bf7f-2ea692eb2143" />

Program menginisialisasi `root = Nil`, kemudian menyisipkan angka `1, 2, 6, 4, 5, 3, 6, 7` menggunakan prosedur rekursif `insertNode` yang memanggil `alokasi` ketika menemukan posisi `Nil`. Seperti pada *guided*, jika nilai yang dimasukkan sama dengan `root->info` (angka `6` yang kedua), data tidak dimasukkan lagi sehingga tidak terjadi duplikasi. Prosedur `printInorder` menelusuri *subtree* kiri, mencetak `root->info`, lalu *subtree* kanan sehingga menghasilkan urutan `1 - 2 - 3 - 4 - 5 - 6 - 7 -`.

### 2. Buatlah fungsi untuk menghitung jumlah node (`hitungJumlahNode`), total info (`hitungTotalInfo`), dan kedalaman maksimal (`hitungKedalaman`)

Tambahan prototype pada **bstree.h**
```C++
int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start);
int hitungKedalaman(address root, int start);
```

Tambahan implementasi pada **bstree.cpp**
```C++
int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    } else {
        return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
    }
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        return root->info + hitungTotalInfo(root->left, 0) + hitungTotalInfo(root->right, 0) + start;
    }
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        int hl = hitungKedalaman(root->left, start + 1);
        int hr = hitungKedalaman(root->right, start + 1);
        int maxDepth;
        if (hl > hr) {
            maxDepth = hl;
        } else {
            maxDepth = hr;
        }
        return maxDepth;
    }
}
```

Tambahan pemanggilan pada **main.cpp** (setelah `printInorder(root);`)
```C++
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah Node : " << hitungJumlahNode(root) << endl;
    cout << "total : " << hitungTotalInfo(root, 0) << endl;
```
### Output Unguided 2 :

##### Output 2
<img width="733" height="120" alt="image" src="https://github.com/user-attachments/assets/447f95a0-6547-4bf5-943a-bdeeca4f8c67" />

Ketiga fungsi menggunakan pola rekursif yang sama dengan fungsi `size` dan `height` pada *guided*:
* `hitungJumlahNode` menjumlahkan `1` untuk setiap node yang dikunjungi beserta jumlah node di cabang kiri dan kanannya, menghasilkan `7`.
* `hitungTotalInfo` mengakumulasikan nilai `info` dari setiap node secara rekursif ($1 + 2 + 3 + 4 + 5 + 6 + 7$), menghasilkan `28`.
* `hitungKedalaman` meneruskan nilai `start + 1` setiap kali turun satu tingkat ke anak kiri maupun kanan, lalu membandingkan nilai terbesarnya (`hl > hr`), menghasilkan kedalaman maksimal `5` sesuai lintasan terpanjang pada ilustrasi *tree* di modul (`1 - 2 - 6 - 4 - 3` atau `1 - 2 - 6 - 4 - 5`).

### 3. Print tree secara pre-order dan post-order

Tambahan prototype pada **bstree.h**
```C++
void printPreorder(address root);
void printPostorder(address root);
```

Tambahan implementasi pada **bstree.cpp**
```C++
void printPreorder(address root) {
    if (root == Nil) {
        return;
    }
    cout << root->info << " - ";
    printPreorder(root->left);
    printPreorder(root->right);
}

void printPostorder(address root) {
    if (root == Nil) {
        return;
    }
    printPostorder(root->left);
    printPostorder(root->right);
    cout << root->info << " - ";
}
```

Tambahan pemanggilan pada **main.cpp** (setelah output total)
```C++
    cout << "Pre-order : ";
    printPreorder(root);
    cout << endl;

    cout << "Post-order : ";
    printPostorder(root);
    cout << endl;
```
### Output Unguided 3 :

##### Output 3
<img width="731" height="105" alt="image" src="https://github.com/user-attachments/assets/629cb0e0-e15a-433c-a4d3-76f026101d64" />

Mengikuti pola traversal pada *guided*, `printPreorder` mencetak `root->info` terlebih dahulu sebelum menelusuri `root->left` dan `root->right` (*Root - Left - Right*), sedangkan `printPostorder` menelusuri `root->left` dan `root->right` terlebih dahulu sebelum mencetak `root->info` (*Left - Right - Root*).

## Kesimpulan
Pada praktikum Modul 10 ini, konsep rekursif dan struktur data *Binary Search Tree* (BST) berhasil diimplementasikan ke dalam file terpisah (`*.h`, `*.cpp`, dan `main.cpp`). Penggunaan rekursi mempermudah penelusuran cabang *tree* pada operasi penyisipan (`insertNode`), pencarian (`findNode`), traversal (*Pre-order*, *In-order*, *Post-order*), serta perhitungan jumlah node, total nilai info, dan kedalaman *tree*. Penelusuran *In-order* pada BST terbukti menghasilkan urutan elemen yang terurut dari nilai terkecil hingga terbesar.

## Referensi
[1] Wijoyo, A., Prasetiyo, A. R., Salsabila, A. A., Nife, K., Murni, & Nadapdap, P. B. (2024). "Evaluasi Efisiensi Struktur Data Linked List pada Implementasi Sistem Antrian". JRIIN: Jurnal Riset Informatika dan Inovasi, 1(12), 1244–1246.
<br>[2] Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). *Introduction to Algorithms* (4th ed.). MIT Press.
<br>[3] Tim Asisten Praktikum Struktur Data. (2024). *Modul 10: Tree (Bagian Pertama)*. Fakultas Informatika, Telkom University.
