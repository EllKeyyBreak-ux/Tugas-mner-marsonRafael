#include <iostream>
using namespace std;

int main() {
    int jml_kue = 5;
    int baki_a = 2;
    int baki_b = 3;
    int hrg_baki = 25000;
    int hrg_satuan = 250;
    int bonus_kue = 10;
    float potongan = 0.1;

    float hasil_a = baki_a * 2 * hrg_baki;
    float hasil_b = (baki_b * 3 * hrg_baki) - (baki_b * 3 * hrg_baki * potongan);
    float hasil_tambahan = bonus_kue * jml_kue * hrg_satuan;
    float total = hasil_a + hasil_b + hasil_tambahan;

    cout << "Pendapatan: Rp " << total << endl;

    return 0;
}
