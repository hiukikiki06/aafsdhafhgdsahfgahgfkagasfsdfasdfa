# HỆ THỐNG KIẾN THỨC & CÔNG THỨC ÔN TẬP
**Môn học:** Cơ sở Điều khiển Tự động (ELE1304)

---

## I. MÔ HÌNH TOÁN HỌC HỆ LIÊN TỤC (CHƯƠNG 1)

### 1. Biến đổi Laplace & Hàm truyền đạt (HTĐ)
* **Bảng biến đổi Laplace cơ bản:**
  * Hàm xung Dirac: $\mathcal{L}\{\delta(t)\} = 1$
  * Hàm nấc đơn vị: $\mathcal{L}\{1(t)\} = \frac{1}{s}$
  * Hàm dốc đơn vị (Ramp): $\mathcal{L}\{t \cdot 1(t)\} = \frac{1}{s^2}$
  * Hàm parabol: $\mathcal{L}\{t^n\} = \frac{n!}{s^{n+1}}$
  * Hàm mũ: $\mathcal{L}\{e^{-at}\} = \frac{1}{s+a}$
  * Hàm lượng giác: $\mathcal{L}\{\sin(\omega t)\} = \frac{\omega}{s^2+\omega^2}$; $\mathcal{L}\{\cos(\omega t)\} = \frac{s}{s^2+\omega^2}$
  * Định lý chậm trễ: $\mathcal{L}\{f(t-\tau)\} = e^{-\tau s}F(s)$
  * Định lý giá trị cuối: $\lim_{t \to \infty} f(t) = \lim_{s \to 0} sF(s)$

* **Hàm truyền đạt $G(s)$:** Tỉ số giữa ảnh Laplace của tín hiệu ra $C(s)$ và tín hiệu vào $R(s)$ khi điều kiện đầu bằng $0$:
  $$G(s) = \frac{C(s)}{R(s)} = \frac{b_0s^m + b_1s^{m-1} + \dots + b_{m-1}s + b_m}{a_0s^n + a_1s^{n-1} + \dots + a_{n-1}s + a_n}$$

### 2. Rút gọn Sơ đồ khối & Công thức Mason (Dạng bài A - 2đ, 3đ)
* **Các ghép nối cơ bản:**
  * Nối tiếp: $G_{nt}(s) = \prod_{i=1}^n G_i(s)$
  * Song song: $G_{ss}(s) = \sum_{i=1}^n G_i(s)$
  * Hồi tiếp âm: $G_k(s) = \frac{G(s)}{1 + G(s)H(s)}$ *(Hồi tiếp âm đơn vị: $H(s)=1$)*
  * Hồi tiếp dương: $G_k(s) = \frac{G(s)}{1 - G(s)H(s)}$

* **Quy tắc chuyển điểm rẽ nhánh & bộ tổng (Câu 1.10, 1.11):**
  * Chuyển điểm rẽ nhánh từ **trước ra sau** khối $G(s)$: nhân nhánh rẽ với $\frac{1}{G(s)}$.
  * Chuyển điểm rẽ nhánh từ **sau ra trước** khối $G(s)$: nhân nhánh rẽ với $G(s)$.
  * Chuyển bộ tổng từ **trước ra sau** khối $G(s)$: nhân nhánh cộng thêm vào với $G(s)$.
  * Chuyển bộ tổng từ **sau ra trước** khối $G(s)$: nhân nhánh cộng thêm vào với $\frac{1}{G(s)}$.
  * *Lưu ý:* Không được đổi chỗ trực tiếp bộ tổng và điểm rẽ nhánh nằm kề nhau.

* **Hệ có nhiễu $N(s)$ (Nguyên lý xếp chồng):**
  $$Y(s) = G_R(s)R(s) + G_N(s)N(s)$$
  *(Tính $G_R(s) = \frac{Y(s)}{R(s)}$ khi cho $N(s)=0$; tính $G_N(s) = \frac{Y(s)}{N(s)}$ khi cho $R(s)=0$).*

* **Công thức Mason cho Graph tín hiệu (Câu 2.5, 2.6, 2.7):**
  $$G(s) = \frac{1}{\Delta} \sum_{k} P_k \Delta_k$$
  * $P_k$: độ lợi đường tiến thứ $k$ từ ngõ vào đến ngõ ra.
  * $\Delta = 1 - \sum L_i + \sum L_i L_j - \sum L_i L_j L_k + \dots$ (với $L_i$ là độ lợi vòng kín; $L_i L_j$ là tích 2 vòng kín không chạm nhau).
  * $\Delta_k$: tính giống $\Delta$ nhưng loại bỏ các vòng kín chạm vào đường tiến $P_k$.

### 3. Phương trình trạng thái (PTTT) hệ liên tục (Dạng bài C - 2đ, 3đ)
* **Dạng tổng quát:**
  $$\begin{cases} \dot{x}(t) = Ax(t) + Bu(t) \\ y(t) = Cx(t) + Du(t) \end{cases}$$
  * Kích thước ma trận (hệ bậc $n$, $m$ đầu vào, $r$ đầu ra): $A_{(n \times n)}$, $B_{(n \times m)}$, $C_{(r \times n)}$, $D_{(r \times m)}$.
  * Nếu bậc tử $m < n$ (hệ hợp thức chặt): $D = 0$. Nếu $m = n$: $D \ne 0$.

* **Chuyển từ PTTT sang HTĐ:**
  $$G(s) = C(sI - A)^{-1}B + D$$

* **Lập PTTT từ PTVP / HTĐ chuẩn hóa (chia cả tử và mẫu cho hệ số bậc cao nhất của mẫu để $a_0 = 1$):**
  $$G(s) = \frac{b_0 s^n + b_1 s^{n-1} + \dots + b_n}{s^n + a_1 s^{n-1} + \dots + a_n}$$

| Dạng ma trận | Ma trận $A$ | Ma trận $B$ | Ma trận $C$ | Ma trận $D$ |
| :--- | :--- | :--- | :--- | :--- |
| **Điều khiển được** | $\begin{bmatrix} 0 & 1 & \dots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \dots & 1 \\ -a_n & -a_{n-1} & \dots & -a_1 \end{bmatrix}$ | $\begin{bmatrix} 0 \\ \vdots \\ 0 \\ 1 \end{bmatrix}$ | $\begin{bmatrix} b_n - a_n b_0 & \dots & b_1 - a_1 b_0 \end{bmatrix}$ | $\begin{bmatrix} b_0 \end{bmatrix}$ |
| **Quan sát được** | $\begin{bmatrix} 0 & \dots & 0 & -a_n \\ 1 & \dots & 0 & -a_{n-1} \\ \vdots & \ddots & \vdots & \vdots \\ 0 & \dots & 1 & -a_1 \end{bmatrix}$ | $\begin{bmatrix} b_n - a_n b_0 \\ b_{n-1} - a_{n-1} b_0 \\ \vdots \\ b_1 - a_1 b_0 \end{bmatrix}$ | $\begin{bmatrix} 0 & \dots & 0 & 1 \end{bmatrix}$ | $\begin{bmatrix} b_0 \end{bmatrix}$ |

* **Tính điều khiển được và quan sát được (Câu 1.1, 3.19, 3.20):**
  * Ma trận điều khiển được: $P = \begin{bmatrix} B & AB & A^2B & \dots & A^{n-1}B \end{bmatrix}$. Hệ điều khiển được hoàn toàn $\Leftrightarrow \text{rank}(P) = n$ (nếu $P$ vuông thì $\det(P) \ne 0$).
  * Ma trận quan sát được: $Q = \begin{bmatrix} C \\ CA \\ \vdots \\ CA^{n-1} \end{bmatrix}$. Hệ quan sát được hoàn toàn $\Leftrightarrow \text{rank}(Q) = n$ (nếu $Q$ vuông thì $\det(Q) \ne 0$).

---

## II. CÁC KHÂU ĐỘNG HỌC CƠ BẢN (CHƯƠNG 2)

Với mọi khâu có HTĐ $G(s)$:
* **Hàm trọng lượng (đáp ứng xung):** $g(t) = \mathcal{L}^{-1}\{G(s)\}$
* **Hàm quá độ (đáp ứng nấc):** $h(t) = \mathcal{L}^{-1}\left\{\frac{G(s)}{s}\right\} = \int_0^t g(\tau)d\tau$
* **Đặc tính tần số:** Thay $s = j\omega \implies G(j\omega) = P(\omega) + jQ(\omega)$
  * Biên độ: $M(\omega) = |G(j\omega)| = \sqrt{P^2(\omega) + Q^2(\omega)}$; Biên độ logarit: $L(\omega) = 20\lg M(\omega)$ (dB)
  * Pha: $\varphi(\omega) = \arctan\frac{Q(\omega)}{P(\omega)}$

| Tên khâu | HTĐ $G(s)$ | Hàm trọng lượng $g(t)$ | Hàm quá độ $h(t)$ | Biên độ $M(\omega)$ | Pha $\varphi(\omega)$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tỷ lệ** | $K$ | $K\delta(t)$ | $K \cdot 1(t)$ | $K$ | $0^\circ$ |
| **Tích phân lý tưởng** | $\frac{1}{s}$ | $1(t)$ | $t \cdot 1(t)$ | $\frac{1}{\omega}$ | $-90^\circ$ |
| **Quán tính bậc 1** | $\frac{1}{Ts+1}$ | $\frac{1}{T}e^{-t/T}1(t)$ | $(1 - e^{-t/T})1(t)$ | $\frac{1}{\sqrt{1+T^2\omega^2}}$ | $-\arctan(T\omega)$ |
| **Vi phân lý tưởng** | $s$ | $\dot{\delta}(t)$ | $\delta(t)$ | $\omega$ | $+90^\circ$ |
| **Vi phân bậc 1** | $Ts+1$ | $T\dot{\delta}(t) + \delta(t)$ | $T\delta(t) + 1(t)$ | $\sqrt{1+T^2\omega^2}$ | $+\arctan(T\omega)$ |
| **Khâu trễ** | $e^{-Ts}$ | $\delta(t-T)$ | $1(t-T)$ | $1$ | $-T\omega$ (rad) |

---

## III. KHẢO SÁT TÍNH ỔN ĐỊNH HỆ LIÊN TỤC (CHƯƠNG 3)

Phương trình đặc trưng (PTĐT) của hệ kín: $1 + G(s)H(s) = 0 \iff a_0s^n + a_1s^{n-1} + \dots + a_n = 0$ (quy ước $a_0 > 0$).
* **Điều kiện cần:** Tất cả các hệ số $a_i > 0$ ($\forall i = 0 \dots n$).
* **Điều kiện cần và đủ:** Tất cả các nghiệm của PTĐT đều nằm bên trái trục ảo ($\text{Re}(s_i) < 0$).

### 1. Tiêu chuẩn Routh (Dạng bài B - 3đ, 4đ)
* **Cách lập bảng Routh ($n+1$ hàng):**
  * Hàng 1 ($s^n$): $c_{11}=a_0, \quad c_{12}=a_2, \quad c_{13}=a_4, \dots$
  * Hàng 2 ($s^{n-1}$): $c_{21}=a_1, \quad c_{22}=a_3, \quad c_{23}=a_5, \dots$
  * Hàng $i \ge 3$: $c_{ij} = c_{i-2, j+1} - \alpha_i \cdot c_{i-1, j+1}$ với $\alpha_i = \frac{c_{i-2, 1}}{c_{i-1, 1}}$.

* **Kết luận:**
  * Hệ ổn định $\iff$ Tất cả phần tử ở **cột 1** bảng Routh đều dương ($c_{i1} > 0$).
  * Số lần đổi dấu ở cột 1 bằng số nghiệm nằm bên phải trục ảo.
  * Hệ ở biên giới ổn định $\iff$ Cột 1 có phần tử bằng 0, các phần tử còn lại cùng dấu.

* **Trường hợp đặc biệt:**
  * Nếu $c_{i1} = 0$ và hàng $i$ còn phần tử khác 0: Thay $0$ bằng $\varepsilon > 0$ vô cùng bé rồi tính tiếp.
  * Nếu cả hàng $i$ đều bằng 0: Lập đa thức phụ $A_0(s)$ từ hàng $i-1$, thay hàng $i$ bằng các hệ số của đạo hàm $\frac{dA_0(s)}{ds}$ rồi tính tiếp.

### 2. Tiêu chuẩn Hurwitz & Hệ quả
* **Ma trận Hurwitz ($n \times n$):** Đường chéo chính là $a_1, a_2, \dots, a_n$. Hàng lẻ ghi chỉ số lẻ, hàng chẵn ghi chỉ số chẵn (tăng dần sang phải, giảm dần sang trái; chỉ số $<0$ hoặc $>n$ điền $0$).
* **Phát biểu:** Hệ ổn định $\iff$ Tất cả định thức con chính $\Delta_1 > 0, \Delta_2 > 0, \dots, \Delta_n > 0$.
* **Hệ ở biên giới ổn định (Câu 1.14):** $\Delta_1 > 0, \dots, \Delta_{n-2} > 0$ và $\Delta_{n-1} = 0$ (hoặc $a_n = 0$).
* **Hệ quả hay dùng để giải nhanh bài tập:**
  * Bậc 2: $a_0, a_1, a_2 > 0$
  * Bậc 3: $a_0, a_1, a_2, a_3 > 0$ và $a_1a_2 - a_0a_3 > 0$
  * Bậc 4: $a_0, a_1, a_2, a_3, a_4 > 0$; $a_1a_2 - a_0a_3 > 0$ và $a_1a_2a_3 - a_0a_3^2 - a_1^2a_4 > 0$

### 3. Tiêu chuẩn Mikhailov & Nyquist (Câu 2.11, 3.15)
* **Mikhailov:** Thay $s = j\omega$ vào PTĐT $A(s)$ được $A(j\omega) = X(\omega) + jY(\omega)$. Hệ bậc $n$ ổn định $\iff$ khi $\omega$ tăng từ $0 \to +\infty$, vectơ $A(j\omega)$ xuất phát từ trục thực dương và quay ngược chiều kim đồng hồ một góc đúng bằng $n\frac{\pi}{2}$ (đi qua lần lượt $n$ góc phần tư).
* **Nyquist:** Giả sử hệ hở $G_h(s) = G(s)H(s)$ có $l$ cực nằm bên phải trục ảo. Hệ kín ổn định $\iff$ đường cong Nyquist $G_h(j\omega)$ (khi $\omega: 0 \to +\infty$) bao điểm $(-1, j0)$ một góc đúng bằng $l\pi$ theo chiều ngược kim đồng hồ (nếu hệ hở ổn định $l=0$, đường cong không được bao điểm $(-1, j0)$).

---

## IV. CHẤT LƯỢNG HỆ LIÊN TỤC & THIẾT KẾ PID (CHƯƠNG 4)

### 1. Sai số xác lập & Bậc vô sai tĩnh (Câu 1.12, 1.16, 2.8, 2.20, 4.1 - 4.5)
* **Công thức tổng quát:**
  $$e_{xl} = \lim_{t \to \infty} e(t) = \lim_{s \to 0} sE(s) = \lim_{s \to 0} \frac{sR(s)}{1 + G(s)H(s)}$$

* **Bảng tra nhanh sai số xác lập (áp dụng cho hệ hồi tiếp âm đơn vị $H(s)=1$):**
  * **Bậc vô sai tĩnh ($\nu$):** Là số khâu tích phân lý tưởng $\frac{1}{s^\nu}$ có trong hàm truyền hệ hở $G(s)H(s)$.

| Tín hiệu vào $r(t)$ | Ảnh $R(s)$ | Hệ số sai số tĩnh | Công thức $e_{xl}$ | $\nu = 0$ | $\nu = 1$ | $\nu \ge 2$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Nấc:** $1(t)$ | $\frac{1}{s}$ | Hệ số vị trí: $K_p = \lim_{s \to 0} G(s)H(s)$ | $e_{xl} = \frac{1}{1 + K_p}$ | $\frac{1}{1+K}$ | $0$ | $0$ |
| **Dốc:** $t \cdot 1(t)$ | $\frac{1}{s^2}$ | Hệ số vận tốc: $K_v = \lim_{s \to 0} sG(s)H(s)$ | $e_{xl} = \frac{1}{K_v}$ | $\infty$ | $\frac{1}{K}$ | $0$ |
| **Parabol:** $\frac{t^2}{2} \cdot 1(t)$ | $\frac{1}{s^3}$ | Hệ số gia tốc: $K_a = \lim_{s \to 0} s^2G(s)H(s)$ | $e_{xl} = \frac{1}{K_a}$ | $\infty$ | $\infty$ | $\frac{1}{K}$ |

*(Lưu ý: Nếu đề cho $r(t) = t^2$ không có chia $2$, thì $R(s) = \frac{2}{s^3} \implies e_{xl} = \frac{2}{K_a}$).*

### 2. Chất lượng quá trình quá độ & Quỹ đạo nghiệm số (Câu 1.4, 1.5, 1.12)
* **Độ vọt lố (Quá điều chỉnh):**
  $$POT\% = \frac{y_{max} - y_{xl}}{y_{xl}} \times 100\%$$
  * Với hệ dao động bậc 2 chuẩn $G_k(s) = \frac{\omega_n^2}{s^2 + 2\xi\omega_n s + \omega_n^2}$ ($0 < \xi < 1$):
    $$POT\% = e^{\frac{-\xi\pi}{\sqrt{1-\xi^2}}} \times 100\%; \qquad t_{qd} \approx \frac{3}{\xi\omega_n} \text{ (tiêu chuẩn 5\%)} \quad \text{hoặc} \quad \frac{4}{\xi\omega_n} \text{ (tiêu chuẩn 2\%)}$$

* **Ảnh hưởng của cực (Pole) và không (Zero) đến quỹ đạo nghiệm số (QĐNS):**
  * **Thêm điểm cực (Pole):** Kéo QĐNS về phía bên phải mặt phẳng phức $\implies$ làm giảm độ dự trữ ổn định, hệ dễ mất ổn định hơn, tăng thời gian quá độ (hệ đáp ứng chậm hơn).
  * **Thêm điểm không (Zero):** Kéo QĐNS về phía bên trái mặt phẳng phức $\implies$ tăng tính ổn định của hệ thống, giảm thời gian quá độ (đáp ứng nhanh hơn), nhưng có thể làm tăng độ vọt lố $POT\%$.

### 3. Các bộ điều khiển chuẩn PI, PD, PID (Câu 1.6 - 1.9, 4.1, 4.2)
* **Bộ điều khiển PID:**
  $$u(t) = K_P e(t) + K_I \int_0^t e(\tau)d\tau + K_D \frac{de(t)}{dt} \iff G_C(s) = K_P + \frac{K_I}{s} + K_D s$$

* **So sánh đặc điểm & Ứng dụng:**
  * **Khâu P ($K_P$):** Giảm sai số xác lập, tăng tốc độ đáp ứng; nhưng $K_P$ quá lớn gây vọt lố cao và mất ổn định.
  * **Khâu PI ($K_P + \frac{K_I}{s}$):** Triệt tiêu hoàn toàn sai số xác lập (tăng bậc vô sai thêm 1); nhược điểm là làm giảm độ dự trữ ổn định, đáp ứng quá độ chậm. Dùng cho hệ yêu cầu độ chính xác xác lập cao (điều khiển nhiệt độ, lưu lượng, mức chất lỏng).
  * **Khâu PD ($K_P + K_D s$):** Cải thiện chất lượng quá độ (giảm độ vọt lố, rút ngắn thời gian quá độ, tăng độ ổn định); nhược điểm là nhạy với nhiễu tần số cao và không triệt tiêu được sai số xác lập. Dùng cho hệ cơ điện, bám quỹ đạo nhanh (robot, servo).
  * **Khâu PID:** Kết hợp ưu điểm của cả PI và PD (vừa triệt tiêu sai số xác lập, vừa đáp ứng nhanh và ổn định); nhược điểm là cấu trúc phức tạp, khó chỉnh định 3 tham số.

---

## V. HỆ RỜI RẠC (CHƯƠNG 5 - Dạng bài 4đ: Câu 4.6 - 4.20)

### 1. Biến đổi Z & Khâu giữ mẫu bậc 0 (ZOH)
* **Bảng biến đổi Z thông dụng (chu kỳ lấy mẫu $T$):**
  * $\mathcal{Z}\{\delta(k)\} = 1$
  * $\mathcal{Z}\{1(k)\} = \frac{z}{z-1}$
  * $\mathcal{Z}\{kT\} = \frac{Tz}{(z-1)^2}$
  * $\mathcal{Z}\{a^k\} = \frac{z}{z-a}$
  * $\mathcal{Z}\{e^{-akT}\} = \frac{z}{z - e^{-aT}}$
  * Định lý dịch thời gian: $\mathcal{Z}\{f(k-m)\} = z^{-m}F(z)$; $\mathcal{Z}\{f(k+1)\} = zF(z) - zf(0)$
  * Định lý giá trị cuối: $\lim_{k \to \infty} f(k) = \lim_{z \to 1} (z-1)F(z)$

* **Khâu giữ mẫu bậc 0 (ZOH):**
  * **Đặc điểm:** Biến đổi tín hiệu rời rạc dạng xung $e^*(t)$ thành tín hiệu liên tục dạng bậc thang $e_R(t)$ bằng cách giữ nguyên giá trị mẫu tại đầu chu kỳ trong suốt khoảng thời gian $T$: $e_R(t) = e(kT)$ với $kT \le t < (k+1)T$.
  * **Hàm truyền đạt:**
    $$G_{ZOH}(s) = \frac{1 - e^{-sT}}{s}$$
  * **HTĐ rời rạc của đối tượng nối tiếp ZOH:**
    $$G_{ZOH}G(z) = \mathcal{Z}\{G_{ZOH}(s)G(s)\} = (1 - z^{-1})\mathcal{Z}\left\{\frac{G(s)}{s}\right\} = \frac{z-1}{z}\mathcal{Z}\left\{\frac{G(s)}{s}\right\}$$
  * **HTĐ hệ kín rời rạc:**
    $$G_k(z) = \frac{G_C(z) \cdot \mathcal{Z}\{G_{ZOH}(s)G(s)\}}{1 + G_C(z) \cdot \mathcal{Z}\{G_{ZOH}(s)G(s)H(s)\}}$$
  * **Sai số xác lập hệ rời rạc (hồi tiếp âm đơn vị):**
    $$e_{xl} = \lim_{z \to 1} (z-1)E(z) = \lim_{z \to 1} \frac{(z-1)R(z)}{1 + G_h(z)}$$
    *(Với đầu vào nấc $R(z) = \frac{z}{z-1} \implies e_{xl} = \frac{1}{1 + \lim_{z \to 1} G_h(z)}$).*

### 2. Rời rạc hóa & PTTT hệ rời rạc (Câu 3.17, 3.18, 4.6 - 4.8, 4.13 - 4.20)
* **Hệ PTTT rời rạc:**
  $$\begin{cases} x(k+1) = A_d x(k) + B_d u(k) \\ y(k) = C_d x(k) + D_d u(k) \end{cases}$$

* **Chuyển từ hệ liên tục $(A, B, C, D)$ sang rời rạc $(A_d, B_d, C_d, D_d)$ với chu kỳ $T$ (bằng biến đổi Laplace):**
  * Ma trận quá độ trạng thái: $\Phi(t) = \mathcal{L}^{-1}\{(sI - A)^{-1}\}$
  * $A_d = \Phi(T) = e^{AT} = \left.\mathcal{L}^{-1}\{(sI - A)^{-1}\}\right|_{t=T}$
  * $B_d = \int_0^T \Phi(\tau)B\,d\tau = \left.\mathcal{L}^{-1}\left\{\frac{(sI - A)^{-1}B}{s}\right\}\right|_{t=T}$
  * $C_d = C; \qquad D_d = D$
  * **HTĐ rời rạc từ PTTT:** $G(z) = C_d(zI - A_d)^{-1}B_d + D_d$

* **Lập PTTT từ PTSP / $W(z)$ (dạng điều khiển được & quan sát được):**
  Chuẩn hóa mẫu số để $a_0 = 1$: $W(z) = \frac{b_0 z^n + b_1 z^{n-1} + \dots + b_n}{z^n + a_1 z^{n-1} + \dots + a_n}$. Cách điền các ma trận $A_d, B_d, C_d, D_d$ **giống hệt bảng ở Mục I.3**.

### 3. Khảo sát tính ổn định hệ rời rạc
Điều kiện cần và đủ: Tất cả nghiệm $z_i$ của PTĐT $D(z) = a_0z^n + a_1z^{n-1} + \dots + a_n = 0$ ($a_0 > 0$) đều nằm **bên trong đường tròn đơn vị** ($|z_i| < 1$).

* **Cách 1: Tiêu chuẩn Routh - Hurwitz mở rộng (Phép biến đổi song tuyến tính - Câu 4.17, 4.18)**
  * Thực hiện phép thế biến số:
    $$z = \frac{w + 1}{w - 1}$$
  * Thay vào $D(z) = 0$ và quy đồng mẫu số $(w-1)^n$ để thu được đa thức theo biến $w$: $D^*(w) = b_0w^n + b_1w^{n-1} + \dots + b_n = 0$ (đảm bảo $b_0 > 0$).
  * Áp dụng tiêu chuẩn **Routh** hoặc **Hurwitz** của hệ liên tục cho đa thức $D^*(w)$ để biện luận ổn định.
  * *Ý nghĩa so sánh (Câu 4.17b):* Phép biến đổi $z = \frac{w+1}{w-1}$ ánh xạ miền bên trong đường tròn đơn vị $|z|<1$ (miền ổn định rời rạc) sang nửa bên trái mặt phẳng phức $\text{Re}(w)<0$ (miền ổn định liên tục).

* **Cách 2: Tiêu chuẩn Jury (Câu 4.11, 4.12)**
  Xét PTĐT $D(z) = a_0z^n + a_1z^{n-1} + \dots + a_{n-1}z + a_n = 0$ với $a_0 > 0$:
  * **Điều kiện cần (kiểm tra trước để loại nhanh nghiệm):**
    1. $D(1) > 0$
    2. $(-1)^n D(-1) > 0$
    3. $|a_n| < a_0$
  * **Lập bảng Jury ($2n - 3$ hàng):**
    * Hàng 1: $a_n, \quad a_{n-1}, \quad \dots, \quad a_1, \quad a_0$
    * Hàng 2 (đảo ngược hàng 1): $a_0, \quad a_1, \quad \dots, \quad a_{n-1}, \quad a_n$
    * Hàng 3: $b_k = \begin{vmatrix} a_n & a_{n-1-k} \\ a_0 & a_{k+1} \end{vmatrix}$ ($k = 0 \dots n-1$)
    * Hàng 4 (đảo ngược hàng 3): $b_{n-1}, \quad b_{n-2}, \quad \dots, \quad b_0$
    * ... Tiếp tục đến hàng cuối cùng có 3 phần tử ($q_0, q_1, q_2$).
  * **Điều kiện đủ từ bảng Jury:**
    $$|b_0| > |b_{n-1}|; \quad |c_0| > |c_{n-2}|; \quad \dots; \quad |q_0| > |q_2|$$