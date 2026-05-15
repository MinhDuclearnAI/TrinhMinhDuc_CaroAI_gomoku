# Cờ Caro-GomokuAI (Người vs Máy)

Chương trình chơi **cờ Caro (Gomoku)** giữa người và máy, sử dụng thuật toán **Minimax** và **Alpha-Beta Pruning** để AI lựa chọn nước đi. Được phát triển trong khuôn khổ bài tập lập trình môn Cơ sở Trí tuệ Nhân tạo.


## Giới thiệu bài toán

Cờ Caro là trò chơi hai người trên bàn cờ ô vuông. Hai người lần lượt đặt quân vào các ô trống, người nào có **4 quân liên tiếp** theo hàng ngang, hàng dọc hoặc đường chéo thì thắng.

Chương trình này xây dựng một AI có khả năng chơi cờ Caro đối kháng với người dùng thực. AI sử dụng thuật toán tìm kiếm có đối thủ (adversarial search) — cụ thể là Minimax và Alpha-Beta Pruning — kết hợp với hàm đánh giá trạng thái bàn cờ để lựa chọn nước đi hợp lý trong thời gian giới hạn.

---


## Cấu trúc dự án

```
TrinhMinhDuc_CaroAI_gomoku/
│
├── assets/                  # Hình ảnh giao diện (bàn cờ, quân cờ, nút bấm)
│   ├── board.jpg
│   ├── black_piece.png
│   ├── white_piece.png
│   ├── button.png
│   └── menu_board.png
│
├── gui/                     # Module giao diện đồ họa (pygame)
│   ├── interface.py         # Lớp GameUI: vẽ bàn cờ, quân cờ, menu, kết quả
│   └── button.py            # Lớp Button: nút bấm trong giao diện
│
├── source/                  # Module logic game và AI
│   ├── AI.py                # Lớp GomokuAI: Minimax, Alpha-Beta, hàm đánh giá
│   ├── gomoku.py            # Điều phối lượt đi người/máy, kiểm tra kết quả
│   └── utils.py             # Tiện ích: pattern scoring, Zobrist hashing, chuyển đổi tọa độ
│
├── play.py                  # Điểm khởi chạy chính của trò chơi
├── performance_eval.py      # Script đo thời gian chạy và số trạng thái theo độ sâu
├── performance_eval.csv     # Kết quả đo đạc xuất ra
├── report.pdf               # Báo cáo thực nghiệm
└── README.md
```

---

## Yêu cầu cài đặt

**Python:** 3.9 trở lên

**Thư viện:**

```
pygame==2.6.1
pandas==2.2.2
matplotlib==3.9.0
```

Cài đặt tất cả thư viện bằng lệnh:



```
pip install -r requirements.txt
---

## Hướng dẫn chạy

```bash
python play.py
```
Sau đó lựa chọn màu quân cờ và thực hiện chơi

---

## Nhận xét:
- Alpha-Beta luôn chọn cùng nước đi với Minimax (cùng độ sâu, cùng hàm đánh giá).
- Alpha-Beta giảm đáng kể số trạng thái cần xét (thường 40–70% tùy bàn cờ).
- Thời gian chạy tăng theo cấp số nhân khi tăng độ sâu ở Minimax; Alpha-Beta tăng chậm hơn nhiều.
- Ở độ sâu 3, Minimax có thể mất vài giây; Alpha-Beta vẫn phản hồi trong vòng dưới 1 giây.

---

## Hạn chế và hướng phát triển
**Ưu điểm chương trình:**
- Có giao diện rõ ràng sử dụng pygame.
- Minimax kết hợp Alpha-Beta pruning để cắt bỏ đi những nhánh không cần thiết khi tìm kiếm giúp chạy nhanh hơn.
- Transposition Table (Zobrist Hashing): lưu kết quả đã tính cho trạng thái bàn cờ (qua mã băm Zobrist), tránh tính lại khi gặp cùng trạng thái ở nhiều đường duyệt.

**Hạn chế hiện tại:**
- Nước đầu tiên luôn là (7, 7) và chưa có giới hạn thời gian cho trò chơi
- Hàm đánh giá chưa phân biệt ưu tiên giữa tấn công và phòng thủ trong mọi tình huống.
- Ở độ sâu cao (≥ 4), thời gian chạy Minimax thuần trở nên không thực tế.
- Danh sách nước đi (`nextBound`) vẫn có thể còn nhiều ô không cần thiết.



---


**Trịnh Minh Đức**  
Bài tập lập trình 1 — Cờ Caro — Lớp Cơ sở Trí tuệ Nhân tạo