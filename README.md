# Kiểm tra hiệu năng API GET

## Mục tiêu

* Sử dụng JMeter để tạo một kịch bản kiểm tra mô phỏng người dùng truy cập API.
* Chạy kịch bản kiểm tra và ghi lại kết quả.
* Phân tích kết quả kiểm tra, bao gồm thời gian phản hồi, số lượng yêu cầu thành công, số lượng yêu cầu thất bại, v.v.
* Dựa trên kết quả phân tích, đưa ra kết luận về hiệu năng của API.

## Kịch bản kiểm tra

### Thread Group

* Số lượng thread: 10
* Ramp-up period: 5 giây
* Loop Count: 1

### HTTP Request

* URL: https://jsonplaceholder.typicode.com/posts
* Method: GET
* Content Encoding: UTF-8

### Listeners

* View Results Tree
* Summary Report
* Aggregate Report

## Kết quả kiểm tra

<img width="1915" height="1137" alt="image" src="https://github.com/user-attachments/assets/3be038ec-d121-4221-9d14-35b6f7778a59" />


## Phân tích kết quả kiểm tra

* Số lượng yêu cầu thành công: 10/10 = 100%
* Số lượng yêu cầu thất bại: 0/10 = 0%
* Thời gian phản hồi trung bình (Average): 211 ms
* Thời gian phản hồi trung vị (Median): 205 ms
* Thời gian phản hồi Percentile 90: 239 ms
* Throughput: 2.1 yêu cầu/giây

## Kết luận

API GET hoạt động ổn định trong quá trình kiểm thử với 10 người dùng đồng thời. Tỷ lệ yêu cầu thành công cao, số lượng lỗi thấp hoặc không có lỗi phát sinh. Thời gian phản hồi ở mức thấp cho thấy API có khả năng đáp ứng tốt các yêu cầu truy xuất dữ liệu.

## Hình ảnh tổng quát

<img width="1914" height="1140" alt="image" src="https://github.com/user-attachments/assets/b0ad9b5a-71be-4904-97f0-381fdb1d2309" />


---

# Kiểm tra hiệu năng API POST

## Mục tiêu

* Sử dụng JMeter để tạo một kịch bản kiểm tra mô phỏng người dùng gửi dữ liệu đến API.
* Chạy kịch bản kiểm tra và ghi lại kết quả.
* Phân tích kết quả kiểm tra, bao gồm thời gian phản hồi, số lượng yêu cầu thành công, số lượng yêu cầu thất bại, v.v.
* Đánh giá khả năng xử lý yêu cầu ghi dữ liệu của API.

## Kịch bản kiểm tra

### Thread Group

* Số lượng thread: 10
* Ramp-up period: 5 giây
* Loop Count: 1

### HTTP Request

* URL: https://jsonplaceholder.typicode.com/posts
* Method: POST
* Content Encoding: UTF-8

### Request Body

```json
{
  "title": "JMeter Test",
  "body": "Performance Testing",
  "userId": 1
}
```

### HTTP Header Manager

| Name         | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Listeners

* View Results Tree
* Summary Report
* Aggregate Report

## Kết quả kiểm tra

<img width="1373" height="87" alt="image" src="https://github.com/user-attachments/assets/d50aa028-a3ae-4aa7-9bcb-84d7e4de0a86" />


## Phân tích kết quả kiểm tra

* Số lượng yêu cầu thành công: 10/10 = 100%
* Số lượng yêu cầu thất bại: 0/10 = 0%
* Thời gian phản hồi trung bình (Average): 473 ms
* Thời gian phản hồi trung vị (Median): 294 ms
* Thời gian phản hồi Percentile 90: 748 ms
* Throughput: 2.1 yêu cầu/giây

## Kết luận

API POST xử lý tốt các yêu cầu gửi dữ liệu trong điều kiện kiểm thử. Tỷ lệ thành công cao và thời gian phản hồi ổn định cho thấy hệ thống có khả năng tiếp nhận và xử lý dữ liệu hiệu quả ở mức tải hiện tại.

## Hình ảnh tổng quát

<img width="408" height="398" alt="image" src="https://github.com/user-attachments/assets/ba432188-844d-4e21-8f4f-fa46e794d604" />

