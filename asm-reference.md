# Bảng tra nhanh Assembly 8086 (MASM/TASM, Emu8086)

Tài liệu này tổng hợp các lệnh, dịch vụ DOS và kỹ thuật thường gặp trong các bài Assembly của môn Kiến trúc máy tính.

## 1. Khung chương trình chung

Dùng khung `.MODEL / .STACK / .DATA / .CODE` theo quy ước của đề. Ví dụ:

```asm
.MODEL SMALL
.STACK 100h

.DATA
    msg DB 'Hello$'

.CODE
main PROC
    MOV AX, @DATA
    MOV DS, AX

    ; Thân chương trình đặt ở đây

    MOV AH, 4Ch
    INT 21h
main ENDP
END main
```

- `.MODEL SMALL`: mã lệnh và dữ liệu mỗi phần nằm trong một segment; đây là lựa chọn thường gặp trong bài 8086.
- `.STACK 100h`: khai báo vùng stack 256 byte. Có thể thay đổi kích thước theo yêu cầu đề.
- `.DATA`: khai báo biến, mảng, chuỗi. Chuỗi in bằng `AH=09h` phải kết thúc bằng `$`.
- `.CODE`: phần lệnh của chương trình.
- `MOV AX, @DATA` / `MOV DS, AX`: khởi tạo `DS` để truy cập biến và chuỗi trong `.DATA`.
- `END main`: báo điểm bắt đầu chương trình cho assembler/linker.

Nếu môi trường chấm yêu cầu `ORG 100h` thì đó là khung `.COM` khác; không trộn hai kiểu khung trong cùng một bài.

## 2. Lệnh Assembly hay dùng

Cú pháp dùng theo kiểu Intel: **toán hạng đích đứng trước, nguồn đứng sau**.

| Lệnh | Tác dụng | Ví dụ / lưu ý |
|---|---|---|
| `MOV đích, nguồn` | Chép dữ liệu | `MOV AX, BX`, `MOV AL, [SI]` |
| `LEA đích, biến` | Lấy địa chỉ biến | `LEA DX, msg`; hay dùng để truyền địa chỉ chuỗi cho DOS |
| `ADD đích, nguồn` | Cộng | `ADD BX, AX` |
| `ADC đích, nguồn` | Cộng kèm cờ nhớ `CF` | Dùng khi cộng số nhiều word |
| `SUB đích, nguồn` | Trừ | `SUB AL, 30h` đổi ký tự số thành giá trị số |
| `INC` / `DEC` | Tăng / giảm 1 | `INC SI`, `DEC CX` |
| `CMP đích, nguồn` | So sánh như phép trừ nhưng không lưu kết quả | Thường đặt trước lệnh nhảy có điều kiện |
| `AND` / `OR` / `XOR` | Phép logic trên bit | `AND AL, 0Fh` lấy 4 bit thấp |
| `TEST đích, mặt_nạ` | Kiểm tra bit, không lưu kết quả | `TEST AL, 07h`; `ZF=1` nếu các bit được kiểm tra đều bằng 0 |
| `SHL` / `SHR` | Dịch trái / phải | Dùng xử lý bit; bit bị đẩy ra ngoài đi vào `CF` |
| `ROL` / `ROR` | Quay vòng trái / phải | Dùng duyệt bit hoặc tạo hiệu ứng LED |
| `PUSH` / `POP` | Đẩy / lấy word trên stack | Dùng lưu tạm hoặc đảo thứ tự chữ số/ký tự |
| `MUL` / `IMUL` | Nhân không dấu / có dấu | Nhân byte: `AL × toán_hạng → AX`; nhân word: `AX × toán_hạng → DX:AX` |
| `DIV` / `IDIV` | Chia không dấu / có dấu | Chia byte: `AX` chia toán hạng, thương ở `AL`, dư ở `AH`; chia word: `DX:AX`, thương ở `AX`, dư ở `DX` |
| `LOOP nhãn` | Giảm `CX`, nhảy nếu `CX ≠ 0` | Dùng khi biết trước số lần lặp |
| `JMP nhãn` | Nhảy vô điều kiện | Tạo vòng lặp hoặc chuyển luồng |
| `IN` / `OUT` | Đọc / ghi cổng vào-ra | Ví dụ `MOV DX, 0F81h` rồi `OUT DX, AL` |
| `NOP` | Không làm gì; tiêu tốn chu kỳ | Có thể dùng tạo trễ đơn giản theo yêu cầu đề |

## 3. Nhảy có điều kiện sau `CMP`

| Lệnh nhảy | Ý nghĩa thường dùng |
|---|---|
| `JE` / `JZ` | Bằng nhau / kết quả bằng 0 |
| `JNE` / `JNZ` | Khác nhau / kết quả khác 0 |
| `JA`, `JAE` | Lớn hơn, lớn hơn hoặc bằng — so sánh **không dấu** |
| `JB`, `JBE` | Nhỏ hơn, nhỏ hơn hoặc bằng — so sánh **không dấu** |
| `JG`, `JGE` | Lớn hơn, lớn hơn hoặc bằng — so sánh **có dấu** |
| `JL`, `JLE` | Nhỏ hơn, nhỏ hơn hoặc bằng — so sánh **có dấu** |
| `JC` / `JNC` | Có / không có cờ nhớ `CF` |

**Mẹo:** byte, ký tự và mã ASCII thường được so sánh như số không dấu nên dùng `JA/JB`. Số có dấu thì dùng `JG/JL`.

## 4. Dịch vụ DOS qua `INT 21h`

Đặt mã chức năng vào `AH`; tham số thường nằm trong `AL`, `DL` hoặc `DS:DX`.

| Cách gọi | Chức năng | Cách dùng |
|---|---|---|
| `AH=01h`, `INT 21h` | Nhập một ký tự, có hiện ký tự vừa nhập | Ký tự nhận về `AL` |
| `AH=02h`, `INT 21h` | In một ký tự | Đặt ký tự cần in vào `DL` |
| `AH=09h`, `INT 21h` | In chuỗi kết thúc bằng `$` | `DS:DX` trỏ đến chuỗi |
| `AH=0Ah`, `INT 21h` | Nhập chuỗi có bộ đệm | `DS:DX` trỏ đến buffer có cấu trúc riêng |
| `AH=4Ch`, `INT 21h` | Kết thúc chương trình | Có thể đặt mã thoát trong `AL` |

Ví dụ in chuỗi và ký tự trong khung `.MODEL`:

```asm
.DATA
    msg DB 'Hello$'

.CODE
    LEA DX, msg
    MOV AH, 09h
    INT 21h

    MOV DL, 'A'
    MOV AH, 02h
    INT 21h
```

Một số mã ASCII hay dùng: `'0' = 30h`, `'9' = 39h`, `'A' = 41h`, `'a' = 61h`.

```asm
SUB AL, '0' ; ký tự số thành giá trị số
ADD DL, '0' ; giá trị số 0..9 thành ký tự để in
```

## 5. Bản đồ nhanh: chọn kỹ thuật theo dạng đề

| Dạng bài từng gặp trong ngân hàng đề | Kỹ thuật chính |
|---|---|
| Nhập hai chữ số, tính tổng số chia hết cho 8 (D22, Đề 3) | Đổi ASCII thành số; `TEST AL,07h`; cộng dồn vào thanh ghi word |
| Đảo chuỗi đến ký tự kết thúc (D21/D22) | Đọc từng ký tự; `PUSH`; sau dấu kết thúc thì `POP` và in |
| Đếm ký tự hoặc chuỗi con (BT18, Đề cương Bài 7) | Duyệt bằng `SI`; so sánh; chỉ tăng bộ đếm khi khớp |
| Tìm max/min hoặc lọc phần tử mảng (BT11, BT15, BT17) | Con trỏ + bộ đếm vòng lặp + `CMP`/nhánh hoặc kiểm tra số dư |
| Chuyển số thập phân sang nhị phân/hexa (BT7–BT9, Đề 9/12) | Dịch/quay bit hoặc chia lấy dư; đổi chữ số thành ASCII |
| Nhập số thập phân nhiều chữ số (D22, Đề 3) | Lặp công thức `giá trị mới = giá trị cũ × 10 + chữ số` |
| Điều khiển LED qua cổng (D20/D21/D22) | Mẫu bit trong `AL`; địa chỉ cổng trong `DX`; `OUT`; dịch/quay và tạo trễ |

Các ví dụ dưới đây là những đoạn chương trình hoàn chỉnh hoặc gần hoàn chỉnh. Đặt khai báo vào `.DATA`, phần lệnh vào `main PROC` sau khi khởi tạo `DS`; nếu ví dụ có `PROC` riêng thì đặt procedure trong `.CODE` trước `END main`.

## 6. Ví dụ chi tiết theo đề và bài tập

### 6.1. Nhập 10 số có hai chữ số, cộng các số chia hết cho 8

Đây là dạng gần với **D22, Đề số 3**. Mỗi số nhập bằng hai lần `INT 21h/AH=01h`. Nếu nhập `56`, bàn phím trả về hai ký tự ASCII `'5'` và `'6'`, không phải số 56. Ta đổi chữ số đầu thành 5, tính `5 × 10`, rồi cộng chữ số thứ hai.

```asm
.MODEL SMALL
.STACK 100h
.DATA
.CODE
main PROC
    MOV AX, @DATA
    MOV DS, AX
    XOR BX, BX          ; BX giữ tổng các số chia hết cho 8
    MOV CX, 10          ; nhập đúng 10 số

read_number:
    MOV AH, 01h
    INT 21h             ; AL = ký tự hàng chục
    SUB AL, '0'         ; AL = chữ số hàng chục, ví dụ '5' -> 5
    MOV DL, 10
    MUL DL              ; AX = AL * 10
    MOV SI, AX          ; giữ hàng chục * 10 trong SI

    MOV AH, 01h
    INT 21h             ; AL = ký tự hàng đơn vị
    SUB AL, '0'         ; AL = chữ số hàng đơn vị
    XOR AH, AH
    ADD AX, SI          ; AX = số vừa nhập, ví dụ 50 + 6 = 56

    TEST AL, 07h        ; số chia hết cho 8 khi 3 bit thấp đều bằng 0
    JNZ not_divisible
    ADD BX, AX          ; chỉ cộng số chia hết cho 8

not_divisible:
    LOOP read_number

    MOV AX, BX
    CALL PrintU16       ; in tổng ở dạng thập phân (procedure bên dưới)
    MOV AH, 4Ch
    INT 21h
main ENDP

; In số không dấu đang nằm trong AX bằng hệ thập phân.
PrintU16 PROC
    PUSH BX
    PUSH CX
    PUSH DX
    MOV BX, 10
    XOR CX, CX
    CMP AX, 0
    JNE make_digits
    MOV DL, '0'         ; xử lý riêng số 0 vì vòng chia không chạy
    MOV AH, 02h
    INT 21h
    JMP print_done

make_digits:
    XOR DX, DX
    DIV BX              ; AX = thương, DX = số dư 0..9
    PUSH DX             ; cất chữ số thấp trước
    INC CX              ; đếm số chữ số đã cất
    CMP AX, 0
    JNE make_digits

print_digits:
    POP DX              ; lấy chữ số cao trước do stack đảo thứ tự
    ADD DL, '0'         ; số 0..9 thành ký tự ASCII
    MOV AH, 02h
    INT 21h
    LOOP print_digits

print_done:
    POP DX
    POP CX
    POP BX
    RET
PrintU16 ENDP
END main
```

**Lần theo ví dụ nhập `56`:** `AL` nhận `'5'` = `35h`; sau `SUB AL,'0'` còn 5; `MUL 10` tạo 50. Nhập `'6'`, đổi thành 6 rồi cộng được 56. `56 AND 7 = 0`, nên số được cộng vào `BX`. `TEST` phù hợp vì 8 là lũy thừa của 2: số chia hết cho 8 có ba bit thấp bằng 0. Nếu đề chia hết cho 7 hoặc 11 thì dùng phép chia lấy dư thay vì mẹo `TEST` này.

### 6.2. Đảo chuỗi nhập đến dấu `$`

Đây là dạng trong **D21/D22, Đề số 4**. Stack là cấu trúc vào sau ra trước (LIFO), nên ký tự được `PUSH` theo thứ tự nhập sẽ được `POP` theo thứ tự ngược.

```asm
    XOR CX, CX
read_chars:
    MOV AH, 01h
    INT 21h             ; AL = ký tự vừa nhập
    CMP AL, '$'
    JE start_reverse    ; không đưa dấu kết thúc vào stack
    XOR AH, AH
    PUSH AX             ; PUSH trên 8086 là word; AH được xóa để AX sạch
    INC CX              ; đếm số ký tự đã lưu
    JMP read_chars

start_reverse:
    JCXZ reverse_done   ; chuỗi rỗng thì không POP
print_reverse:
    POP AX              ; lấy ký tự cuối cùng đã nhập
    MOV DL, AL
    MOV AH, 02h
    INT 21h
    LOOP print_reverse
reverse_done:
```

**Ví dụ nhập `CPU$`:** stack lần lượt nhận `C`, `P`, `U`; khi lấy ra, thứ tự là `U`, `P`, `C`. Dấu `$` chỉ báo dừng nhập, không phải ký tự của chuỗi. `JCXZ` tránh để `LOOP` bắt đầu với `CX=0` rồi tràn thành 65535.

### 6.3. Đổi ký tự thường thành hoa có kiểm tra miền

Gần với **BT4**. Trong mã ASCII, chữ thường a–z lớn hơn chữ hoa tương ứng đúng `20h`. Chỉ trừ `20h` nếu ký tự thực sự nằm trong `'a'..'z'`.

```asm
    MOV AH, 01h
    INT 21h             ; ký tự vào AL
    CMP AL, 'a'
    JB show_char        ; nhỏ hơn 'a' thì giữ nguyên
    CMP AL, 'z'
    JA show_char        ; lớn hơn 'z' thì giữ nguyên
    SUB AL, 20h         ; chỉ đổi nếu nằm trong a..z

show_char:
    MOV DL, AL
    MOV AH, 02h
    INT 21h
```

**Ví dụ:** nhập `m` (`6Dh`), nằm trong miền `61h..7Ah`, nên trừ `20h` thành `4Dh` là `M`. Nếu nhập `7`, nhánh `JB` đi thẳng đến in và không làm sai mã ký tự.

### 6.4. Tìm số lớn nhất và nhỏ nhất trong mảng byte

Gần với **BT11**. Khởi tạo max và min bằng phần tử đầu tiên để mọi giá trị trong mảng đều được so sánh với một giá trị thật. Ví dụ dùng so sánh **không dấu** (`JA/JB`), phù hợp khi các phần tử là số từ 0 đến 255.

```asm
.DATA
    arr    DB 12, 88, 43, 7, 61
    maxVal DB ?
    minVal DB ?

.CODE
    MOV AL, arr[0]
    MOV maxVal, AL
    MOV minVal, AL
    LEA SI, arr+1
    MOV CX, 4           ; phần tử đầu dùng để khởi tạo, còn 4 phần tử

scan_array:
    MOV AL, [SI]
    CMP AL, maxVal
    JBE check_min       ; AL <= max hiện tại thì không cập nhật max
    MOV maxVal, AL

check_min:
    CMP AL, minVal
    JAE next_element    ; AL >= min hiện tại thì không cập nhật min
    MOV minVal, AL

next_element:
    INC SI              ; DB nên mỗi phần tử cách nhau 1 byte
    LOOP scan_array
```

Với mảng `12, 88, 43, 7, 61`, ban đầu max=min=12. Gặp 88 thì cập nhật max; gặp 7 thì cập nhật min; kết quả cuối là max=88, min=7. Nếu mảng chứa `DW`, phải đọc word và tăng `SI` thêm 2, không phải `INC SI`.

### 6.5. Đếm số lần xuất hiện của một ký tự trong chuỗi

Gần với **Đề cương, Bài 7**. `SI` đi qua từng byte; `BL` giữ ký tự cần tìm; `CX` là số lần tìm thấy.

```asm
.DATA
    text DB 'kiến trúc máy tính$'

.CODE
    LEA SI, text
    MOV BL, 'i'
    XOR CX, CX

scan_text:
    MOV AL, [SI]
    CMP AL, '$'
    JE count_done      ; dừng trước ký tự kết thúc
    CMP AL, BL
    JNE next_char
    INC CX             ; chỉ tăng khi ký tự hiện tại khớp
next_char:
    INC SI
    JMP scan_text

count_done:
    ; CX đang chứa số lần xuất hiện
```

Sau vòng lặp, `CX` là kết quả dạng số nhị phân trong thanh ghi. Muốn hiện kết quả dạng thập phân, gọi `PrintU16` ở ví dụ 6.1 sau khi chép `CX` sang `AX` (`MOV AX,CX`).

### 6.6. Điều khiển hai LED tích cực mức thấp chạy trên cổng ra

Gần với **D22, Đề số 2**: hai LED D5 và D4 sáng ban đầu, mức `0` là sáng, cổng ra `0F81h`. Vì mạch tích cực mức thấp, các bit tương ứng với LED đang sáng phải bằng 0. Mẫu ban đầu `11001111b = 0CFh`.

```asm
    MOV DX, 0F81h
    MOV AL, 0CFh       ; D5,D4 = 0: hai LED sáng

led_loop:
    OUT DX, AL          ; xuất mẫu bit ra cổng
    MOV CX, 500
delay_loop:
    NOP
    LOOP delay_loop     ; trễ phần mềm gần đúng, không phải bộ định thời chính xác
    ROR AL, 1           ; hai bit 0 dịch vòng sang cặp LED kế tiếp
    JMP led_loop
```

`ROR` được dùng vì mẫu LED cần chạy vòng quanh 8 bit. Mỗi lần lặp, hai bit 0 ở D5/D4 chuyển sang D4/D3. Nếu đề quy định `1` là sáng thì phải đảo cách tạo mẫu ban đầu; luôn đọc rõ cực tính LED và thứ tự D7..D0 trong đề. Vòng `NOP/LOOP` chỉ tạo trễ tương đối; tổng thời gian phụ thuộc tốc độ CPU và lệnh điều khiển.

### 6.7. Mẫu khung vòng lặp duyệt mảng

Khi cần xử lý mảng, xác định trước ba điều: kiểu phần tử (`DB` hay `DW`), số phần tử, và thanh ghi nào giữ kết quả. Đoạn dưới là khung cho mảng byte; đặt nhánh xử lý tại vị trí chú thích.

```asm
    LEA SI, arr
    MOV CX, count
    XOR BX, BX          ; ví dụ BX giữ tổng word
next_item:
    MOV AL, [SI]
    ; kiểm tra AL hoặc cộng AL vào BX
    INC SI              ; DB: tăng 1 byte; DW: tăng 2 byte
    LOOP next_item
```

`CX` giảm tự động bởi `LOOP`. Không dùng `CX` cho biến khác bên trong vòng lặp nếu điều đó làm mất số lần lặp còn lại. Nếu cần giữ một số đếm khác, dùng thanh ghi khác hoặc biến trong `.DATA`.

## 7. Các lỗi dễ gặp

- Quên khởi tạo `DS` bằng `MOV AX, @DATA` / `MOV DS, AX` trong chương trình `.MODEL`.
- Truyền địa chỉ chuỗi sai: hàm `AH=09h` cần `DS:DX`, và chuỗi phải kết thúc bằng `$`.
- In ký tự bằng `AH=02h` nhưng quên đặt ký tự vào `DL`.
- Nhầm mã ASCII với giá trị số: nhập `'7'` thì `AL` chứa `37h`, không phải số `7`.
- Dùng nhầm nhánh có dấu (`JG/JL`) và không dấu (`JA/JB`).
- Dùng `DIV` mà chưa chuẩn bị đúng thanh ghi bị chia hoặc quên rằng số dư nằm ở `AH`/`DX` tùy kích thước phép chia.
- Dùng `LOOP` nhưng chưa đặt `CX`, hoặc vô tình làm thay đổi `CX` bên trong vòng lặp.
- Đọc/ghi phần tử `DW` như `DB`; con trỏ phải tăng 2 byte cho mỗi word.
- Gọi `INT 21h` để kết thúc nhưng quên nạp `AH=4Ch`.
