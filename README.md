https://drive.google.com/file/d/1K8_A6Jh3gMqwRnaQJ2O2IoQeV9Zt1l-V/view?usp=drivesdk
# BỘ CÂU HỎI PHỎNG VẤN ANDROID (CLEAN ARCHITECTURE, COMPOSE, COROUTINES)

## PHẦN 1: KIẾN TRÚC & DI (Architecture & Dependency Injection)

**1. Khuyết điểm của MVC là gì? Tại sao nên dùng MVVM?**
* **Đáp án:** MVC hay tạo ra "God Activity" ôm đồm quá nhiều logic. Khi xoay màn hình, Activity chết -> dễ bị crash (NullPointer) nếu đang gọi mạng. MVVM tách logic ra `ViewModel` sống độc lập với vòng đời Activity, giúp xoay màn hình không bị mất data và không bị crash.

**2. Bẫy Memory Leak nguy hiểm nhất trong ViewModel là gì?**
* **Đáp án:** Truyền `Activity Context` vào ViewModel. ViewModel sống lâu hơn Activity, nên khi Activity bị hủy, ViewModel vẫn "giữ" nó lại khiến hệ thống không thể giải phóng RAM. Nêu cần, chỉ được dùng `ApplicationContext`.

**3. Tại sao phải dùng Repository Pattern trong Clean Architecture?**
* **Đáp án:** Để tách biệt nguồn dữ liệu (API hay Room DB) khỏi ViewModel. Giúp dễ dàng bảo trì (khi đổi API) và có thể làm giả (Mock) data để viết Unit Test cho ViewModel mà không cần cắm mạng.

**4. Khác biệt cốt lõi giữa MVVM và MVI là gì?**
* **Đáp án:** MVVM có thể có nhiều StateFlow rải rác. MVI dùng **Luồng dữ liệu đơn hướng (Unidirectional Data Flow)**, gom tất cả UI vào 1 cục `ViewState` duy nhất và nhận các `Intent` (hành động của user) để xử lý. MVI dễ dự đoán lỗi hơn nhưng code dài dòng hơn (Boilerplate).

**5. Hilt sinh ra để giải quyết vấn đề gì của Dagger?**
* **Đáp án:** Dagger quá khó setup, phải tự viết Component và tự tiêm vào vòng đời rườm rà. Hilt là một "lớp vỏ" bọc ngoài Dagger, tự động hóa mọi thứ chỉ bằng các annotation (như `@AndroidEntryPoint`, `@HiltViewModel`).

---

## PHẦN 2: BẤT ĐỒNG BỘ (Coroutines & Flow)

**6. Flow (Cold) khác gì StateFlow (Hot)?**
* **Đáp án:** * **Flow (Lạnh - Máy pha cafe):** Chỉ chạy khi có lệnh `collect`. Ai gọi thì chạy lại từ đầu (Rất tốn tài nguyên nếu gọi mạng). Không nhớ giá trị cũ.
    * **StateFlow (Nóng - Bảng tỷ số):** Luôn giữ 1 giá trị mới nhất, bắt buộc có giá trị ban đầu. Ai vào xem (`collect`) đều thấy ngay data mới nhất, không gọi lại API từ đầu.

**7. Khi nào dùng StateFlow, khi nào dùng SharedFlow?**
* **Đáp án:** * **StateFlow:** Chứa dữ liệu UI (Danh sách, trạng thái loading).
    * **SharedFlow:** Bắn sự kiện 1 lần (Toast, chuyển màn hình). Không lưu giá trị cũ, tránh lỗi xoay màn hình bị hiện Toast 2 lần.

**8. Hàm `withContext` hoạt động như thế nào?**
* **Đáp án:** Là một "bộ đàm" giúp chuyển đổi luồng (Ví dụ từ `Main` sang `IO` để gọi API) mà không làm chặn UI (Non-blocking), không cần dùng callback. Chạy xong nó tự trả kết quả về đúng luồng ban đầu.

**9. Cách tối ưu tính năng Tìm kiếm (Search) bằng Flow?**
* **Đáp án:** Dùng toán tử `debounce(300ms)` để chờ user gõ xong mới gọi API (chống spam server). Dùng `flatMapLatest` để hủy request cũ, chỉ lấy request mới nhất (chống lỗi Race Condition do mạng lag).

---

## PHẦN 3: JETPACK COMPOSE & UI

**10. Hứng StateFlow trong Compose sao cho tối ưu pin nhất?**
* **Đáp án:** Dùng hàm `collectAsStateWithLifecycle()`. Nó tự động ngừng thu thập data khi app rơi vào Background (ẩn xuống) và tiếp tục khi app mở lên, không cần tự check vòng đời.

**11. Truyền một Object phức tạp (như Pet Data) qua Navigation Compose thế nào?**
* **Đáp án:** Tuyệt đối không truyền cả Object. Chỉ truyền `pet_id` (String/Int). Màn hình đích sẽ lấy `pet_id` đó gọi ViewModel -> Repository để query data từ Room/API.

**12. (Câu hỏi mới) Làm sao để tối ưu hiệu năng (tránh Recomposition thừa) trong Compose?**
* **Đáp án:** * Dùng hàm `remember` để lưu lại các phép tính nặng.
    * Với danh sách `LazyColumn`, luôn cung cấp `key` cho từng item để Compose biết chính xác item nào thay đổi mà cập nhật cục bộ.
    * Dùng các List bất biến (`ImmutableList`) thay vì List thường để Compose hiểu là cấu trúc dữ liệu không bị thay đổi ngầm.

---

## PHẦN 4: LOCAL STORAGE & HARDWARE (Android Core)

**13. SharedPreferences: Phân biệt `apply()` và `commit()`?**
* **Đáp án:** `apply()` lưu bất đồng bộ (chạy ngầm), không chặn UI. `commit()` lưu đồng bộ (bắt hệ thống chờ lưu xong xuống ổ cứng mới chạy tiếp). Luôn dùng `apply()` để tránh giật lag, trừ khi có logic cực kỳ khắt khe bắt buộc phải đợi.

**14. Làm sao để giữ kết nối BLE khi app xuống Background (Android 14+)?**
* **Đáp án:** Bắt buộc dùng **Foreground Service** đi kèm 1 Notification hiển thị liên tục. Với Android 14+, phải khai báo rõ `foregroundServiceType="connectedDevice"` trong file Manifest.

---

## PHẦN 5: DEBUGGING & LỖI HỆ THỐNG

**15. Bắt thông báo FCM khi app đang bị "Killed" (Vuốt tắt hoàn toàn)?**
* **Đáp án:** Lúc này hàm `onMessageReceived` không chạy. Hệ điều hành tự hiện thông báo. Khi user bấm vào, data sẽ được nhét vào `Intent` mở `MainActivity`. Ta phải vào hàm `onCreate` để lấy `intent.extras` ra.

# Bộ Câu Hỏi Phỏng Vấn Android Mid/Senior: Coroutines & Flow (Thực Chiến Hệ Thống)

Tài liệu này tập trung vào các bài toán thực tế khi làm việc với Flow: Áp lực dữ liệu (Backpressure), Tích hợp code cũ (Legacy API), và Tối ưu luồng (Thread Optimization).

## Câu 1: Xử lý Backpressure (Emitter phát quá nhanh so với Collector)
**Tình huống:** Flow cập nhật tốc độ mạng 100 lần/giây, nhưng UI mất 0.5 giây để vẽ lại biểu đồ.
**Bản chất & Giải pháp:**
* **`buffer()`:** Xếp hàng toàn bộ data. Dùng khi không được phép mất dữ liệu (như ghi Log, giao dịch). Rủi ro tràn RAM nếu buffer đầy.
* **`collectLatest()`:** Hủy (Cancel) block xử lý hiện tại nếu có data mới. Thích hợp cho Network Request (như Search), nhưng **KHÔNG** hợp để vẽ UI vì việc vẽ có thể bị hủy liên tục dẫn đến màn hình trống.
* **`conflate()` (Tối ưu cho UI State):** Bỏ qua các giá trị trung gian. Trong lúc UI đang mất 0.5s để vẽ, các data lao tới sẽ bị drop. Khi vẽ xong, nó lấy giá trị **mới nhất** để vẽ frame tiếp theo. Đảm bảo UI luôn mượt và hiển thị thông tin cập nhật nhất.

## Câu 2: Tích hợp Callback cũ vào kiến trúc Flow (Legacy Integration)
**Tình huống:** Thư viện Native (C/Go) hoặc thư viện cũ chỉ hỗ trợ Callback (`onConnected`, `onDisconnected`), làm sao bọc thành Flow an toàn?
**Giải pháp ghi điểm:**
Sử dụng **`callbackFlow { }`** kết hợp với `awaitClose { }`.
* `callbackFlow` cho phép tạo cầu nối giữa thế giới dựa trên Callback và thế giới Coroutine. Dùng `trySend(data)` để đẩy data từ Callback vào Flow.
* **Điểm Senior:** Bắt buộc phải dùng khối **`awaitClose { unregisterListener() }`** ở cuối. Khi ViewModel bị hủy (hoặc collector ngưng thu thập), `awaitClose` sẽ tự động chạy để gỡ bỏ listener, triệt tiêu hoàn toàn rủi ro rò rỉ bộ nhớ (Memory Leak).

## Câu 3: Gộp nhiều luồng dữ liệu (Combining Flows cho UI)
**Tình huống:** Giao diện cần cập nhật mỗi khi có thay đổi từ `userFlow` (Tài khoản) HOẶC `serverFlow` (Danh sách máy chủ).
**Giải pháp ghi điểm:**
Sử dụng toán tử **`combine`**. 
* **Tại sao không dùng `zip`?** `zip` bắt buộc phải ghép theo cặp 1-1. Nếu User nâng cấp VIP mà danh sách Server chưa có bản cập nhật mới, `zip` sẽ đứng im chờ, dẫn đến mất data.
* **Bản chất `combine`:** Lưu giữ giá trị mới nhất của mọi luồng. Chỉ cần 1 luồng phát data mới, nó sẽ lấy data đó ghép ngay với giá trị mới nhất của luồng kia để đẩy ra UI.

## Câu 4: Exception Transparency (Sự minh bạch ngoại lệ trong Flow)
**Tình huống:** Bắt lỗi `NullPointerException` xảy ra trong quá trình Parse Data để update UI.
**Bản chất (Cạm bẫy):** Toán tử `.catch { }` **CHỈ** bắt được lỗi từ phía trên nó (Upstream). Nếu bạn đặt logic parse data vào bên trong khối `.collect { ... }` (nằm dưới `catch`), lỗi sẽ văng ra làm crash app và `catch` bị "mù".
**Giải pháp ghi điểm:**
Tuyệt đối không viết logic phức tạp trong `collect`. Hãy đẩy logic đó lên toán tử **`onEach { ... }`**, sau đó mới gọi **`.catch { ... }`**, và cuối cùng là `.collect()` rỗng. Khi đó, `catch` sẽ "tóm" được toàn bộ lỗi từ API cho tới logic UI.

## Câu 5: Tối ưu UI với `Dispatchers.Main` vs `Dispatchers.Main.immediate`
**Tình huống:** Giải thích lý do Google luôn dùng `Main.immediate` trong `viewModelScope` và Jetpack Compose.
**Bản chất:**
* `Dispatchers.Main`: Luôn luôn đẩy khối code xuống cuối hàng đợi Message Queue (`Handler.post()`) dù bạn đang đứng ở Main Thread. Gây trễ ít nhất 1 frame hình.
* `Dispatchers.Main.immediate`: Kiểm tra luồng hiện tại. Nếu đã ở Main Thread, nó bỏ qua việc xếp hàng và **chạy đồng bộ (synchronously) ngay lập tức**. Điều này giúp UI cập nhật tức thời, ngăn chặn hiện tượng nhấp nháy (flicker) trên màn hình.

**16. (Câu hỏi mới) ANR là gì? Bạn xử lý ANR như thế nào?**
* **Đáp án:** ANR (App Not Responding) xảy ra khi luồng chính (Main Thread) bị chặn quá 5 giây. 
    * **Cách Debug:** Đọc log trên Firebase Crashlytics hoặc xuất file `traces.txt` từ thiết bị để xem đoạn code nào đang "chiếm" Main Thread. 
    * **Cách Fix:** Đẩy các tác vụ nặng (đọc DB, tính toán, xử lý ảnh) sang luồng nền bằng Coroutines `withContext(Dispatchers.IO)` hoặc `Dispatchers.Default`.
