# Giải pháp thiết bộ meeting phòng họp Logitech GROUP

![logitech-group](https://resource.logitech.com/content/dam/logitech/en/products/video-conferencing/group-conferencecam/gallery/group-gallery-1.png)

Chi tiết về bộ sản phẩm Logitech GROUP giúp tôi. Nhất là phần kết nối như nào   
Bộ **Logitech GROUP** là hệ thống hội nghị truyền hình dành cho phòng họp vừa–lớn. Điểm quan trọng nhất cần hiểu là: **Camera và loa/micro không cắm trực tiếp vào máy tính. Tất cả đi qua HUB trung tâm, rồi HUB chỉ dùng 1 cổng USB để nối với máy tính.**   
### 1. Bộ Logitech GROUP gồm những gì?   
Bộ tiêu chuẩn có **camera PTZ**, **speakerphone trung tâm** (loa + cụm micro), **HUB**, điều khiển từ xa, bộ nguồn, giá gắn camera và các dây kết nối. Camera hỗ trợ Full HD 1080p/30fps, góc nhìn khoảng 90°, zoom HD 10x và điều khiển quay/quét/zoom bằng remote hoặc bàn speakerphone.   
Speakerphone tích hợp 4 micro đa hướng, loa, chống vọng và giảm nhiễu. Tầm thu micro tiêu chuẩn khoảng **6 m**; nếu gắn thêm bộ **2 micro mở rộng** thì phạm vi có thể tăng lên khoảng **8,5 m**.   
### 2. Sơ đồ kết nối quan trọng nhất   
Bạn có thể hình dung như sau:   
```

                 ┌──────────── CAMERA PTZ
                 │             Logitech GROUP
                 │             │
                 │       dây Mini-DIN 6 pin ~5m
                 │             │
                 │             ▼
PC / Laptop ─USB─┤          ┌───────┐
                 └─────────►│  HUB  │◄──────── Nguồn điện
                            └───────┘
                                ▲
                                │
                         dây Mini-DIN ~5m
                                │
                                │
                       ┌─────────────────┐
                       │  SPEAKERPHONE   │
                       │ loa + 4 micro   │
                       └─────────────────┘
                         ▲             ▲
                         │             │
                  Mic mở rộng    Mic mở rộng
                    (tùy chọn)      (tùy chọn)


```
Cụ thể, **camera → HUB** bằng dây Mini-DIN 6-pin, **speakerphone → HUB** bằng một dây Mini-DIN 6-pin khác, **nguồn → HUB**, sau đó **HUB → máy tính bằng USB**. Máy Windows/Mac/ChromeOS sẽ nhận cả camera lẫn thiết bị âm thanh thông qua kết nối USB này.   
Đây là thiết kế khá tiện khi triển khai phòng họp vì dưới bàn chỉ cần đặt HUB, sau đó kéo một dây lên camera và một dây tới speakerphone.   
### 3. Còn TV/màn hình kết nối ở đâu?   
Điểm này rất hay bị nhầm: **TV hoặc máy chiếu không cắm vào HUB Logitech GROUP.**   
TV phải nối **trực tiếp với máy tính** bằng HDMI, DisplayPort, USB-C → HDMI... tùy máy.   
Sơ đồ hoàn chỉnh thường sẽ là:   
```

                         HDMI / USB-C
                    ┌────────────────────► TV / màn hình
                    │
              ┌─────┴─────┐
              │ PC/Laptop │
              └─────┬─────┘
                    │ USB
                    ▼
                  GROUP
                   HUB
                  /   \
                 /     \
            Camera    Speakerphone


```
Tài liệu Logitech cũng hướng dẫn màn hình/máy chiếu ngoài là thiết bị **kết nối với computer**, trong khi GROUP kết nối vào computer qua USB.   
Ví dụ bạn dùng laptop:   
**Laptop USB → Logitech GROUP**   
**Laptop HDMI → TV 65"**   
Sau đó mở Microsoft Teams/Zoom/Google Meet trên laptop.   
### 4. Khi vào Zoom/Teams thì chọn thiết bị thế nào?   
Sau khi cắm USB của HUB vào máy tính, Logitech GROUP hoạt động theo kiểu **plug-and-play USB/UVC**.   
Trong Zoom/Teams bạn đặt:   
```

Camera:
Logitech GROUP

Microphone:
Logitech GROUP

Speaker:
Logitech GROUP


```
Khi đó luồng hoạt động sẽ là:   
```

Người trong phòng
      │
      ▼
Micro GROUP
      │
      ▼
GROUP Hub → USB → Laptop → Zoom/Teams → Internet

Người đầu xa
      │
      ▼
Zoom/Teams → Laptop → USB → GROUP Hub
                         │
                         ▼
                    Loa GROUP


```
Còn hình ảnh:   
```

Camera GROUP
     │
     ▼
GROUP Hub → USB → Laptop → Zoom/Teams


```
### 5. HUB có những cổng gì?   
HUB là thành phần rất quan trọng. Theo thông số Logitech, HUB có **2 đầu vào Mini-DIN 6-pin** dành cho camera và speakerphone, một kết nối **USB Mini-B → USB-A** đi đến máy chủ/máy tính và nguồn điện riêng. HUB sử dụng USB 2.0 High-Speed.   
Dây tiêu chuẩn hiện Logitech công bố gồm:   
|              Kết nối   <br> |              Dây   <br> |
|:----------------------------|:------------------------|
|         Camera → HUB   <br> |   khoảng **5 m**   <br> |
|   Speakerphone → HUB   <br> |   khoảng **5 m**   <br> |
|         HUB → PC/Mac   <br> |   khoảng **2 m**   <br> |
|          Nguồn → HUB   <br> |   khoảng **3 m**   <br> |

Logitech cũng liệt kê dây kéo dài cho camera/speakerphone **10 m và 15 m** cho các phòng lớn hơn.   
### 6. Hai micro mở rộng kết nối thế nào?   
Nếu mua **Logitech GROUP Expansion Mics**, hai micro này **không cắm vào HUB**.   
Chúng cắm vào **2 cổng trên speakerphone GROUP**:   
```

       Mic mở rộng 1
             │
             ▼
      ┌──────────────┐
      │ Speakerphone │
      │    GROUP     │
      └──────────────┘
             ▲
             │
       Mic mở rộng 2

             │
             ▼
            HUB


```
Speakerphone có hai đầu vào dành cho satellite/expansion microphone; mỗi micro mở rộng dùng đầu nối D-Sub và dây khoảng 2,4 m.   
Thiết kế này rất phù hợp với bàn họp dài: speakerphone ở giữa bàn, hai micro phụ đặt về hai đầu bàn.   
### 7. Bluetooth của GROUP dùng để làm gì?   
Speakerphone GROUP có **Bluetooth 4.0 và NFC**. Bạn có thể ghép điện thoại với speakerphone để sử dụng GROUP như **loa/micro cho cuộc gọi âm thanh**.   
Nhưng cần lưu ý:   
**Bluetooth không thay thế kết nối USB cho hệ thống camera hội nghị.**   
Ví dụ:   
```

Điện thoại
    │
 Bluetooth
    │
    ▼
Speakerphone GROUP


```
→ phù hợp gọi thoại.   
Còn muốn dùng:   
```

Camera + Micro + Loa
         │
      Zoom/Teams


```
thì cách tiêu chuẩn vẫn là:   
```

GROUP HUB ──USB──► PC/Laptop


```
### 8. Một cấu hình phòng họp thực tế   
Ví dụ phòng họp có bàn dài và TV 65":   
```

                       TƯỜNG
             ┌─────────────────────┐
             │       TV 65"        │
             └─────────────────────┘
                       ▲
                     HDMI
                       │
                 Laptop/PC
                       │
                      USB
                       │
                       ▼
                      HUB
                    /     \
                  /         \
             Camera         Speakerphone
               │                │
       đặt trên/dưới TV         │
                            giữa bàn
                          /           \
                    Mic mở rộng   Mic mở rộng


```
Camera có thể đặt phía trên hoặc dưới màn hình; HUB có thể giấu dưới bàn hoặc sau tủ AV; speakerphone đặt giữa bàn. Với phòng dài thì thêm hai mic mở rộng.   
### 9. Điều mình lưu ý nếu bạn định triển khai cố định   
Logitech GROUP **không phải một thiết bị họp độc lập** kiểu Room Appliance. Bản thân camera/HUB không chạy Zoom hoặc Teams. Bạn vẫn cần **PC/laptop/mini PC** chạy phần mềm họp. Logitech mô tả rõ thiết bị phải kết nối với computer để sử dụng.   
Vì vậy với phòng họp cố định, sơ đồ đơn giản nhất là:   
**TV ← HDMI ← Mini PC → USB → Logitech GROUP**   
Sau đó để mini PC cố định trong phòng. Người dùng chỉ cần bật TV, mở Teams/Zoom và họp.   
Nếu bạn cho mình biết **phòng của bạn dài × rộng bao nhiêu, TV đặt ở đâu, máy tính đặt trên bàn hay sau TV**, mình có thể vẽ luôn **sơ đồ đấu nối Logitech GROUP cho đúng phòng của bạn**, bao gồm vị trí HUB, camera, speakerphone, 2 mic mở rộng và chiều dài dây cần dùng.   
