## Feature Workflow - User Flow

### Giới thiệu
Tài liệu mô tả luồng người dùng (user flow) cho các tính năng chính trong TeamUp Mobile App.

---
### User Flow 1: Đăng Ký và Xác Thực Email

#### Sequence Diagram: Đăng Ký Tài Khoản

```mermaid
sequenceDiagram
    participant U as User
    participant A as MobileApp
    participant API as BackendAPI
    participant DB as Database
    participant E as EmailService
    
    U->>A: Nhấn "Đăng ký tài khoản"
    A-->>U: Hiển thị form đăng ký
    
    U->>A: Điền thông tin đăng ký
    Note over U,A: Email, mật khẩu, họ tên,<br/>MSSV, trường đại học
    
    U->>A: Nhấn "Đăng ký"
    A->>API: POST /auth/register
    API->>DB: Kiểm tra email đã tồn tại
    
    alt Email đã tồn tại
        DB-->>API: Email đã có
        API-->>A: Lỗi: Email đã được sử dụng
        A-->>U: Hiển thị lỗi
    else Email chưa tồn tại
        DB-->>API: Email khả dụng
        API->>DB: Tạo user (trạng thái: chưa xác thực)
        DB-->>API: Đã tạo user
        API->>E: Gửi email xác thực
        E-->>API: Đã gửi email
        API-->>A: Đăng ký thành công
        A-->>U: "Kiểm tra email để xác thực"
    end
    
    U->>U: Mở email và nhấn link xác thực
    U->>A: Mở link xác thực
    A->>API: GET /auth/verify-email?token=...
    API->>DB: Xác thực token và cập nhật trạng thái user
    
    alt Token hợp lệ
        DB-->>API: Xác thực thành công
        API-->>A: Xác thực thành công
        A-->>U: "Tài khoản đã được xác thực"
        A-->>U: Chuyển đến màn hình đăng nhập
    else Token không hợp lệ
        DB-->>API: Token không hợp lệ hoặc hết hạn
        API-->>A: Xác thực thất bại
        A-->>U: "Link xác thực không hợp lệ"
    end
```

### User Flow 2: Tìm Kiếm và Tham Gia Nhóm

#### Sequence Diagram: Tìm Kiếm và Tham Gia Nhóm

```mermaid
sequenceDiagram
    participant U as User
    participant A as MobileApp
    participant API as BackendAPI
    participant DB as Database
    participant L as GroupLeader
    
    U->>A: Mở app và đăng nhập
    A->>API: POST /auth/login
    API->>DB: Xác thực thông tin đăng nhập
    DB-->>API: Người dùng được xác thực
    API-->>A: JWT token
    A-->>U: Hiển thị màn hình chính
    
    U->>A: Nhấn "Tìm nhóm"
    U->>A: Nhập tên/mã môn học
    A->>API: GET /groups/search?query=...
    API->>DB: Tìm kiếm nhóm theo môn học
    DB-->>API: Danh sách nhóm phù hợp
    API-->>A: Kết quả tìm kiếm nhóm
    A-->>U: Hiển thị danh sách nhóm
    
    U->>A: Chọn nhóm để xem chi tiết
    A->>API: GET /groups/{groupId}
    API->>DB: Lấy thông tin chi tiết nhóm
    DB-->>API: Chi tiết nhóm + thành viên
    API-->>A: Thông tin nhóm
    A-->>U: Hiển thị chi tiết nhóm
    
    U->>A: Nhấn "Xin tham gia"
    U->>A: Viết tin nhắn giới thiệu
    A->>API: POST /groups/{groupId}/join-requests
    
    API->>DB: Kiểm tra user có thuộc lớp của nhóm không
    alt Sinh viên không thuộc lớp
        DB-->>API: User không cùng lớp
        API-->>A: Lỗi: Bạn không thuộc lớp này
        A-->>U: "Không thể tham gia - không cùng lớp"
    else Sinh viên thuộc cùng lớp
        DB-->>API: User được xác thực cho lớp
        API->>DB: Tạo yêu cầu tham gia
        DB-->>API: Đã tạo yêu cầu
        API->>L: Thông báo push (yêu cầu tham gia)
        API-->>A: Gửi yêu cầu thành công
        A-->>U: "Yêu cầu đã được gửi"
    end
    
    L->>A: Xem yêu cầu tham gia
    L->>A: Chấp nhận/Từ chối yêu cầu
    A->>API: PUT /join-requests/{requestId}
    API->>DB: Cập nhật trạng thái yêu cầu
    DB-->>API: Đã cập nhật trạng thái
    API->>U: Thông báo push (kết quả)
    API-->>A: Đã xử lý yêu cầu
    A-->>L: "Đã xử lý yêu cầu"
    
    alt Được chấp nhận
        U->>A: Nhận thông báo chấp nhận
        A->>API: GET /groups/{groupId}/members
        API-->>A: Danh sách thành viên nhóm
        A-->>U: Hiển thị danh sách thành viên nhóm
    else Bị từ chối
        U->>A: Nhận thông báo từ chối
        A-->>U: Quay lại tìm nhóm khác
    end
```

**Các bước chi tiết:**
1. **Đăng nhập**: Xác thực người dùng và nhận JWT token
2. **Tìm kiếm**: Gửi query tìm kiếm đến server và nhận kết quả
3. **Xem chi tiết**: Lấy thông tin đầy đủ về nhóm và thành viên
4. **Gửi yêu cầu**: Tạo join request và thông báo cho trưởng nhóm
5. **Chờ phê duyệt**: Trưởng nhóm xử lý và gửi kết quả
6. **Kết quả**: Xem danh sách thành viên hoặc tìm nhóm khác

### User Flow 3: Tạo Nhóm Mới

#### Sequence Diagram: Tạo Nhóm Mới

```mermaid
sequenceDiagram
    participant L as Leader
    participant A as MobileApp
    participant API as BackendAPI
    participant DB as Database
    participant EXT as ExternalSystem
    
    L->>A: Nhấn "Tạo nhóm mới"
    A-->>L: Hiển thị form tạo nhóm
    
    L->>A: Điền thông tin nhóm
    Note over L,A: Tên nhóm, mã môn học,<br/>tên môn học, tên lớp,<br/>mô tả, số thành viên tối đa
    
    L->>A: Nhấn "Tạo nhóm"
    A->>API: POST /groups
    
    API->>DB: Xác thực user thuộc lớp
    Note over API,DB: Kiểm tra studentId + className<br/>trong bản ghi enrollment
    
    alt Sinh viên không thuộc lớp
        DB-->>API: User không có trong lớp
        API-->>A: Lỗi: Bạn không thuộc lớp này
        A-->>L: Hiển thị lỗi, yêu cầu kiểm tra lại
    else Sinh viên thuộc lớp
        DB-->>API: User được xác thực cho lớp
        API->>DB: Kiểm tra tên nhóm trùng lặp trong lớp
        
        alt Tên nhóm đã tồn tại trong lớp
            DB-->>API: Tên nhóm đã có trong lớp
            API-->>A: Lỗi: Tên nhóm đã tồn tại trong lớp
            A-->>L: Hiển thị lỗi, yêu cầu đổi tên
        else Tên nhóm khả dụng
            DB-->>API: Tên khả dụng
            API->>DB: Tạo nhóm mới với ràng buộc lớp
            DB-->>API: Đã tạo nhóm với ID
            API->>DB: Thêm người tạo làm trưởng nhóm
            DB-->>API: Đã gán vai trò trưởng nhóm
            API-->>A: Tạo nhóm thành công
            A-->>L: "Nhóm đã được tạo thành công"
            A-->>L: Chuyển đến màn hình quản lý nhóm
        end
    end
```

**Các bước chi tiết:**
1. **Khởi tạo**: Nhấn tạo nhóm và hiển thị form
2. **Điền thông tin**: Nhập các thông tin bắt buộc bao gồm tên lớp
3. **Kiểm tra lớp**: Xác minh sinh viên có thuộc lớp đó không
4. **Validation tên**: Kiểm tra tên nhóm không trùng lặp trong cùng lớp
5. **Tạo nhóm**: Lưu thông tin nhóm với ràng buộc lớp học
6. **Phân quyền**: Tự động chỉ định người tạo làm trưởng nhóm
7. **Hoàn thành**: Chuyển đến màn hình quản lý nhóm

**Lưu ý về kiểm tra lớp:**
- Hệ thống sẽ kiểm tra MSSV của sinh viên có trong danh sách lớp không
- Chỉ sinh viên thuộc lớp mới được tạo nhóm cho lớp đó
- Tên nhóm chỉ cần unique trong cùng một lớp (không phải toàn bộ hệ thống)

### User Flow 4: Quản Lý Thành Viên Trong Nhóm
#### Sequence Diagram: Quản Lý Yêu Cầu Tham Gia

```mermaid
sequenceDiagram
    participant L as GroupLeader
    participant A as MobileApp
    participant API as BackendAPI
    participant DB as Database
    participant U as NewUser
    
    L->>A: Vào màn hình quản lý nhóm
    A->>API: GET /groups/{groupId}/join-requests
    API->>DB: Lấy các yêu cầu đang chờ
    DB-->>API: Danh sách yêu cầu tham gia
    API-->>A: Dữ liệu yêu cầu tham gia
    A-->>L: Hiển thị danh sách yêu cầu
    
    Note over L,A: Có thông báo khi có yêu cầu mới
    U->>API: POST /groups/{groupId}/join-requests
    API->>DB: Tạo yêu cầu tham gia
    API->>L: Thông báo push (yêu cầu mới)
    
    L->>A: Nhấn vào yêu cầu mới
    A->>API: GET /users/{userId}/profile
    API->>DB: Lấy thông tin profile user
    DB-->>API: Thông tin người dùng
    API-->>A: Dữ liệu profile user
    A-->>L: Hiển thị profile người xin tham gia
    
    alt Chấp nhận yêu cầu
        L->>A: Nhấn "Chấp nhận"
        A->>API: PUT /join-requests/{requestId}/approve
        API->>DB: Cập nhật trạng thái yêu cầu thành đã chấp nhận
        API->>DB: Thêm user vào thành viên nhóm
        DB-->>API: Đã thêm thành viên thành công
        API->>U: Thông báo push (được chấp nhận)
        API-->>A: "Đã chấp nhận thành viên"
        A-->>L: Cập nhật danh sách thành viên
        
    else Từ chối yêu cầu
        L->>A: Nhấn "Từ chối"
        A->>API: PUT /join-requests/{requestId}/reject
        API->>DB: Cập nhật trạng thái yêu cầu thành bị từ chối
        DB-->>API: Đã từ chối yêu cầu
        API->>U: Thông báo push (bị từ chối)
        API-->>A: "Đã từ chối yêu cầu"
        A-->>L: Xóa yêu cầu khỏi danh sách
    end
```

#### Sequence Diagram: Quản Lý Thành Viên Hiện Tại

```mermaid
sequenceDiagram
    participant L as GroupLeader
    participant A as Mobile
    participant API as Backend API
    participant DB as Database
    participant M as Member
    
    L->>A: Xem danh sách thành viên
    A->>API: GET /groups/{groupId}/members
    API->>DB: Get group members
    DB-->>API: Members list
    API-->>A: Members data
    A-->>L: Hiển thị thành viên nhóm
    
    L->>A: Nhấn vào thành viên cụ thể
    A-->>L: Hiển thị menu hành động
    
    alt Xóa thành viên
        L->>A: Chọn "Xóa khỏi nhóm"
        A-->>L: Hiển thị xác nhận
        L->>A: Xác nhận xóa
        A->>API: DELETE /groups/{groupId}/members/{userId}
        API->>DB: Remove user from group
        DB-->>API: Member removed
        API->>M: Push notification (removed)
        API-->>A: "Đã xóa thành viên"
        A-->>L: Cập nhật danh sách
        
    else Thay đổi vai trò
        L->>A: Chọn "Thay đổi vai trò"
        A-->>L: Hiển thị danh sách vai trò
        L->>A: Chọn vai trò mới
        A->>API: PUT /groups/{groupId}/members/{userId}/role
        API->>DB: Update member role
        DB-->>API: Role updated
        API->>M: Push notification (role changed)
        API-->>A: "Đã cập nhật vai trò"
        A-->>L: Cập nhật danh sách
    end
```

#### Sequence Diagram: Quản Lý Thành Viên Hiện Tại

```mermaid
sequenceDiagram
    participant L as GroupLeader
    participant A as MobileApp
    participant API as BackendAPI
    participant DB as Database
    participant M as Member
    
    L->>A: Xem danh sách thành viên
    A->>API: GET /groups/{groupId}/members
    API->>DB: Lấy thành viên nhóm
    DB-->>API: Danh sách thành viên
    API-->>A: Dữ liệu thành viên
    A-->>L: Hiển thị thành viên nhóm
    
    L->>A: Nhấn vào thành viên cụ thể
    A-->>L: Hiển thị menu hành động
    
    alt Xóa thành viên
        L->>A: Chọn "Xóa khỏi nhóm"
        A-->>L: Hiển thị xác nhận
        L->>A: Xác nhận xóa
        A->>API: DELETE /groups/{groupId}/members/{userId}
        API->>DB: Xóa user khỏi nhóm
        DB-->>API: Đã xóa thành viên
        API->>M: Thông báo push (bị xóa)
        API-->>A: "Đã xóa thành viên"
        A-->>L: Cập nhật danh sách
        
    
    end
```

**Các bước chi tiết:**
1. **Xem yêu cầu**: Hiển thị danh sách yêu cầu tham gia đang chờ
2. **Nhận thông báo**: Push notification khi có yêu cầu mới
3. **Xem profile**: Kiểm tra thông tin người xin tham gia
4. **Quyết định**: Chấp nhận hoặc từ chối yêu cầu
5. **Quản lý thành viên**: Xem, xóa thành viên
6. **Thông báo**: Gửi kết quả cho người được tác động
