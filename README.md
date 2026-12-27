# san-cisco-zone-generator
Tạo cấu hình device-alias, zone và zoneset cho Fibre Channel switch (mẫu đang dùng Dell MDS 9132T)

Dùng tại: https://hieptran159.github.io/san-cisco-zone-generator/

- **Hai fabric:** thẻ Fabric A và Fabric B có danh sách port và cấu hình riêng; tạo lệnh cho từng fabric rồi dán vào switch của đúng fabric đó. pWWN nhập ở cả hai fabric thì báo lỗi.
- **Import hàng loạt:** dán cột alias và cột pWWN, mỗi dòng một cái. Dòng trống ở giữa được giữ nguyên để hai cột không lệch nhau; hai cột khác số dòng thì công cụ hỏi lại.
- **Dữ liệu mẫu:** mỗi fabric mở sẵn vài dòng mẫu (chữ mờ); khi import, các dòng mẫu của phần đó tự xoá, dòng đã sửa tay thì giữ lại.
- **Kiểm tra trước khi tạo lệnh:** thiếu alias hoặc pWWN, pWWN không đủ 16 số hex, tên sai ký tự hoặc quá dài, alias / pWWN / tên zone bị trùng.
- **Enhanced zoning:** chạy `show zone status vsan <id>`, thấy `mode: enhanced` thì tick ô "VSAN dùng enhanced zoning" để có thêm lệnh `zone commit`.
- `zoneset activate` thay zoneset đang chạy trong VSAN; VSAN đã có zoneset thì nhập đúng tên zoneset đó.

Lệnh đối chiếu với [Cisco MDS 9000 NX-OS Fabric Configuration Guide 9.x](https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/fabric/cisco-mds-9000-nx-os-fabric-configuration-guide-9x/configuring_and_managing_zones.html), chưa chạy thử trên switch thật. Hãy thử trên môi trường kiểm thử trước.
