# THAY ĐỔI LOG LEVEL ĐỘNG KHÔNG CẦN RESTART VỚI ACTUATOR

1. Expose `loggers` trong `application.yml`.
2. Gửi HTTP POST (Postman / curl) để chuyển `com.storex.payment` sang `DEBUG`:
   ```bash
   curl -X POST http://localhost:8080/actuator/loggers/com.storex.payment \
     -H "Content-Type: application/json" \
     -d '{"configuredLevel": "DEBUG"}'
   ```
3. Kiểm tra lại trạng thái hiện tại: `GET http://localhost:8080/actuator/loggers/com.storex.payment`.
