# Ôn tập Kiến trúc máy tính — Bài tập hợp ngữ

> Lời giải dùng MASM/TASM 8086 trong môi trường DOS. Các nhánh của lưu đồ được ghi Có/Không.

## Đề 2 — Đổi chữ thường thành chữ in

**Đề bài:** Nhập chuỗi kết thúc bằng Enter, đổi chữ thường thành chữ in và hiển thị chuỗi.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[Khởi tạo DS, SI = 0]
 B --> C[/Đọc ký tự/]
 C --> D{"Ký tự là Enter?"}
 D -- Có --> H[Thêm dấu kết thúc chuỗi]
 D -- Không --> E{"'a' ≤ ký tự ≤ 'z'?"}
 E -- Có --> F[Đổi chữ thường thành chữ in]
 E -- Không --> G[Giữ nguyên ký tự]
 F --> I[Lưu ký tự; tăng SI]
 G --> I
 I --> C
 H --> J[Hiển thị chuỗi]
 J --> K([Kết thúc])
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: DOC CHUOI, DOI ASCII 61H..7AH THANH CHU HOA, DUNG KHI NHAN ENTER. SI TRO DEN VI TRI KY TU DANG LUU.
; NHAP CHUOI VA DOI KY TU THUONG.
.MODEL SMALL
.STACK 100H
.DATA
 MSG DB 'NHAP CHUOI (ENTER DE KET THUC): $'
 OUTMSG DB 13,10,'CHUOI SAU KHI DOI: $'
 BUF DB 255 DUP(?)
.CODE
MAIN PROC
 MOV AX,@DATA              ; Nap dia chi segment .DATA vao AX de chuan bi khoi tao DS.
 MOV DS,AX                 ; Gan DS bang segment du lieu, de cac bien trong .DATA truy cap dung.
 LEA DX,MSG                ; Lay dia chi chuoi thong bao MSG vao DX.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 LEA SI,BUF
; DOC TUNG KY TU; ENTER KET THUC NHAP.
NHAP:
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CMP AL,13
 JE XONG_NHAP
 CMP AL,'a'
 JB LUU
 CMP AL,'z'
 JA LUU
 SUB AL,20H
; NEU LA CHU THUONG THI AL DA DUOC DOI; LUU VAO MANG.
LUU:
 MOV [SI],AL
 INC SI                    ; Tang chi so mang len 1 de tro den o tiep theo.
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
; THEM KY TU $ DE HAM 09H CO THE IN CHUOI.
XONG_NHAP:
 MOV BYTE PTR [SI],'$'
 LEA DX,OUTMSG             ; Lay dia chi thong bao ket qua vao DX.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 LEA DX,BUF                ; Lay dia chi dau mang BUF de DOS in chuoi.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
END MAIN
```

---

## Đề 3 — Đếm lần xuất hiện của ký tự

**Đề bài:** Nhập chuỗi và ký tự cần tìm; đếm số lần xuất hiện rồi hiển thị kết quả.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[Khởi tạo DS, SI = 0, count = 0]
 B --> C[/Nhập ký tự chuỗi/]
 C --> D{"Enter?"}
 D -- Không --> E[Lưu ký tự; tăng SI]
 E --> C
 D -- Có --> F[/Nhập ký tự cần tìm/]
 F --> G[Đặt SI = 0]
 G --> H{"SI bằng độ dài chuỗi?"}
 H -- Có --> K[Hiển thị count]
 H -- Không --> I{"Ký tự tại SI bằng ký tự tìm?"}
 I -- Có --> J[Tăng count và SI]
 I -- Không --> L[Tăng SI]
 J --> H
 L --> H
 K --> M([Kết thúc])
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: LUU CHUOI, SO SANH TUNG KY TU VOI KY TU CAN TIM, DEM SO LAN TRUNG.
; NHAP CHUOI, DEM VA IN SO LAN XUAT HIEN.
.MODEL SMALL
.STACK 100H
.DATA
 P1 DB 'NHAP CHUOI, ENTER DE KET THUC: $'
 P2 DB 13,10,'NHAP KY TU CAN DEM: $'
 P3 DB 13,10,'SO LAN XUAT HIEN: $'
 BUF DB 255 DUP(?)
 LEN DW 0
.CODE
MAIN PROC
 MOV AX,@DATA              ; Nap dia chi segment .DATA vao AX de chuan bi khoi tao DS.
 MOV DS,AX                 ; Gan DS bang segment du lieu, de cac bien trong .DATA truy cap dung.
 LEA DX,P1                 ; DX tro den thong bao huong dan nhap chuoi.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 LEA SI,BUF
; DOC VA LUU CHUOI; DEM DO DAI BANG LEN.
NHAP:
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CMP AL,13
 JE NHAP_KY_TU
 MOV [SI],AL
 INC SI                    ; Tang chi so mang len 1 de tro den o tiep theo.
 INC LEN                   ; Tang do dai chuoi them mot ky tu vua nhap.
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
; DOC KY TU CAN DEM VA LUU TRONG BL.
NHAP_KY_TU:
 LEA DX,P2                 ; DX tro den thong bao nhap ky tu can dem.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 MOV BL,AL
 XOR CX,CX                 ; Xoa CX ve 0; CX dung lam bo dem so lan khop/so chu so.
 XOR SI,SI                 ; Dat chi so SI ve 0 de bat dau tu dau mang.
; SO SANH KY TU HIEN TAI; CX LUU SO LAN TRUNG.
DEM:
 CMP SI,LEN
 JAE IN_KQ
 CMP BUF[SI],BL
 JNE TIEP
 INC CX                    ; Tang bo dem len 1 sau khi tim thay mot ket qua/chu so.
TIEP:
 INC SI                    ; Tang chi so mang len 1 de tro den o tiep theo.
 JMP DEM                   ; Quay lai kiem tra vi tri tiep theo trong chuoi.
; IN THONG BAO VA GOI HAM IN SO THAP PHAN.
IN_KQ:
 LEA DX,P3                 ; DX tro den thong bao truoc khi in ket qua.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 MOV AX,CX
 CALL PRINT_AX
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
PRINT_AX PROC
 PUSH AX                   ; Cat tam AX de thu tuc khong lam thay doi gia tri goi vao.
 PUSH BX                   ; Bao toan BX, thanh ghi duoc dung lam so chia 10.
 PUSH CX                   ; Bao toan CX, thanh ghi dem chu so khi in.
 PUSH DX                   ; Bao toan DX, thanh ghi chua so du/ky tu in.
 XOR CX,CX                 ; Xoa CX ve 0; CX dung lam bo dem so lan khop/so chu so.
 MOV BX,10
 CMP AX,0
 JNE P_DIV
 MOV DL,'0'
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 JMP P_DONE
P_DIV:
 XOR DX,DX                 ; Xoa DX truoc phep chia de so bi chia DX:AX khong bi du lieu cu.
 DIV BX                    ; Chia DX:AX cho so chia dang luu trong BX; thuong vao AX, so du vao DX.
 PUSH DX                   ; Bao toan DX, thanh ghi chua so du/ky tu in.
 INC CX                    ; Tang bo dem len 1 sau khi tim thay mot ket qua/chu so.
 CMP AX,0
 JNE P_DIV
P_OUT:
 POP DX                    ; Lay chu so da cat ra; cac so du duoc in nguoc lai theo thu tu dung.
 ADD DL,'0'
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 LOOP P_OUT                ; Giam CX; lap lai den khi in het cac chu so.
P_DONE:
 POP DX                    ; Lay chu so da cat ra; cac so du duoc in nguoc lai theo thu tu dung.
 POP CX                    ; Khoi phuc CX da cat truoc do.
 POP BX                    ; Khoi phuc BX da cat truoc do.
 POP AX                    ; Khoi phuc AX da cat truoc do.
 RET                       ; Ket thuc thu tuc va tro ve lenh ngay sau CALL.
PRINT_AX ENDP
END MAIN
```

---

## Đề 4 — Tính tổng từ 1 đến n

**Đề bài:** Nhập n (1 ≤ n ≤ 9), tính S = 1 + 2 + … + n và in kết quả thập phân.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[/Nhập n/]
 B --> C{"1 ≤ n ≤ 9?"}
 C -- Không --> B
 C -- Có --> D[Đặt i = 1; S = 0]
 D --> E{"i ≤ n?"}
 E -- Có --> F[S = S + i; tăng i]
 F --> E
 E -- Không --> G[Hiển thị S]
 G --> H([Kết thúc])
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: DOC N TRONG KHOANG 1..9, CONG CAC SO TU 1 DEN N, IN TONG THAP PHAN.
; TINH TONG 1 + 2 + ... + N.
 
.MODEL SMALL
.STACK 100H
.DATA
 P DB 'NHAP N (1..9): $'
 Q DB 13,10,'TONG S = $'
.CODE
MAIN PROC
 MOV AX,@DATA              ; Nap dia chi segment .DATA vao AX de chuan bi khoi tao DS.
 MOV DS,AX                 ; Gan DS bang segment du lieu, de cac bien trong .DATA truy cap dung.
 LEA DX,P                  ; DX tro den chuoi nhac nhap.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CMP AL,'1'
 JB MAIN
 CMP AL,'9'
 JA MAIN
 SUB AL,'0'
 XOR AH,AH
 MOV CX,AX
 XOR AX,AX                 ; Xoa AX ve 0 de bat dau tinh tong/tich luy.
 MOV BX,1
; CONG BX VAO AX; LOOP TU DONG GIAM CX DEN 0.
SUM_LOOP:
 ADD AX,BX
 INC BX                    ; Tang so hang tiep theo len 1 trong vong tinh tong.
 LOOP SUM_LOOP             ; Giam CX va lap lai den khi da cong du n so.
 LEA DX,Q                  ; DX tro den chuoi nhan cua tong.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CALL PRINT_AX
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
; HAM IN SO NGUYEN AX BANG CACH CHIA CHO 10.
PRINT_AX PROC
 PUSH AX                   ; Cat tam AX de thu tuc khong lam thay doi gia tri goi vao.
 PUSH BX                   ; Bao toan BX, thanh ghi duoc dung lam so chia 10.
 PUSH CX                   ; Bao toan CX, thanh ghi dem chu so khi in.
 PUSH DX                   ; Bao toan DX, thanh ghi chua so du/ky tu in.
 XOR CX,CX                 ; Xoa CX ve 0; CX dung lam bo dem so lan khop/so chu so.
 MOV BX,10
 CMP AX,0
 JNE P_DIV
 MOV DL,'0'
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 JMP P_END
P_DIV:
 XOR DX,DX                 ; Xoa DX truoc phep chia de so bi chia DX:AX khong bi du lieu cu.
 DIV BX                    ; Chia DX:AX cho so chia dang luu trong BX; thuong vao AX, so du vao DX.
 PUSH DX                   ; Bao toan DX, thanh ghi chua so du/ky tu in.
 INC CX                    ; Tang bo dem len 1 sau khi tim thay mot ket qua/chu so.
 CMP AX,0
 JNE P_DIV
P_OUT:
 POP DX                    ; Lay chu so da cat ra; cac so du duoc in nguoc lai theo thu tu dung.
 ADD DL,'0'
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 LOOP P_OUT                ; Giam CX; lap lai den khi in het cac chu so.
P_END:
 POP DX                    ; Lay chu so da cat ra; cac so du duoc in nguoc lai theo thu tu dung.
 POP CX                    ; Khoi phuc CX da cat truoc do.
 POP BX                    ; Khoi phuc BX da cat truoc do.
 POP AX                    ; Khoi phuc AX da cat truoc do.
 RET                       ; Ket thuc thu tuc va tro ve lenh ngay sau CALL.
PRINT_AX ENDP
END MAIN
```

---

## Đề 5 — Đổi số thập phân sang nhị phân

**Đề bài:** Nhập số thập phân từ 0 đến 255 và hiển thị ở dạng nhị phân.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[/Nhập n/]
 B --> C{"0 ≤ n ≤ 255?"}
 C -- Không --> B
 C -- Có --> D[Đặt bit = 7]
 D --> E{"bit < 0?"}
 E -- Có --> J([Kết thúc])
 E -- Không --> F{"Bit đang xét bằng 1?"}
 F -- Có --> G[In 1]
 F -- Không --> H[In 0]
 G --> I[Giảm bit]
 H --> I
 I --> E
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: DOC SO THAP PHAN 0..255, SAU DO IN DU 8 BIT TU BIT CAO DEN BIT THAP.
; DOI SO THAP PHAN SANG CHUOI 8 BIT NHI PHAN.
.MODEL SMALL
.STACK 100H
.DATA
 P DB 'NHAP SO (0..255): $'
.CODE
MAIN PROC
 MOV AX,@DATA              ; Nap dia chi segment .DATA vao AX de chuan bi khoi tao DS.
 MOV DS,AX                 ; Gan DS bang segment du lieu, de cac bien trong .DATA truy cap dung.
 LEA DX,P                  ; DX tro den chuoi nhac nhap.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 XOR BX,BX                 ; BX=TICH LUY SO
 MOV SI,0                  ; CO LOI
; DOC CAC CHU SO VA TICH LUY SO TRONG BX.
NHAP:
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CMP AL,13
 JE XUAT
 CMP AL,'0'
 JB SAI
 CMP AL,'9'
 JA SAI
 SUB AL,'0'
 MOV CL,AL
 MOV AX,BX
 MOV DX,10
 MUL DX
 CMP AX,255
 JA SAI
 XOR CH,CH
 ADD AX,CX
 CMP AX,255
 JA SAI
 MOV BX,AX
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
; DANH DAU DA CO KY TU SAI HOAC SO VUOT 255.
SAI:
 MOV SI,1
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
; IN LAN LUOT 8 BIT, BAT DAU TU BIT 7.
XUAT:
 CMP SI,0
 JNE THOAT
 MOV CX,8
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
BIT:
 TEST BX,0080H
 JZ BIT0
 MOV DL,'1'
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 JMP DICH
BIT0:
 MOV DL,'0'
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
DICH:
 SHL BX,1
 LOOP BIT
THOAT:
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
END MAIN
```

---

## Đề 6 — Đảo ngược chuỗi

**Đề bài:** Nhập chuỗi kết thúc bằng Enter và hiển thị theo thứ tự đảo ngược.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[Đặt SI = 0]
 B --> C[/Đọc ký tự/]
 C --> D{"Enter?"}
 D -- Không --> E[Lưu ký tự; tăng SI]
 E --> C
 D -- Có --> F{"SI = 0?"}
 F -- Có --> J([Kết thúc])
 F -- Không --> G[Giảm SI; in ký tự tại SI]
 G --> H{"SI = 0?"}
 H -- Không --> G
 H -- Có --> J
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: LUU CAC KY TU DEN ENTER, SAU DO DOC NGUOC MANG DE IN CHUOI DAO.
; NHAP CHUOI VA IN THEO CHIEU NGUOC.
.MODEL SMALL
.STACK 100H
.DATA
 P DB 'NHAP CHUOI (ENTER DE KET THUC): $'
 BUF DB 255 DUP(?)
.CODE
MAIN PROC
 MOV AX,@DATA              ; Nap dia chi segment .DATA vao AX de chuan bi khoi tao DS.
 MOV DS,AX                 ; Gan DS bang segment du lieu, de cac bien trong .DATA truy cap dung.
 LEA DX,P                  ; DX tro den chuoi nhac nhap.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 XOR SI,SI                 ; Dat chi so SI ve 0 de bat dau tu dau mang.
; LUU TUNG KY TU VAO BUF; SI LA DO DAI CHUOI.
NHAP:
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CMP AL,13
 JE DAO
 MOV BUF[SI],AL
 INC SI                    ; Tang chi so mang len 1 de tro den o tiep theo.
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
; XUONG DONG SAU ENTER.
DAO:
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 MOV DL,13
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 MOV DL,10
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CMP SI,0
 JE THOAT
; GIAM SI ROI IN KY TU CUOI CUNG CHUA IN.
LAP:
 DEC SI
 MOV DL,BUF[SI]
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CMP SI,0
 JNE LAP
THOAT:
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
END MAIN
```

---

## Đề 7 — Kiểm tra nhiệt độ cận trên

**Đề bài:** Nhập nhiệt độ trong khoảng 60–80; giá trị sai thì báo lỗi và yêu cầu nhập lại.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[/Nhập T/]
 B --> C{"Định dạng hợp lệ?"}
 C -- Không --> E[Báo lỗi]
 C -- Có --> D{"60 ≤ T ≤ 80?"}
 D -- Có --> F[Lưu T; báo thành công]
 D -- Không --> E
 E --> B
 F --> G([Kết thúc])
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: DOC NHIEU CHU SO, KIEM TRA LOI NHAP VA CHI CHAP NHAN GIA TRI 60..80.
; NHAP VA KIEM TRA NHIET DO CAN TREN.
.MODEL SMALL
.STACK 100H
.DATA
 P DB 13,10,'NHAP NHIET DO CAN TREN (60-80): $'
 E DB 13,10,'GIA TRI SAI, NHAP LAI.$'
 OK DB 13,10,'DA CHAP NHAN.$'
.CODE
MAIN PROC
 MOV AX,@DATA              ; Nap dia chi segment .DATA vao AX de chuan bi khoi tao DS.
 MOV DS,AX                 ; Gan DS bang segment du lieu, de cac bien trong .DATA truy cap dung.
; BAT DAU MOT LAN NHAP MOI.
NHAP_LAI:
 LEA DX,P                  ; DX tro den chuoi nhac nhap.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 XOR BX,BX
 MOV SI,0
; DOC KY TU; BL LA GIA TRI, SI LA CO LOI NHAP.
DOC:
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CMP AL,13
 JE KIEM_TRA
 CMP AL,'0'
 JB LOI_KY_TU
 CMP AL,'9'
 JA LOI_KY_TU
 SUB AL,'0'
 MOV CL,AL
 MOV AL,BL
 MOV DL,10
 MUL DL
 CMP AH,0
 JNE LOI_KY_TU
 ADD AL,CL
 JC LOI_KY_TU
 MOV BL,AL
 JMP DOC                   ; Tiep tuc doc cho den khi nhan Enter.
; GAN CO LOI NHUNG VAN DOC DEN ENTER.
LOI_KY_TU:
 MOV SI,1
 JMP DOC                   ; Tiep tuc doc cho den khi nhan Enter.
; CHI CHAP NHAN SO KHONG LOI VA NAM TRONG 60..80.
KIEM_TRA:
 CMP SI,0
 JNE BAO_LOI
 CMP BL,60
 JB BAO_LOI
 CMP BL,80
 JA BAO_LOI
 LEA DX,OK
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 JMP THOAT
; THONG BAO LOI VA QUAY LAI NHAP.
BAO_LOI:
 LEA DX,E
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 JMP NHAP_LAI
THOAT:
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
END MAIN
```

---

## Đề 8 — Kết thúc nhập bằng Enter hoặc ESC

**Đề bài:** Nhập chuỗi đến Enter hoặc ESC. ESC thoát; Enter hiển thị chuỗi trên dòng mới.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[Đặt SI = 0]
 B --> C[/Đọc phím/]
 C --> D{"ESC?"}
 D -- Có --> Z([Kết thúc])
 D -- Không --> E{"Enter?"}
 E -- Có --> F[Thêm dấu kết thúc; xuống dòng và in chuỗi]
 F --> G[Đặt SI = 0]
 G --> C
 E -- Không --> H[Lưu ký tự; tăng SI]
 H --> C
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: DOC PHIM KHONG ECHO; ESC THOAT, ENTER IN CHUOI VA BAT DAU CHUOI MOI.
; NHAP CHUOI DEN ENTER HOAC ESC.
.MODEL SMALL
.STACK 100H
.DATA
 P DB 'NHAP CHUOI (ENTER IN, ESC THOAT): $'
 BUF DB 255 DUP(?)
 XUONGDONG DB 13,10,'$'
.CODE
MAIN PROC
 MOV AX,@DATA              ; Nap dia chi segment .DATA vao AX de chuan bi khoi tao DS.
 MOV DS,AX                 ; Gan DS bang segment du lieu, de cac bien trong .DATA truy cap dung.
 LEA DX,P                  ; DX tro den chuoi nhac nhap.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 XOR SI,SI                 ; Dat chi so SI ve 0 de bat dau tu dau mang.
; DOC PHIM KHONG ECHO DE KIEM TRA ESC.
NHAP:
 MOV AH,08H
 INT 21H                    ; DOC KHONG ECHO DE ESC KHONG HIEN KY TU
 CMP AL,1BH
 JE THOAT
 CMP AL,13
 JE IN_CHUOI
 MOV DL,AL
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 MOV BUF[SI],AL
 INC SI                    ; Tang chi so mang len 1 de tro den o tiep theo.
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
; KET THUC BUF, XUONG DONG VA IN CHUOI.
IN_CHUOI:
 MOV BYTE PTR BUF[SI],'$'
 LEA DX,XUONGDONG
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 LEA DX,BUF                ; Lay dia chi dau mang BUF de DOS in chuoi.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 XOR SI,SI                 ; Dat chi so SI ve 0 de bat dau tu dau mang.
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
THOAT:
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
END MAIN
```

---

## Đề 9 — Đổi số thập phân sang hexa

**Đề bài:** Nhập số thập phân từ 0 đến 65535 và hiển thị ở dạng hexa.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[/Nhập chữ số/]
 B --> C{"Ký tự là chữ số?"}
 C -- Không --> B
 C -- Có --> D[n = 10 × n + chữ số]
 D --> E{"Enter?"}
 E -- Không --> B
 E -- Có --> F[Chia n liên tiếp cho 16; đẩy số dư vào stack]
 F --> G[Lấy số dư; đổi 10..15 thành A..F và in]
 G --> H{"Còn chữ số trong stack?"}
 H -- Có --> G
 H -- Không --> I([Kết thúc])
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: TAO SO THAP PHAN 16 BIT; CHIA LIEN TIEP CHO 16 VA IN CAC CHU SO HEXA.
; DOI SO THAP PHAN SANG HEXA.
 
.MODEL SMALL
.STACK 100H
.DATA
 P DB 'NHAP SO THAP PHAN (0..65535): $'
.CODE
MAIN PROC
 MOV AX,@DATA              ; Nap dia chi segment .DATA vao AX de chuan bi khoi tao DS.
 MOV DS,AX                 ; Gan DS bang segment du lieu, de cac bien trong .DATA truy cap dung.
 LEA DX,P                  ; DX tro den chuoi nhac nhap.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 XOR BX,BX                 ; SO TICH LUY
 MOV SI,0                  ; CO LOI/QUA GIOI
; DOC CHU SO, KIEM TRA TRAN 16 BIT ROI CAP NHAT BX.
NHAP:
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CMP AL,13
 JE IN_HEX
 CMP AL,'0'
 JB SAI
 CMP AL,'9'
 JA SAI
 SUB AL,'0'
 MOV CL,AL
 MOV AX,BX
 MOV DX,10
 MUL DX                   ; DX:AX = BX*10
 OR DX,DX
 JNZ SAI
 XOR CH,CH
 ADD AX,CX
 JC SAI
 MOV BX,AX
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
; DANH DAU KY TU KHONG HOP LE HOAC PHEP TINH BI TRAN.
SAI:
 MOV SI,1
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
; CHIA SO CHO 16, DAY CAC SO DU VAO STACK.
IN_HEX:
 CMP SI,0
 JNE THOAT
 MOV AX,BX
 XOR CX,CX                 ; Xoa CX ve 0; CX dung lam bo dem so lan khop/so chu so.
 MOV BX,16
; MOI SO DU LA MOT CHU SO HEXA, LAY RA THEO THU TU NGUOC.
CHIA:
 XOR DX,DX                 ; Xoa DX truoc phep chia de so bi chia DX:AX khong bi du lieu cu.
 DIV BX                    ; Chia DX:AX cho so chia dang luu trong BX; thuong vao AX, so du vao DX.
 PUSH DX                   ; Bao toan DX, thanh ghi chua so du/ky tu in.
 INC CX                    ; Tang bo dem len 1 sau khi tim thay mot ket qua/chu so.
 CMP AX,0
 JNE CHIA
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
; DOI 0..9/A..F THANH MA ASCII VA IN.
IN_RA:
 POP DX                    ; Lay chu so da cat ra; cac so du duoc in nguoc lai theo thu tu dung.
 CMP DL,9
 JBE SO
 ADD DL,7
SO:
 ADD DL,'0'
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 LOOP IN_RA
THOAT:
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
END MAIN
```

---

## Đề 10 — Đếm chữ số trong chuỗi

**Đề bài:** Nhập chuỗi kết thúc bằng Enter; đếm ký tự '0' đến '9' và hiển thị số đếm.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[Đặt count = 0]
 B --> C[/Đọc ký tự/]
 C --> D{"Enter?"}
 D -- Có --> H[Hiển thị count]
 D -- Không --> E{"'0' ≤ ký tự ≤ '9'?"}
 E -- Có --> F[Tăng count]
 E -- Không --> G[Bỏ qua ký tự]
 F --> C
 G --> C
 H --> I([Kết thúc])
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: KIEM TRA TUNG KY TU; TANG BO DEM NEU KY TU NAM TRONG 0..9.
; DEM KY TU LA CHU SO.
.MODEL SMALL
.STACK 100H
.DATA
 P DB 'NHAP CHUOI (ENTER DE KET THUC): $'
 Q DB 13,10,'SO KY TU LA CHU SO: $'
.CODE
MAIN PROC
 MOV AX,@DATA              ; Nap dia chi segment .DATA vao AX de chuan bi khoi tao DS.
 MOV DS,AX                 ; Gan DS bang segment du lieu, de cac bien trong .DATA truy cap dung.
 LEA DX,P                  ; DX tro den chuoi nhac nhap.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 XOR BX,BX
; DOC KY TU DEN ENTER; BX LUU SO LUONG CHU SO.
NHAP:
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CMP AL,13
 JE IN_KQ
 CMP AL,'0'
 JB NHAP
 CMP AL,'9'
 JA NHAP
 INC BX                    ; Tang so hang tiep theo len 1 trong vong tinh tong.
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
; IN THONG BAO VA SO DEM THAP PHAN.
IN_KQ:
 LEA DX,Q                  ; DX tro den chuoi nhan cua tong.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 MOV AX,BX
 CALL PRINT_AX
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
; HAM IN SO NGUYEN AX BANG CACH CHIA CHO 10.
PRINT_AX PROC
 PUSH AX                   ; Cat tam AX de thu tuc khong lam thay doi gia tri goi vao.
 PUSH BX                   ; Bao toan BX, thanh ghi duoc dung lam so chia 10.
 PUSH CX                   ; Bao toan CX, thanh ghi dem chu so khi in.
 PUSH DX                   ; Bao toan DX, thanh ghi chua so du/ky tu in.
 XOR CX,CX                 ; Xoa CX ve 0; CX dung lam bo dem so lan khop/so chu so.
 MOV BX,10
 CMP AX,0
 JNE P_DIV
 MOV DL,'0'
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 JMP P_END
P_DIV:
 XOR DX,DX                 ; Xoa DX truoc phep chia de so bi chia DX:AX khong bi du lieu cu.
 DIV BX                    ; Chia DX:AX cho so chia dang luu trong BX; thuong vao AX, so du vao DX.
 PUSH DX                   ; Bao toan DX, thanh ghi chua so du/ky tu in.
 INC CX                    ; Tang bo dem len 1 sau khi tim thay mot ket qua/chu so.
 CMP AX,0
 JNE P_DIV
P_OUT:
 POP DX                    ; Lay chu so da cat ra; cac so du duoc in nguoc lai theo thu tu dung.
 ADD DL,'0'
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 LOOP P_OUT                ; Giam CX; lap lai den khi in het cac chu so.
P_END:
 POP DX                    ; Lay chu so da cat ra; cac so du duoc in nguoc lai theo thu tu dung.
 POP CX                    ; Khoi phuc CX da cat truoc do.
 POP BX                    ; Khoi phuc BX da cat truoc do.
 POP AX                    ; Khoi phuc AX da cat truoc do.
 RET                       ; Ket thuc thu tuc va tro ve lenh ngay sau CALL.
PRINT_AX ENDP
END MAIN
```

---

## Đề 11 — Tính tổng các số chẵn từ 1 đến N

**Đề bài:** Nhập N (0 < N < 100), tính tổng số chẵn từ 1 đến N và hiển thị kết quả.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[/Nhập N/]
 B --> C{"0 < N < 100?"}
 C -- Không --> B
 C -- Có --> D[Đặt i = 2; S = 0]
 D --> E{"i ≤ N?"}
 E -- Có --> F[S = S + i; tăng i thêm 2]
 F --> E
 E -- Không --> G[Hiển thị S]
 G --> H([Kết thúc])
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: DOC N (1..99), CONG CAC SO CHAN 2,4,... KHONG VUOT QUA N.
; TINH TONG CAC SO CHAN DEN N.
.MODEL SMALL
.STACK 100H
.DATA
 P DB 'NHAP N (1..99): $'
 Q DB 13,10,'TONG SO CHAN = $'
.CODE
MAIN PROC
 MOV AX,@DATA              ; Nap dia chi segment .DATA vao AX de chuan bi khoi tao DS.
 MOV DS,AX                 ; Gan DS bang segment du lieu, de cac bien trong .DATA truy cap dung.
 LEA DX,P                  ; DX tro den chuoi nhac nhap.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 XOR BX,BX
 MOV SI,0
; DOC N THAP PHAN; BX TICH LUY, SI DANH DAU LOI.
NHAP:
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 CMP AL,13
 JE KIEM_TRA
 CMP AL,'0'
 JB SAI
 CMP AL,'9'
 JA SAI
 SUB AL,'0'
 MOV CL,AL
 MOV AX,BX
 MOV DX,10
 MUL DX
 OR DX,DX
 JNZ SAI
 XOR CH,CH
 ADD AX,CX
 CMP AX,99
 JA SAI
 MOV BX,AX
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
SAI:
 MOV SI,1
 JMP NHAP                  ; Quay lai doc ky tu tiep theo.
KIEM_TRA:
 CMP SI,0
 JNE MAIN
 CMP BX,0
 JE MAIN
 XOR AX,AX                 ; Xoa AX ve 0 de bat dau tinh tong/tich luy.
 MOV CX,2
; AX LA TONG, CX LA SO CHAN DANG XET.
TONG:
 CMP CX,BX
 JA IN_KQ
 ADD AX,CX
 ADD CX,2
 JMP TONG
; IN TONG DA TINH DUOC.
IN_KQ:
 PUSH AX                   ; Cat tam AX de thu tuc khong lam thay doi gia tri goi vao.
 LEA DX,Q                  ; DX tro den chuoi nhan cua tong.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 POP AX                    ; Khoi phuc AX da cat truoc do.
 CALL PRINT_AX
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
; HAM IN SO NGUYEN AX BANG CACH CHIA CHO 10.
PRINT_AX PROC
 PUSH AX                   ; Cat tam AX de thu tuc khong lam thay doi gia tri goi vao.
 PUSH BX                   ; Bao toan BX, thanh ghi duoc dung lam so chia 10.
 PUSH CX                   ; Bao toan CX, thanh ghi dem chu so khi in.
 PUSH DX                   ; Bao toan DX, thanh ghi chua so du/ky tu in.
 XOR CX,CX                 ; Xoa CX ve 0; CX dung lam bo dem so lan khop/so chu so.
 MOV BX,10
 CMP AX,0
 JNE P_DIV
 MOV DL,'0'
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 JMP P_END
P_DIV:
 XOR DX,DX                 ; Xoa DX truoc phep chia de so bi chia DX:AX khong bi du lieu cu.
 DIV BX                    ; Chia DX:AX cho so chia dang luu trong BX; thuong vao AX, so du vao DX.
 PUSH DX                   ; Bao toan DX, thanh ghi chua so du/ky tu in.
 INC CX                    ; Tang bo dem len 1 sau khi tim thay mot ket qua/chu so.
 CMP AX,0
 JNE P_DIV
P_OUT:
 POP DX                    ; Lay chu so da cat ra; cac so du duoc in nguoc lai theo thu tu dung.
 ADD DL,'0'
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 LOOP P_OUT                ; Giam CX; lap lai den khi in het cac chu so.
P_END:
 POP DX                    ; Lay chu so da cat ra; cac so du duoc in nguoc lai theo thu tu dung.
 POP CX                    ; Khoi phuc CX da cat truoc do.
 POP BX                    ; Khoi phuc BX da cat truoc do.
 POP AX                    ; Khoi phuc AX da cat truoc do.
 RET                       ; Ket thuc thu tuc va tro ve lenh ngay sau CALL.
PRINT_AX ENDP
END MAIN
```

---

## Đề 12 — Đảo thứ tự bit của mã ASCII

**Đề bài:** Nhập một ký tự, đảo thứ tự 8 bit mã ASCII rồi hiển thị kết quả nhị phân.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[/Nhập ký tự c/]
 B --> C[Đặt r = 0; lặp 8 lần]
 C --> D[Dịch r trái 1 bit]
 D --> E{"Bit cao nhất của c bằng 1?"}
 E -- Có --> F[Đặt bit thấp nhất của r bằng 1]
 E -- Không --> G[Giữ bit thấp nhất của r bằng 0]
 F --> H[Dịch c trái 1 bit]
 G --> H
 H --> I{"Đã lặp đủ 8 lần?"}
 I -- Không --> C
 I -- Có --> J[Hiển thị 8 bit của r]
 J --> K([Kết thúc])
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: DOC ASCII, DAO THU TU 8 BIT BANG PHEP DICH, ROI IN 8 BIT KET QUA.
; DAO 8 BIT MA ASCII VA IN NHI PHAN.
.MODEL SMALL
.STACK 100H
.DATA
 P DB 'NHAP MOT KY TU: $'
 Q DB 13,10,'MA ASCII SAU KHI DAO BIT: $'
.CODE
MAIN PROC
 MOV AX,@DATA              ; Nap dia chi segment .DATA vao AX de chuan bi khoi tao DS.
 MOV DS,AX                 ; Gan DS bang segment du lieu, de cac bien trong .DATA truy cap dung.
 LEA DX,P                  ; DX tro den chuoi nhac nhap.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 MOV BL,AL                 ; BYTE GOC
 XOR BH,BH                 ; BH = KET QUA DAO BIT
 MOV CX,8
; MOI VONG DICH KET QUA, CHEP BIT CAO CUA BL VAO KET QUA BH.
DAO:
 SHL BH,1
 TEST BL,80H
 JZ BIT_0
 OR BH,1
; DICH BL DE XET BIT TIEP THEO.
BIT_0:
 SHL BL,1
 LOOP DAO
 LEA DX,Q                  ; DX tro den chuoi nhan cua tong.
 MOV AH,09H                ; Chon ham DOS 09h: in chuoi ket thuc bang ky tu $.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 MOV AL,BH
 MOV CX,8
; DICH BIT CAO CUA KET QUA VA IN 0 HOAC 1.
IN_BIT:
 SHL AL,1
 JC IN_1
 MOV DL,'0'
 JMP IN_KY_TU
IN_1:
 MOV DL,'1'
IN_KY_TU:
 MOV AH,02H                ; Chon ham DOS 02h: in ky tu dang dat trong DL.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
 LOOP IN_BIT
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
END MAIN
```

---

## Đề 13 — Điều khiển nhiệt độ qua cổng I/O

**Đề bài:** Đọc nhiệt độ cổng 60H: dưới 25 xuất 01H, trên 35 xuất 02H, còn lại xuất 00H ra cổng 61H. Dừng khi nhấn ESC.

**Lưu đồ thuật toán:**

```mermaid
flowchart TD
 A([Bắt đầu]) --> B[Đọc nhiệt độ cổng 60H]
 B --> C{"T < 25?"}
 C -- Có --> D[Xuất 01H cổng 61H]
 C -- Không --> E{"T > 35?"}
 E -- Có --> F[Xuất 02H cổng 61H]
 E -- Không --> G[Xuất 00H cổng 61H]
 D --> H{"Có phím trong bộ đệm?"}
 F --> H
 G --> H
 H -- Không --> B
 H -- Có --> I[Đọc phím]
 I --> J{"ESC?"}
 J -- Có --> K([Kết thúc])
 J -- Không --> B
```

**Code MASM/TASM 8086:**

```x86asm
; MUC DICH: DOC CAM BIEN CONG 60H, DIEU KHIEN CONG 61H VA THOAT KHI NHAN ESC.
; DIEU KHIEN HE THONG NHIET DO QUA CONG I/O.
.MODEL SMALL
.STACK 100H
.CODE
MAIN PROC
; DOC NHIET DO VA CHON NHANH SUOI, QUAT HOAC TAT.
LAP:
 IN AL,60H
 CMP AL,25
 JB SUOI
 CMP AL,35
 JA QUAT
 XOR AL,AL
 OUT 61H,AL
 JMP KIEM_TRA_PHIM
; XUAT 01H DE BAT LO SUOI.
SUOI:
 MOV AL,01H
 OUT 61H,AL
 JMP KIEM_TRA_PHIM
; XUAT 02H DE BAT QUAT.
QUAT:
 MOV AL,02H
 OUT 61H,AL
; KIEM TRA BAN PHIM KHONG CHO; ESC MOI DUNG CHUONG TRINH.
KIEM_TRA_PHIM:
 MOV AH,01H                ; Chon ham DOS 01h: doc mot ky tu, ky tu nhap duoc tra ve trong AL.
 INT 16H
 JZ LAP
 XOR AH,AH
 INT 16H
 CMP AL,1BH
 JNE LAP
 MOV AX,4C00H              ; Chon ham thoat DOS 4Ch, ma ket thuc chuong trinh la 00h.
 INT 21H                   ; Goi dich vu DOS da chon trong AH.
MAIN ENDP
END MAIN
```

---

