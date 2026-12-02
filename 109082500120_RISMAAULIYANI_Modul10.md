# LAPORAN PRAKTIKUM STRUKTUR DATA
## MODUL 10 – TREE (BAGIAN PERTAMA)

**Nama** : Risma Auliyani
**NIM** : 109082500120
**Kelas** : S1IF-13-01

Telkom University Purwokerto – 2026

---

## I. TUJUAN

1. Memahami konsep penggunaan fungsi rekursif.
2. Mengimplementasikan bentuk-bentuk fungsi rekursif.
3. Mengaplikasikan struktur data tree dalam sebuah kasus pemrograman.
4. Mengimplementasikan struktur data tree, khususnya Binary Tree, dalam bahasa C++.

---

## II. DASAR TEORI

Rekursif adalah proses di mana sebuah fungsi memanggil dirinya sendiri. Fungsi rekursif harus punya dua hal, yaitu kondisi berhenti (supaya pemanggilan tidak berlangsung terus) dan pemanggilan diri sendiri dengan parameter yang berubah. Rekursif membuat kode lebih singkat dan mudah dibaca, tapi memakan memori lebih banyak karena setiap pemanggilan menyimpan activation record.

Tree adalah struktur data non-linear yang terdiri dari node-node dengan satu root (akar), dan setiap node selain root hanya punya satu parent. Beberapa istilah penting pada tree: parent, child, sibling, leaf (node tanpa anak), internal node, derajat, dan tinggi (height).

Binary Tree adalah tree yang setiap node-nya punya paling banyak dua anak (kiri dan kanan). Binary Search Tree (BST) adalah binary tree terurut dengan aturan: semua anak kiri lebih kecil dari parent-nya, dan semua anak kanan lebih besar dari parent-nya. Karena aturan ini, operasi insert dan search bisa dilakukan dengan membandingkan nilai lalu bergerak ke kiri atau ke kanan.

Operasi pada BST yang dipakai di praktikum ini:

- **Insert** : menambah node baru; nilai lebih kecil masuk ke subtree kiri, lebih besar masuk ke subtree kanan.
- **Search** : mencari nilai dengan membandingkan dari root, lalu turun ke kiri atau kanan.
- **Delete** : menghapus node; ada tiga kasus, yaitu node daun, node dengan satu anak, dan node dengan dua anak.
- **Most-left / Most-right** : mencari node paling kiri (nilai terkecil) dan paling kanan (nilai terbesar).
- **Traversal** : menelusuri seluruh node. Pre-order (root, kiri, kanan), In-order (kiri, root, kanan), dan Post-order (kiri, kanan, root).

---

## III. GUIDED

Guided terdiri dari dua bagian. Guided 1 membuat fungsi rekursif untuk menghitung pangkat 2. Guided 2 mengimplementasikan Binary Search Tree dengan operasi insert, search, traversal (pre-order, in-order, post-order), delete, most-left, most-right, serta penghitungan size dan height.

### Guided 1 – Rekursif Pangkat 2

**rekursif.h**

```cpp
#ifndef REKURSIF_H
#define REKURSIF_H

//Deklarasi fungsi rekursi pangkat 2
int pangkat_2(int x);

#endif
```

**rekursif.cpp**

```cpp
#include "rekursif.h"

// Implementasi fungsi rekursif pangkat 2.
int pangkat_2(int x) {
    // Kondisi khusus (base case).
    if (x == 0) {
        return 1;
    }
    // Pemanggilan fungsi itu sendiri (recursive case).
    else {
        return 2 * pangkat_2(x - 1);
    }
}
```

**main.cpp**

```cpp
#include <iostream>
#include "rekursif.h"

using namespace std;

int main() {
    int x;

    cout << "Menghitung pangkat 2 secara rekursif" << endl;
    cout << "Masukkan nilai x: ";
    cin >> x;

    if (x < 0) {
        cout << "Nilai x harus lebih besar atau sama dengan 0" << endl;
    } else {
        cout << "2^" << x << " = " << pangkat_2(x) << endl;
    }

    return 0;
}
```

**Output Guided 1**

![Output Guided 1](https://github.com/rismaauliyani12-arch/MODUL-10/blob/main/Screenshot%202026-12-02%20163657.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-10/blob/main/Screenshot%202026-12-02%20163657.png

**Penjelasan Guided 1**

- Fungsi `pangkat_2` punya base case `x == 0` yang mengembalikan 1, sesuai rumus 2^0 = 1.
- Kalau `x` lebih dari 0, fungsi memanggil dirinya sendiri dengan `x - 1` lalu mengalikan hasilnya dengan 2, jadi 2^x = 2 * 2^(x-1).
- Di `main.cpp`, nilai `x` dicek dulu. Kalau negatif, program menampilkan pesan dan tidak memanggil fungsi, supaya rekursi tidak berjalan tanpa henti.

### Guided 2 – Binary Search Tree

**bst.h**

```cpp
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

```cpp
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

// bjorka was here
```

**main.cpp**

```cpp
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

    return 0;
}
```

**Output Guided 2**

![Output Guided 2](https://github.com/rismaauliyani12-arch/MODUL-10/blob/main/Screenshot%202026-12-01%20115332.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-10/blob/main/Screenshot%202026-12-01%20115332.png

**Penjelasan Guided 2**

- Setiap node bertipe `BST` dengan field `angka`, `left`, dan `right`, dan `BinTree` adalah pointer ke root. `createTree` membuat tree kosong (root = Nil), `isEmpty` mengecek apakah tree kosong, sedangkan `alokasi` dan `dealokasi` membuat dan menghapus node dari memori.
- `insertNode` bekerja rekursif: kalau tree kosong node baru jadi root, kalau angka lebih kecil masuk ke kiri, kalau lebih besar masuk ke kanan. Angka yang sama tidak dimasukkan.
- `searchByData` menelusuri tree secara iteratif sambil mencatat parent. Kalau data ketemu, program menampilkan angka, parent, sibling, serta child kiri dan kanan. Kalau node adalah root, parent ditampilkan sebagai `-`.
- `preOrder` (root, kiri, kanan), `inOrder` (kiri, root, kanan), dan `postOrder` (kiri, kanan, root) adalah tiga cara traversal secara rekursif.
- `deleteNode` menangani empat kasus: node daun (langsung dihapus), node dengan hanya anak kanan atau hanya anak kiri (diganti oleh anaknya), dan node dengan dua anak (diganti nilainya dengan successor, yaitu `mostLeft` dari subtree kanan, lalu successor itu dihapus).
- `mostLeft` mengikuti anak kiri sampai habis (nilai terkecil) dan `mostRight` mengikuti anak kanan sampai habis (nilai terbesar). `deleteTree` menghapus seluruh node secara rekursif.
- `size` menghitung jumlah node dengan rumus 1 + size(kiri) + size(kanan). `height` mengembalikan tinggi tree, dengan nilai -1 untuk tree kosong.
- Di `main.cpp` ada menu berulang (do-while) dengan pilihan 0 sampai 11 yang memanggil fungsi-fungsi di atas lewat `switch`, dan program berhenti saat memilih 0.

---

## IV. UNGUIDED

Pada unguided, dibuat ADT Binary Search Tree menggunakan linked list. Ada tiga soal: membuat ADT BST (alokasi, insertNode, findNode, printInorder), menghitung jumlah node, total info, dan kedalaman tree secara rekursif, serta mencetak tree secara pre-order dan post-order.

**bstree.h**

```cpp
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
#define Nil NULL
using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

// Soal 1
address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

// Soal 2
int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start);
int hitungKedalaman(address root, int start);

// Soal 3
void printPreOrder(address root);
void printPostOrder(address root);

#endif
```

**bstree.cpp**

```cpp
#include "bstree.h"

address alokasi(infotype x) {
    address p = new Node;
    p->info = x;
    p->left = Nil;
    p->right = Nil;
    return p;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
    // x sama dengan info node -> diabaikan (tidak ada duplikat)
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    }
    if (x < root->info) {
        return findNode(x, root->left);
    }
    return findNode(x, root->right);
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    }
    return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    }
    start += root->info;
    start = hitungTotalInfo(root->left, start);
    start = hitungTotalInfo(root->right, start);
    return start;
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    }
    int kiri = hitungKedalaman(root->left, start + 1);
    int kanan = hitungKedalaman(root->right, start + 1);
    return (kiri > kanan) ? kiri : kanan;
}

void printPreOrder(address root) {
    if (root != Nil) {
        cout << root->info << " - ";
        printPreOrder(root->left);
        printPreOrder(root->right);
    }
}

void printPostOrder(address root) {
    if (root != Nil) {
        printPostOrder(root->left);
        printPostOrder(root->right);
        cout << root->info << " - ";
    }
}
```

**main.cpp**

```cpp
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    // ===== Soal 1 & 2 =====
    cout << "Hello World" << endl;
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
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungJumlahNode(root) << endl;
    cout << "total : " << hitungTotalInfo(root, 0) << endl;

    // ===== Soal 3 (tree pada Gambar 10-18) =====
    address root2 = Nil;
    insertNode(root2, 6);
    insertNode(root2, 4);
    insertNode(root2, 7);
    insertNode(root2, 2);
    insertNode(root2, 5);
    insertNode(root2, 1);
    insertNode(root2, 3);

    cout << "\nSoal 3" << endl;
    cout << "Pre-order  : ";
    printPreOrder(root2);
    cout << "\nPost-order : ";
    printPostOrder(root2);
    cout << endl;

    return 0;
}
```

### Output Unguided

![Output Unguided](https://github.com/rismaauliyani12-arch/MODUL-10/blob/main/Screenshot%202026-12-02%20163221.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-10/blob/main/Screenshot%202026-12-02%20163221.png

### Penjelasan Unguided

- **Soal 1** : `alokasi` membuat node baru dengan `left` dan `right` bernilai Nil. `insertNode` bekerja rekursif: kalau tree kosong, node baru jadi root; kalau nilai lebih kecil masuk ke kiri, kalau lebih besar masuk ke kanan. Nilai yang sama (duplikat) diabaikan, makanya insert angka 6 yang kedua tidak menambah node. `findNode` mencari nilai dengan cara yang sama, dan `printInorder` mencetak kiri, root, lalu kanan sehingga hasilnya terurut `1 - 2 - 3 - 4 - 5 - 6 - 7 -`.
- **Soal 2** : `hitungJumlahNode` menjumlahkan 1 (node saat ini) dengan jumlah node di subtree kiri dan kanan. `hitungTotalInfo` menjumlahkan nilai info semua node dengan parameter `start` sebagai penampung hasil, dan totalnya 28. `hitungKedalaman` mengambil nilai terbesar antara kedalaman kiri dan kanan. Karena urutan insert membuat tree condong ke kanan (1 → 2 → 6 → 4 → 3), kedalamannya 5 dan jumlah node 7.
- **Soal 3** : tree pada Gambar 10-18 dibangun dengan insert urutan 6, 4, 7, 2, 5, 1, 3. `printPreOrder` mencetak root, kiri, kanan dengan hasil `6 - 4 - 2 - 1 - 3 - 5 - 7 -`. `printPostOrder` mencetak kiri, kanan, root dengan hasil `1 - 3 - 2 - 5 - 4 - 7 - 6 -`.

---

## V. KESIMPULAN

Dari praktikum ini dapat disimpulkan bahwa fungsi rekursif cocok dipakai pada tree karena struktur tree sendiri berulang (setiap subtree adalah tree juga). Pada Binary Search Tree, operasi insert, search, dan traversal bisa ditulis singkat dengan rekursif. Hasil traversal in-order pada BST selalu terurut naik, dan bentuk tree sangat dipengaruhi urutan data yang dimasukkan, seperti terlihat pada kedalaman tree di soal 2.
