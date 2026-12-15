1) firmware_thu_hoach.zip — giải nén ra thư mục gồm:
• thu_hoach_robot/ → CODE CHÍNH. Mở bằng Arduino IDE: File > Open > chọn file
  thu_hoach_robot.ino. 
  Gồm 7 file: 
  + file .ino (file chính),
  + config.h (TOÀN BỘ
  thông số — sau này chốt BOM chỉ sửa số trong file này, không sửa file khác),
  
  5 module:
  + truc_z (trục nâng hạ),
  + canh_tay (4 servo gắp),
  +  xe (động cơ bánh),
  + giao_pi (nói chuyện với Raspberry Pi(ĐIỀU KHIỂN 2 CAMERA NHẬN DIỆN HÌNH ẢNH),
  + chu_trinh (thứ tự các bước hái 1 trái).
  ⚠️ Không đổi tên thư mục/file — Arduino IDE cần đúng tên mới mở được.
  • test/ → bộ kiểm tra chạy trên máy tính, không liên quan robot, CHƯA CẦN MỞ.
  • README.md → ghi chú tóm tắt của bộ code.
2) Hai file hướng dẫn:
• Bat_dau_nhanh_Sau_giai_nen_lam_gi.PDF → ĐỌC ĐẦU TIÊN: giải nén xong làm gì TỪNG BƯỚC — mở code vào IDE,
  nạp lên board, gõ lệnh thử, sửa 3 lỗi hay gặp nhất.
• Huong_dan_bo_code_khung_ESP32.docx → đọc khi cần hiểu sâu: từng module làm
  gì, bảng gán chân GPIO cần chốt với nhóm cơ khí, bảng thông số phải điền khi
  chốt linh kiện, quy tắc an toàn điện.
