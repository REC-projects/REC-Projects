# Hướng dẫn đóng góp (Contributing Guidelines)

Cảm ơn bạn đã dành thời gian và tâm huyết đóng góp vào kho lưu trữ dự án của **Robotics and Electronics Club (REC)**! 

Để đảm bảo các file bản vẽ kỹ thuật, mã nguồn MATLAB/Simulink và tài liệu hướng dẫn luôn được sắp xếp khoa học, dễ tra cứu và tránh xung đột dữ liệu giữa các thành viên, vui lòng tuân thủ các quy tắc dưới đây.

---

## Mục lục
1. [Quy tắc chung](#1-quy-tắc-chung)
2. [Quy trình làm việc với Git](#2-quy-trình-làm-việc-với-git)
3. [Quy tắc sắp xếp thư mục và đặt tên file](#3-quy-tắc-sắp-xếp-thư-mục-và-đặt-tên-file)
4. [Lưu ý riêng cho Code MATLAB & Bản vẽ CAD](#4-lưu-ý-riêng-cho-code-matlab--bản-vẽ-cad)
5. [Quy tắc viết Commit Message](#5-quy-tắc-viết-commit-message)
6. [Quy trình tạo Pull Request (PR)](#6-quy-trình-tạo-pull-request-pr)
7. [Báo lỗi và đề xuất ý tưởng (Issues)](#7-báo-lỗi-và-đề-xuất-ý-tưởng-issues)

---

## 1. Quy tắc chung

* **Không push trực tiếp lên nhánh `main`:** Nhánh `main` luôn chứa phiên bản ổn định nhất đã được kiểm duyệt. Mọi thay đổi đều phải thực hiện trên một nhánh (branch) riêng và gộp vào thông qua **Pull Request (PR)**.
* **Tôn trọng cấu trúc dự án:** Chỉ lưu trữ file đúng thư mục quy định của từng dự án (hiện tại là `projects/crane-project/`).
* **Không đẩy file rác lên repo:** Đảm bảo bạn không vô tình commit các file tạm, file cache, file autosave của MATLAB hoặc phần mềm CAD. (Kiểm tra kỹ file `.gitignore`).

---

## 2. Quy trình làm việc với Git

### Bước 1: Tải repository về máy (Clone)
Nếu bạn chưa có bản sao dự án trên máy tính (có thể chạy được trên terminal window):
```bash
git clone <đường-dẫn-repo-của-CLB>
cd <tên-thư-mục-repo>
```

### Bước 2: Cập nhật phiên bản mới nhất từ `main`
Trước khi bắt đầu bất kỳ công việc mới nào, hãy đảm bảo máy bạn đang có dữ liệu mới nhất:
```bash
git checkout main
git pull origin main
```

### Bước 3: Tạo nhánh (branch) mới
Đặt tên nhánh theo định dạng: `<loại>/<tên-ngắn-gọn-không-dấu>`
* `new-feature/...` : Thêm code, tính năng hoặc mô phỏng mới (VD: `new-feature/crane-pid-control`)
* `cad/...` : Thêm hoặc chỉnh sửa bản vẽ kỹ thuật (VD: `cad/crane-boom-drawing`)
* `docs/...` : Cập nhật tài liệu hướng dẫn, báo cáo, BOM (VD: `docs/crane-assembly-guide`)
* `fix/...` : Sửa lỗi code hoặc bản vẽ (VD: `fix/matlab-matrix-error`)

```bash
git checkout -b feat/crane-pid-control
```

### Bước 4: Thực hiện thay đổi và Commit
Kiểm tra các file bạn đã thay đổi trước khi lưu:
```bash
git status
git add .
git commit -m "Add: MATLAB script for crane PID controller"
```

### Bước 5: Đẩy nhánh lên GitHub (Push)
```bash
git push origin feat/crane-pid-control
```

---

## 3. Quy tắc sắp xếp thư mục và đặt tên file

### Phân loại đúng thư mục (áp dụng cho dự án Crane)
* `projects/crane-project/cad-drawings/` : Chứa bản vẽ 2D/3D, file gia công (`*.dwg`, `*.dxf`, `*.step`, `*.iges`, `*.sldprt`, `*.sldasm`, `*.f3d`, `*.pdf`).
* `projects/crane-project/matlab/` : Chứa mã nguồn và file mô phỏng (`*.m`, `*.slx`, `*.mat`, `*.mlx`).
* `projects/crane-project/instructions/` : Chứa hướng dẫn lắp ráp, danh sách vật tư (BOM), sơ đồ đấu nối điện, báo cáo kỹ thuật.
* `projects/crane-project/media/` : Chứa hình ảnh, sơ đồ minh họa hoặc video ngắn về quá trình thử nghiệm.

### Quy tắc đặt tên file
* **KHÔNG dùng tiếng Việt có dấu, KHÔNG dùng khoảng trắng và ký tự đặc biệt.**
* Sử dụng dấu gạch dưới (`_`) hoặc dấu gạch ngang (`-`) để nối từ.
* Đánh số phiên bản rõ ràng nếu cần lưu nhiều bản (`v1`, `v2`, `v1.1`).

| ✅ Nên dùng | ❌ Tránh dùng |
| :--- | :--- |
| `crane_base_plate_v2.step` | `bản vẽ đế cẩu mới nhất.step` |
| `kinematics_simulation.m` | `code mo phong (1).m` |
| `assembly_instruction_en.pdf` | `huong dan lap rap final final.pdf` |

---

## 4. Lưu ý riêng cho Code MATLAB & Bản vẽ CAD

### Đối với Code MATLAB / Simulink
* Luôn ghi chú thích (comment) ở đầu file `.m` về: **Tác giả, ngày cập nhật, mục đích của file, và các biến đầu vào/đầu ra**.
* Ghi rõ phiên bản MATLAB đã dùng để kiểm thử (ví dụ: `R2022b`) và các Toolbox cần thiết (nếu có).
* Đảm bảo code chạy không báo lỗi trên máy của bạn trước khi tạo Pull Request.

### Đối với Bản vẽ kỹ thuật (CAD)
* **Xuất kèm định dạng chung:** Ngoài file gốc (như `.sldprt`, `.dwg`), hãy cố gắng xuất thêm một bản **`.pdf`** (cho bản vẽ 2D) hoặc **`.step`** (cho mô hình 3D) để các thành viên khác có thể xem nhanh mà không cần cài đúng phần mềm đó.
* **Giới hạn dung lượng của GitHub:** GitHub không cho phép tải lên file đơn lẻ lớn hơn **100MB**. Với các file lắp ráp quá nặng hoặc video thử nghiệm dung lượng cao, hãy tải lên Google Drive của CLB và chèn đường link vào file `README.md` của dự án.

---

## 5. Quy tắc viết Commit Message

Commit message cần ngắn gọn, súc tích (dưới 72 ký tự) và tuân theo cấu trúc `<Loại>: <Nội dung>`:

* `Add:` Thêm file, mô hình, bản vẽ hoặc chức năng mới.
  * *VD:* `Add: 3D CAD model for crane hook`
* `Update:` Cập nhật, tối ưu code, bản vẽ hoặc tài liệu đã có.
  * *VD:* `Update: assembly instruction with new wiring diagram`
* `Fix:` Sửa lỗi trong code MATLAB hoặc sai sót kích thước trên bản vẽ.
  * *VD:* `Fix: inverse kinematics angle calculation error`
* `Remove:` Xóa các file không còn sử dụng hoặc file dư thừa.
  * *VD:* `Remove: obsolete test script`

---

## 6. Quy trình tạo Pull Request (PR)

Sau khi đã `push` nhánh của bạn lên GitHub:
1. Mở trang repository của CLB trên GitHub.
2. Nhấn nút màu xanh **Compare & pull request**.
3. Đặt tiêu đề PR rõ ràng và điền mô tả ngắn gọn gồm:
   * **Mục đích:** Bạn đã thêm/sửa gì?
   * **File bị ảnh hưởng:** Liệt kê các thư mục/file chính.
   * **Ghi chú kiểm thử:** Đã chạy thử thành công trên MATLAB phiên bản nào hoặc đã kiểm tra va chạm trên CAD chưa?
4. Chờ trưởng nhóm hoặc người phụ trách repository duyệt (review) và gộp (merge) vào nhánh `main`.
5. Sau khi PR được merge, bạn có thể xóa nhánh cũ trên GitHub để repository luôn gọn gàng.

---

## 7. Báo lỗi và đề xuất ý tưởng (Issues)

Nếu bạn phát hiện lỗi trong code MATLAB, sai số trong bản vẽ cơ khí, thiếu thông tin trong hướng dẫn lắp ráp hoặc có ý tưởng cải tiến dự án:
1. Chuyển sang tab **Issues** trên repository.
2. Nhấn **New issue**.
3. Mô tả chi tiết vấn đề gặp phải (đính kèm ảnh chụp màn hình thông báo lỗi, đoạn code hoặc vùng bản vẽ bị sai nếu có).
4. Gắn nhãn (Label) phù hợp như `bug`, `documentation`, `enhancement` để mọi người dễ theo dõi.

---

Cảm ơn bạn đã chung tay xây dựng và phát triển **Robotics and Electronics Club (REC)**! 🚀
