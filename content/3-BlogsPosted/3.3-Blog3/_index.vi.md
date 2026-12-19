---
title: "Blog 3"
date: 2026-11-25
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# XÂY DỰNG PIPELINE XỬ LÝ DỮ LIỆU PHẢN HỒI BẤT ĐỒNG BỘ CHỊU TẢI CAO VỚI AMAZON SQS, EVENTBRIDGE VÀ AWS LAMBDA

---

## 1. Thách thức lớn của Kiến trúc Đồng bộ (Synchronous Architecture)
Trong các ứng dụng tiếp nhận thông tin từ người dùng đa kênh (Web Form, Mobile App, Chatbot Telegram, Email inbound), lưu lượng dữ liệu hiếm khi bằng phẳng. Khi doanh nghiệp triển khai một chiến dịch tiếp thị lớn hoặc xảy ra sự cố gián đoạn dịch vụ, lượng phản hồi gửi về có thể tăng vọt gấp hàng chục lần (Traffic Spikes).

Nếu thiết kế hệ thống theo mô hình đồng bộ truyền thống:
$$\text{Client} \longrightarrow \text{API Gateway} \longrightarrow \text{AWS Lambda (Gọi AI Bedrock/Comprehend)} \longrightarrow \text{DynamoDB}$$

Hệ thống sẽ đối mặt với 3 rủi ro chí mạng:
1. **Chạm trần Concurrency Limit:** Nếu 1,000 khách hàng gửi phản hồi trong cùng 1 giây, 1,000 phiên Lambda sẽ khởi chạy đồng thời. Điều này dễ vượt quá giới hạn đồng thời của tài khoản AWS, trả về mã lỗi `429 Too Many Requests`.
2. **Nghẽn độ trễ mạng:** Thời gian suy luận của các mô hình AI kéo dài từ vài trăm mili-giây đến vài giây. Việc giữ kết nối mở lâu khiến phía client dễ bị timeout và trải nghiệm người dùng rất kém.
3. **Mất mát dữ liệu:** Nếu một dịch vụ backend bị nghẽn hoặc gặp sự cố tạm thời, toàn bộ yêu cầu của khách hàng sẽ bị hủy bỏ và không thể phục hồi.

---

## 2. Giải pháp: Kiến trúc Phân tán Tách rời (Decoupled Architecture)

Để giải quyết bài toán trên, giải pháp chuẩn theo AWS Well-Architected là tách rời hoàn toàn **Tầng Tiếp nhận (Ingestion)** và **Tầng Xử lý Nghiệp vụ (Processing)** thông qua dịch vụ hàng đợi thông điệp **Amazon Simple Queue Service (SQS)**:

```
[Khách hàng] 
     │ (Gửi phản hồi)
     ▼
[Amazon API Gateway] 
     │ (Đẩy bản tin)
     ▼
[Amazon SQS (Queue chính)] ─── (Nếu lỗi quá 3 lần) ───► [Amazon SQS (DLQ)]
     │ (Xử lý theo từng Batch)
     ▼
[AWS Lambda Consumer]
     ├──► [Amazon DynamoDB] (Lưu dữ liệu)
     └──► [Amazon EventBridge] ───► [Amazon SNS] (Cảnh báo khẩn cấp)
```

### Các ưu điểm vượt trội:
* **Tiếp nhận phản hồi siêu tốc:** API Gateway chỉ tiếp nhận JSON và đẩy ngay vào SQS rồi phản hồi mã `202 Accepted` cho client trong vòng chưa đầy 50ms.
* **Làm mượt tải (Load Leveling):** SQS đóng vai trò như một hồ chứa đệm, giữ an toàn toàn bộ dữ liệu mà không làm sập backend.
* **Kiểm soát tốc độ xử lý:** AWS Lambda Consumer chỉ lấy ra các lô dữ liệu (batches) vừa phải để xử lý, không bao giờ bị quá tải.

---

## 3. Cơ chế Bảo toàn Dữ liệu với Dead Letter Queue (DLQ) & Redrive Policy

Một vấn đề phổ biến trong xử lý thông điệp là các "tin nhắn độc" (poison pills) — tức các bản tin chứa dữ liệu lỗi khiến code xử lý bị exception liên tục. Nếu không có cơ chế xử lý, Lambda sẽ thử lại vô hạn (retry storm) và làm tắc nghẽn hàng đợi.

### Thiết lập Dead Letter Queue (DLQ):
1. Tạo một SQS Queue phụ làm Dead Letter Queue: `FeedbackProcessingDLQ`.
2. Trên hàng đợi chính `FeedbackProcessingQueue`, cấu hình **Redrive Policy**:
   * Thiết lập `maxReceiveCount = 3`.
   * Gán Target DLQ là `FeedbackProcessingDLQ`.
3. Khi một bản tin bị xử lý thất bại 3 lần liên tiếp, SQS sẽ tự động tách và chuyển bản tin đó sang DLQ. Hàng đợi chính tiếp tục xử lý các bản tin khác bình thường.
4. Quản trị viên có thể kiểm tra log lỗi trên CloudWatch, sửa lỗi code và sử dụng tính năng **SQS DLQ Redrive** để đẩy ngược các bản tin trong DLQ về hàng đợi chính để xử lý lại an toàn.

---

## 4. Định tuyến Thông minh với Amazon EventBridge

Sau khi Lambda Consumer xử lý xong và lưu phản hồi vào DynamoDB, nó sẽ phát một sự kiện (Event) lên Custom EventBus của **Amazon EventBridge**.

Amazon EventBridge cho phép lọc và định tuyến sự kiện cực kỳ linh hoạt dựa trên nội dung (Content-based Filtering):
* **Rule 1 (Phản hồi tiêu cực khẩn cấp):**
  ```json
  {
    "source": ["feedback.system"],
    "detail-type": ["CriticalFeedbackDetected"],
    "detail": {
      "sentiment": ["NEGATIVE"],
      "priority": ["HIGH"]
    }
  }
  ```
  -> Kích hoạt **Amazon SNS Topic** gửi thông báo khẩn qua Email và Telegram webhook tới đội ngũ quản lý.
* **Khả năng mở rộng:** Trong tương lai, nếu cần thêm tính năng gửi tin nhắn cảm ơn cho khách hàng hài lòng (`POSITIVE`), chúng ta chỉ cần tạo thêm một Rule mới trên EventBridge mà không cần can thiệp sửa đổi bất kỳ dòng code nào ở tầng tiếp nhận hay xử lý!

---

## 5. Hướng dẫn Code mẫu AWS Lambda Consumer xử lý Batch SQS

Đoạn mã Python dưới đây minh họa kỹ thuật xử lý từng lô (Batch Processing) và trả về `batchItemFailures` để SQS chỉ thử lại đúng các message bị lỗi:

```python
import json
import boto3

dynamodb = boto3.resource('dynamodb', region_name='ap-southeast-1')
eventbridge = boto3.client('eventbridge', region_name='ap-southeast-1')
feedback_table = dynamodb.Table('CustomerFeedback')

def lambda_handler(event, context):
    batch_item_failures = []
    
    # Duyệt qua từng bản tin SQS trong lô được gửi tới
    for record in event['Records']:
        message_id = record['messageId']
        try:
            body = json.loads(record['body'])
            feedback_id = body['feedbackId']
            sentiment = body.get('sentiment', 'NEUTRAL')
            
            # 1. Ghi dữ liệu vào Amazon DynamoDB
            feedback_table.put_item(Item=body)
            
            # 2. Phát sự kiện lên EventBridge nếu phát hiện khiếu nại nghiêm trọng
            if sentiment == 'NEGATIVE' or body.get('priority') == 'HIGH':
                eventbridge.put_events(
                    Entries=[{
                        'Source': 'feedback.system',
                        'DetailType': 'CriticalFeedbackDetected',
                        'Detail': json.dumps(body),
                        'EventBusName': 'CustomerFeedbackBus'
                    }]
                )
        except Exception as err:
            print(f"[ERROR] Thất bại khi xử lý message {message_id}: {str(err)}")
            # Ghi nhận message lỗi để SQS xử lý retry riêng biệt
            batch_item_failures.append({"itemIdentifier": message_id})
            
    # Báo cho SQS biết danh sách các bản tin cần thử lại
    return {"batchItemFailures": batch_item_failures}
```

---

## 6. Kết quả Kiểm thử Chịu tải (Stress Testing)
Hệ thống đã trải qua bài kiểm thử tải trọng cao với công cụ Locust, bắn liên tục 1,500 requests/giây trong 5 phút:
* **Tỷ lệ thành công tầng tiếp nhận (Ingestion Success Rate):** **100%** (không có lỗi 429 hay 500).
* **Độ trễ phản hồi API Gateway:** Duy trì trung bình **42 ms**.
* **Độ bền dữ liệu:** 100% bản tin đều được xếp hàng và xử lý tuần tự qua Lambda, không có bất kỳ bản ghi nào bị thất thoát.

---

## 7. Tài liệu tham khảo (References)
* [Amazon SQS Dead Letter Queues Documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
* [Amazon EventBridge Rules and Content Filtering](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html)
* [AWS Lambda with Amazon SQS Partial Batch Responses](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html#services-sqs-batchfailurereporting)
* [AWS Architecture Center - Decoupled Serverless Patterns](https://aws.amazon.com/architecture/)

---

## 8. Link bài viết đã đăng trên Facebook Cộng đồng
* **Bài viết chính thức tại AWS Study Group VN:** [https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350425189055773/](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350425189055773/)

