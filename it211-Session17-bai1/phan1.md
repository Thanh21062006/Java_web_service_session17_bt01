Phần 1 - Phân tích logic

Lỗi nằm ở đoạn này:

// Tạo key để ký JWT
Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);

// ...

// Tạo MỘT key mới hoàn toàn khác
Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);

Khi tạo JWT:

.signWith(key, SignatureAlgorithm.HS256)

JWT được ký bằng key.

Nhưng khi xác minh:

.setSigningKey(differentKey)
.parseClaimsJws(jwtToken);

lại dùng differentKey.

 Hai key này hoàn toàn khác nhau.

JWT hoạt động như thế nào?
Bước 1: Tạo JWT

Server dùng Secret Key để ký:

Payload + SecretKey
↓
Signature

JWT tạo ra:

Header.Payload.Signature
Bước 2: Xác minh JWT

Khi client gửi JWT lên:

JWT + SecretKey
↓
Kiểm tra Signature

Server phải dùng đúng Secret Key đã dùng để ký.

Nếu dùng key khác:

JWT được ký bằng Key A

Nhưng kiểm tra bằng Key B

thì chữ ký không khớp.

Kết quả:

SignatureException

hoặc

JwtException

và rơi vào:

catch (Exception e)

in ra:

Invalid JWT: ...
Nguyên tắc quan trọng

JWT là:

Create Token  ---> Secret Key X

Verify Token  ---> Secret Key X

Không được:

Create Token  ---> Secret Key X

Verify Token  ---> Secret Key Y

vì chữ ký sẽ không còn hợp lệ.