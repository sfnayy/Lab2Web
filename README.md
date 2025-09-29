<h1>Jawaban Pertanyaan</h1>
<p>1. saya melakukan eksperimen dengan mengubah bentuk button nya menjadi sedikit rounded, dengan menambahkan border radius nya menjadi 8px</p>
<img width="241" height="159" alt="Screenshot 2025-09-29 134323" src="https://github.com/user-attachments/assets/87f94554-0ac4-4835-8ab2-50c945eae25f" />

<p>2. Perbedaan pendeklarasian h1 {...} dan #intro h1 {...} adalah:
<br>
- h1 {...} akan berlaku kepada seluruh elemen h1 pada file HTML.
<br>
- #intro h1 {...} hanya akan berlaku pada elemen h1 yang berada dalam elemen dengan id=intro. jadi lebih spesifik.
</p>
<p>3. yang akan ditampilkan adalah inline css terlebih dahulu karna ditulis langsung pada elemen html nya.
<br>
urutan prioritasnya adalah:
<br>
-inline css = ditulis langsung dalam elemen html.
<br>
-internal css = ditulis pada tag style di dalam tag head pada file HTML.
<br>
-eksternal css = file css yang dipanggil dengan tag link.
</p>
4.kalau sebuah elemen memiliki id dan juga class maka deklarasi id yang akan dipakai. karena ID lebih kuat daripada class karena aturan CSS specificity,
di mana selector ID punya bobot 100 sedangkan class hanya 10, sehingga deklarasi ID akan selalu menang jika terjadi konflik gaya pada elemen yang sama.
<hr>
<h1>Laporan Praktikum</h1>
<img width="674" height="473" alt="Screenshot 2025-09-29 122141" src="https://github.com/user-attachments/assets/1df6f3f5-f207-4ab7-9067-4b0c5d30eb2d" />
<p>Membuat dokumen HTML terlebih dahulu.</p>
<hr>
<img width="704" height="465" alt="Screenshot 2025-09-29 122739" src="https://github.com/user-attachments/assets/5bb647ad-d414-4c5c-b472-496844b27c35" />
<p>Mendeklarasikan internal css pada bagian tag head pada dokumen HTML dengan tag style.</p>
<hr>
<img width="690" height="446" alt="Screenshot 2025-09-29 122910" src="https://github.com/user-attachments/assets/298590bc-4843-41d9-b825-4465625761b1" />
<p>Menambahkan inline css pada tag p untuk mengubah text align menjadi center dan mengubah warna font nya.</p>
<hr>
<img width="675" height="594" alt="Screenshot 2025-09-29 123345" src="https://github.com/user-attachments/assets/97424d4f-f108-47f1-b221-b48d18891dc7" />
<p>Membuat file eksternal css untuk mengubah bagian nav. Lalu memanggil file css tersebut dengan menambahkan tag link pada tag head document HTML, dengan href menuju ke file eksternal css tadi.</p>
<hr>
<img width="679" height="527" alt="Screenshot 2025-09-29 123911" src="https://github.com/user-attachments/assets/a6057818-6f0c-486f-b677-0fc46a0bc503" />
<p>Menambahkan class selector dan ID selector pada css eksternal. disini kita mendeklarasikan selector ID seperti #intro dan #intro h1. dan mendeklarasikan selector class 
seperti .button dan .btn-primary .</p>
