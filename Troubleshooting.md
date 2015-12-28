### DNS resolver

### Dlink firmware

### Kompiler untuk cross compile

Ketika awal masa kompilasi kernel, terdapat beberapa masalah yang ditemui, kemudian untuk melakukan troubleshooting, saya memutuskan untuk membuat sebuah program sederhana:

```bash
$vim aa.c
int main() {
    return 0;
}
```
Lakukan kompilasi program tersebut pada host dengan kompiler yang ingin dicoba dan juga pada gcc yang ada pada rasberry pi, cocokkan file executable keduanya dengan menggunakan command `file` jika sama berarti kompiler yang digunakan sudah tepat.
