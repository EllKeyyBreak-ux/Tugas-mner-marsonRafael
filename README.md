#include <iostream>
using namespace std;

int main() {
    int Kue = 5;
    int baki2 = 2;
    int baki3 = 3;
    int harga_baki = 25000;
    int harga_pcs = 250;
    int kue_tambahan = 10;
    float diskon10 = 0.1;

    float total_2baki = (baki2 * 2 * harga_baki);
    float total_3baki = (baki3 * 3 * harga_baki) * (1 - diskon10);
    float total_kue_tambahan = (kue_tambahan * Kue * harga_pcs);
    float duit_di_terima = total_2baki + total_3baki + total_kue_tambahan;

    cout << "Detail Penjualan:\n";
    cout << "2 Baki: Rp " << total_2baki << endl;
    cout << "3 Baki: Rp " << total_3baki << endl;
    cout << "Kue Tambahan: Rp " << total_kue_tambahan << endl;
    cout << "Total: Rp " << duit_di_terima << endl;

    return 0;
}
