# AWS Lab: Detect Sensitive Data in Amazon S3 Buckets and Send Notifications Using Amazon Macie

## 1. Mục tiêu bài lab

Bài lab này thực hiện phát hiện dữ liệu nhạy cảm trong Amazon S3 bằng Amazon Macie và gửi cảnh báo qua email bằng Amazon EventBridge kết hợp Amazon SNS.

Mục tiêu chính:

* Tạo S3 bucket để lưu file dữ liệu mẫu.
* Sử dụng Amazon Macie để scan dữ liệu trong S3 bucket.
* Phát hiện dữ liệu nhạy cảm trong file đã upload.
* Tạo Finding trong Amazon Macie.
* Gửi cảnh báo Finding qua email bằng EventBridge và SNS.

---

## 2. Dịch vụ AWS sử dụng

Các dịch vụ AWS được sử dụng trong bài lab:

* Amazon S3
* Amazon Macie
* Amazon EventBridge
* Amazon SNS

---

## 3. Kiến trúc bài lab

Luồng hoạt động của bài lab:

```text id="tdvb00"
User upload file mẫu vào S3
        |
        v
Amazon S3 Bucket
        |
        v
Amazon Macie scan dữ liệu
        |
        v
Macie tạo Finding khi phát hiện dữ liệu nhạy cảm
        |
        v
Amazon EventBridge bắt sự kiện Macie Finding
        |
        v
Amazon SNS gửi cảnh báo qua email
        |
        v
User nhận email cảnh báo
```

---

## 4. Mô tả triển khai

Trong bài lab, một file dữ liệu mẫu được upload vào Amazon S3 bucket. File này chứa dữ liệu nhạy cảm giả lập như email, số điện thoại, số thẻ tín dụng giả và mã SSN giả.

Sau đó, Amazon Macie được sử dụng để scan S3 bucket. Khi phát hiện dữ liệu nhạy cảm trong object của S3, Macie sẽ tạo Finding.

Amazon EventBridge được cấu hình để bắt sự kiện `Macie Finding`. Khi có Finding mới, EventBridge sẽ gửi sự kiện đến Amazon SNS Topic. SNS Topic có email subscription đã được xác nhận, từ đó gửi cảnh báo đến email người dùng.

---

## 5. File dữ liệu mẫu

File mẫu được sử dụng trong bài lab:

```text id="q94saz"
customers-sensitive.csv
```

Ví dụ nội dung file:

```csv id="umjsba"
customer_id,full_name,email,phone,credit_card_number,ssn
1,John Doe,john.doe@example.com,+1-202-555-0143,4111 1111 1111 1111,123-45-6789
2,Jane Smith,jane.smith@example.com,+1-202-555-0199,5555 5555 5555 4444,987-65-4320
3,Michael Brown,michael.brown@example.com,+1-202-555-0177,3782 822463 10005,111-22-3333
```

Lưu ý: Dữ liệu trong file là dữ liệu giả lập, chỉ dùng cho mục đích thực hành lab. Không sử dụng dữ liệu thật của khách hàng hoặc người dùng.

---

## 6. Cấu hình chính

### Amazon S3

S3 bucket được sử dụng để lưu file dữ liệu mẫu.

Thông tin chính:

```text id="rvcil4"
Bucket name: macie-lab-sensitive-data-<unique-name>
Region: us-east-1
Object: customers-sensitive.csv
```

### Amazon Macie

Amazon Macie được bật để scan S3 bucket và phát hiện dữ liệu nhạy cảm.

Thông tin job:

```text id="zprvzx"
Job type: One-time job
Target: S3 bucket chứa file dữ liệu mẫu
Managed data identifiers: Recommended
Job name: macie-s3-sensitive-data-job
```

### Amazon EventBridge

EventBridge rule được dùng để bắt sự kiện Finding từ Amazon Macie.

Event pattern:

```json id="jknrcq"
{
  "source": ["aws.macie"],
  "detail-type": ["Macie Finding"],
  "detail": {
    "category": ["CLASSIFICATION"]
  }
}
```

Target của rule là SNS Topic.

### Amazon SNS

SNS Topic được dùng để gửi cảnh báo qua email.

Thông tin chính:

```text id="wgkx05"
Topic type: Standard
Topic name: macie-sensitive-data-alert-topic
Protocol: Email
Subscription status: Confirmed
```

---

## 7. Kết quả đạt được

Sau khi hoàn thành bài lab, hệ thống đã hoạt động đúng theo luồng yêu cầu:

```text id="yqrodn"
S3 có file dữ liệu nhạy cảm giả lập
→ Amazon Macie scan bucket
→ Macie phát hiện dữ liệu nhạy cảm
→ Macie tạo Finding
→ EventBridge bắt sự kiện Finding
→ SNS gửi email cảnh báo thành công
```

Kết quả chính:

* File dữ liệu mẫu đã được upload vào Amazon S3.
* Amazon Macie Job đã chạy thành công và có trạng thái `Complete`.
* Amazon Macie đã phát hiện dữ liệu nhạy cảm trong S3 object.
* Finding đã được tạo trong Amazon Macie.
* Email cảnh báo từ Amazon SNS đã được gửi thành công.

---

## 8. Ảnh minh chứng kết quả

Bài lab chỉ yêu cầu chụp ảnh kết quả, không cần chụp ảnh toàn bộ quá trình cấu hình.

Các ảnh kết quả cần nộp gồm:

### Ảnh 1: S3 bucket chứa file dữ liệu mẫu

Ảnh chụp màn hình Amazon S3 bucket hiển thị file:

![alt text](/images/image1.png)
```text id="lbyad6"
customers-sensitive.csv
```
---

### Ảnh 2: Amazon Macie Job hoàn thành

Ảnh chụp màn hình Amazon Macie Jobs hiển thị job có trạng thái:
![alt text](/images/image2.png)
```text id="yurx3d"
Complete
```
---

### Ảnh 3: Amazon Macie Findings phát hiện dữ liệu nhạy cảm

Ảnh chụp màn hình Amazon Macie Findings hiển thị Finding liên quan đến dữ liệu nhạy cảm.

![alt text](/images/image3.png)

```text id="wlev5x"
SensitiveData:S3Object/Multiple
```
```
---

### Ảnh 4: Email cảnh báo từ Amazon SNS

    Ảnh chụp email nhận được từ Amazon SNS hoặc AWS Notifications.
![alt text](/images/image4.png)
