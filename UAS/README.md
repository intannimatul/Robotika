# UAS Robotika - Kendali & Surveillance Robot BNU Gen 2 dengan YOLOv8

Repositori ini berisi tugas UAS mata kuliah Robotika. Di proyek ini dipakai satu metode AI yaitu **YOLOv8** (`yolov8n.pt`) dengan bantuan OpenCV untuk dua keperluan sekaligus: mendeteksi objek secara real-time lewat kamera (**surveillance**) dan mengirim perintah gerak ke robot BNU Gen 2 berbasis ESP32 (**kendali**).

## Isi Folder

- `1. Source Code/`
  - `firmware_robot_bnu_gen2.ino` — program ESP32 untuk menggerakkan motor lewat serial.
  - `kontrol_manual.py` — program uji manual dari keyboard (`1` maju, `2` kiri, `3` kanan, `4` mundur, `0` berhenti).
  - `robot_yolov8.py` — program utama yang menghubungkan deteksi YOLOv8 ke perintah serial ESP32.
  - `test_webcam_yolo.py` — skrip untuk ngetes deteksi YOLOv8 di webcam laptop tanpa robot.
  - `yolov8n.pt` — file model pre-trained YOLOv8n.
  - `Dokumentasi/` — screenshot hasil pengujian.
- `2. Paper dan Presentasi/`
  - `Draft_Paper_UAS_Robotika.pdf` — draft paper UAS.
  - `Slide_Presentasi_UAS.pdf` — file presentasi.
- `3. Video Demo/`
  - `demo_uas.mp4` — rekaman demo robot.
  - `LINK_VIDEO_DEMO.md` — link video presentasi dan demo.

## Cara Kerja Singkat

1. **Kontrol Manual (`kontrol_manual.py`)**
   Dipakai untuk memastikan komunikasi serial di baudrate `115200` berjalan lancar. Karakter yang dikirim: `1` (maju), `2` (kiri), `3` (kanan), `4` (mundur), `0` (berhenti).

2. **Deteksi dan Kendali Otomatis (`robot_yolov8.py`)**
   Kamera membaca gambar ukuran `640x480` lalu dideteksi pakai model `yolov8n.pt`.
   - Kalau nilai confidence > `0.70`, program kirim `'0'` (robot berhenti).
   - Kalau di bawah atau sama dengan `0.70`, program kirim `'1'` (robot maju).

3. **Uji Webcam Mandiri (`test_webcam_yolo.py`)**
   Dipakai buat menguji fungsi surveillance langsung dari laptop:
   ```bash
   pip install ultralytics opencv-python
   python test_webcam_yolo.py
