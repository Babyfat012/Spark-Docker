# 🚀 Cài đặt Apache Spark bằng Docker

Apache Spark là công cụ phổ biến dành cho xử lý dữ liệu, đặc biệt là dữ liệu lớn (Big Data).  

---

## 🔹 Kiến trúc tổng quát của Spark

![Kiến trúc tổng quát của Spark](spark-architecture.png) 

1. **Master Node**  
   - **Driver Program**: Chương trình của chúng ta.  
   - **SparkContext** (hoặc `SparkSession` trong SparkSQL): Là điểm vào chính, kết nối đến Cluster Manager, yêu cầu tài nguyên và phân chia công việc thành nhiều *tasks*.  

2. **Cluster Manager**  
   - Nhiệm vụ: Quản lý tài nguyên trong cluster (CPU, RAM).  
   - Nhận yêu cầu từ Driver Program và quyết định việc cấp tài nguyên cho các Worker.  

3. **Worker Node**  
   - Mỗi Worker là một “công nhân”, có nhiều **Executors**.  
   - **Executor** sẽ chạy các **Task**.  
   - **Task**: đơn vị nhỏ nhất của công việc Spark.  
   - **Cache**: nơi Spark có thể giữ dữ liệu trong bộ nhớ để tái sử dụng.  

4. **Luồng hoạt động**  
   - Chạy chương trình → Driver Program khởi tạo `SparkContext`.  
   - `SparkContext` kết nối Cluster Manager, yêu cầu tài nguyên.  
   - Cluster Manager phân bổ tài nguyên cho các Worker Nodes.  
   - Worker Nodes tạo Executors, thực thi các Tasks.  
   - Kết quả Task trả về Driver Program.  
   - Driver tổng hợp kết quả và xuất ra output.  

---

## 🔹 Cấu hình Spark (1 Master + 1 Worker)

Ví dụ: xử lý file `players.csv`  

### 1. `docker_image/spark/conf/spark-defaults.conf`  
- File cấu hình mặc định cho Spark.  
- Sử dụng mount:  
  ```yaml
  ./docker_image/spark/conf/spark-defaults.conf:/opt/bitnami/spark/conf/spark-defaults.conf
  ```
- Ngoài ra, môi trường local và môi trường container trên Docker là hai môi trường khác nhau, nên cần mount dữ liệu từ local vào container để Spark có thể tìm thấy
 ``` yaml
    ./data:/opt/spark
 ```

### 2. `Dockerfile`
File định nghĩa image cho **spark-master**.

### 3. `.env`
File cấu hình môi trường cho Spark Worker

### 4. `note.txt`
Các lệnh thường dùng để thao tác với Spark trong Docker.

### 5. `Spark UI`
Truy cập: [localhost](http://localhost:8081)
 để xem trạng thái cluster và job.

 ## 🔹 Chạy Spark với Docker
### 1. docker ps
- Xem các container đang mở
![docker-ps](docker-ps.png)
### 2. docker exec -it [id] bash && spark-shell
- Truy cập vào Spark master và chạy Spark với Scala
![spark-master](spark-master.png)
### 3. Xử lý dữ liệu với Spark
![spark-df](spark-df.png)