# Smart Parking System for University Campus (IoT-SPMS) — Requirements & Checklist

> File này tổng hợp **toàn bộ yêu cầu** đã được trích xuất từ
> `SE252__ProjectDesc__SmartParking.pdf` và phân chia theo từng
> **Assignment (Submission #1, #2, #3)**.
> Mỗi mục có:
> 1. **Yêu cầu gốc** từ đề bài (group / individual).
> 2. **Trạng thái hiện tại** trong `main.tex`.
> 3. **TODO cho team** — biểu đồ cần bổ sung, phần lý thuyết cần viết thêm.
>
> Mục đích: bạn chỉ cần đọc TODO tương ứng để biết cần bổ sung biểu đồ hay
> lý thuyết nào vào `main.tex` (hoặc gửi bản vẽ vào thư mục `graphics/`).

---

## 0. Thông tin chung dự án

| Thông tin | Giá trị |
|-----------|---------|
| Môn học | Software Engineering — SE 252 |
| Đề tài | Smart Parking System for University Campus (IoT-SPMS) |
| GVHD | Nguyễn Thành Công |
| Số lượng thành viên | 5 (Đạt, Dũng, Đăng, Khôi, Yên) |
| Số use-case cá nhân | 5 (mỗi sinh viên 1 use-case) |
| Hình thức nộp | `.pdf`/`.doc`/`.docx` |
| Tỉ trọng | Quiz 10% — Report 30% — Demo 10% — Final 50% |

### Phân công use-case (đề xuất, chỉnh lại nếu thực tế khác)

| # | Sinh viên | Use-case phụ trách | Sequence/Activity/State |
|---|-----------|----------------------------|--------------------------|
| 1 | Nguyễn Tấn Đạt (2352235) | UC-01 *Check-in/out với ID card* (entry) | SD-01, AD-01, ST-01 |
| 2 | Đặng Quang Dũng (2352205) | UC-01 *Check-in/out với ID card* (exit) | SD-02, AD-01, ST-01 |
| 3 | Bùi Trần Hải Đăng | UC-03 *Issue Temporary Ticket* (visitor entry) | SD-03, AD-02, ST-02 |
| 4 | Trần Phan Đăng Khôi (2352626) | UC-04 *Process Parking Payment* (visitor exit) | SD-04, AD-02, ST-02 |
| 5 | Võ Hoàng Lam Yên (2353365) | UC-05 *Monitor Parking Operations* (MPO) | SD-05, AD-03, ST-03 |

> Use-case chung của hệ thống (UC-02 *Auto-deduct Monthly Fee*) thuộc nhóm.

---

## 1. ASSIGNMENT 1 — Submission #1 (Yêu cầu hệ thống)

### 1.1 Yêu cầu gốc từ đề bài
- **Project details specification (group)** — mô tả ngữ cảnh, stakeholder, mục tiêu, phạm vi.
- **Functional requirements**
  - Use-case diagram cho toàn bộ hệ thống *(group)*.
  - Use-case detail/scenario cho use-case mỗi cá nhân phụ trách *(individual)*.
  - *(Bonus)* Các non-interactive functional requirements khác.
- **Non-functional requirements**
  - General NFR cho toàn hệ thống *(group)* — phải có **metric đánh giá**.

### 1.2 Trạng thái hiện tại trong `main.tex`
| Mục | Trạng thái | Ghi chú |
|-----|-----------|---------|
| Project context, Stakeholders, Expectations, Objectives, Scope | DONE | Section 1 |
| Functional requirements (FR-01 → FR-15, 5 nhóm) | DONE | Section 2.1 |
| Non-functional requirements (NFR-01 → NFR-11, 5 nhóm) + metric | DONE | Section 2.2 |
| **Use-case diagram tổng** (`UseCase.png`) | DONE | Section 2.3 |
| **Use-case overview theo actor** (`Blank diagram.png`) | DONE (mới bổ sung) | Section 2.3 |
| **Sub-system Access Parking** (`Access Parking Use-case.png`) | DONE (mới bổ sung) | Section 2.3 |
| **Sub-system MPO/Admin** (`use-case_diagram_mpo.png`) | DONE (mới bổ sung) | Section 2.3 |
| UC-01 (HCMUT member check-in/out) | DONE | Section 2.4 |
| UC-02 (Auto-deduct Monthly Fee) | DONE | Section 2.4 |
| UC-03 (Issue Temporary Ticket) | DONE | Section 2.4 |
| UC-04 (Process Parking Payment) | DONE | Section 2.4 |
| UC-05 (Monitor Parking Operations) | DONE | Section 2.4 |

### 1.3 TODO cho team — Assignment 1
- [ ] **Bonus — non-interactive functional requirements**: ví dụ: lập lịch
      tự động dọn dữ liệu cảm biến cũ, lập lịch backup DB, gửi cảnh báo email
      cho admin khi tỉ lệ slot trống <10% kéo dài. Bổ sung vào mục
      *Functional requirement* nếu muốn cộng điểm.
- [ ] **Hoàn thiện cá nhân**: mỗi bạn rà lại use-case của mình
      (Brief/Actors/Pre/Post/Main flow/Alternate) để chắc chắn ăn khớp với
      sequence-diagram & activity-diagram bạn vẽ ở Assignment 2.
- [ ] *(Tuỳ chọn)* Vẽ thêm sub-diagram cho **Auto-deduct Monthly Fee**
      (UC-02) cho phần Time/Scheduler ↔ BKPay nếu thấy cần làm rõ.

---

## 2. ASSIGNMENT 2 — Submission #2 (Thiết kế hành vi)

### 2.1 Yêu cầu gốc từ đề bài
- **UI design — Mockup** *(group)*.
- **Sequence diagrams** *(individual — mỗi bạn 1 sequence cho UC mình phụ trách)*.
- **Activity diagrams** *(individual)*.
- **State-chart diagrams** *(bonus)*.

### 2.2 Trạng thái hiện tại trong `main.tex`
| Mục | Trạng thái | Hình đang dùng |
|-----|-----------|---------------|
| Lý thuyết Activity / Sequence / State-chart | DONE (đã viết theory) | — |
| Screen flow của 6 màn hình chính | DONE (mô tả text) | — |
| Mockup UI screens (6 mock-up) | **TODO file** *(compile vẫn pass nhờ fallback)* | xem mục 2.3 |
| AD-01 HCMUT member entry/exit | DONE | `graphics/activity diagram for hcmut_members.png` |
| AD-02 Visitor check-in/out | DONE | `graphics/acitivity diagram for visitors.vpd.png` |
| AD-03 MPO monitoring | DONE | `graphics/activity_diagram_mpo.png` |
| SD-01 HCMUT member entry | DONE | `graphics/sequence_diagram_hcmutmember_entry.png` |
| SD-02 HCMUT member exit | DONE | `graphics/sequence_diagram__hcmut_mem_exit.png` |
| SD-03 Visitor entry | DONE | `graphics/sequence_diagram_entry_visitors.png` |
| SD-04 Visitor exit | DONE | `graphics/sequence diagram for visitor exit.png` |
| SD-05 MPO monitoring | DONE | `graphics/sequence_diagram_mpo.png` |
| ST-01 ID-card session | DONE (bonus) | `graphics/state-chart diagram for accessing parking via ID card.png` |
| ST-02 Temporary ticket | DONE (bonus) | `graphics/state-chart diagram for temporary ticket.png` |
| ST-03 Operator console | DONE (bonus) | `graphics/state_diagram_mpo.png` |

### 2.3 TODO cho team — Assignment 2
**A. UI Mockup — drop file vào `graphics/` (tên chính xác để khỏi sửa LaTeX):**
| # | Filename mục tiêu | Nội dung |
|---|-------------------|----------|
| 1 | `graphics/mockup_kiosk_member.png` | Entry kiosk -- HCMUT member tap thẻ |
| 2 | `graphics/mockup_kiosk_visitor.png` | Entry kiosk -- Visitor lấy vé tạm |
| 3 | `graphics/mockup_exit_visitor.png`  | Exit kiosk  -- Visitor thanh toán |
| 4 | `graphics/mockup_dashboard_mpo.png` | Operator dashboard -- live floor map |
| 5 | `graphics/mockup_admin_pricing.png` | Admin console -- cấu hình pricing |
| 6 | `graphics/mockup_member_app.png`    | Member self-service app -- monthly summary |

> Cách hoạt động: trong `main.tex` đã có macro `\mockupfig{filename}` —
> nếu file tồn tại trong `graphics/` thì dùng file đó, ngược lại fallback
> sang `example-image-a` (không lỗi compile). Bạn chỉ cần copy file PNG
> với đúng 6 tên trên vào `graphics/`, không cần sửa LaTeX.
>
> **Đề xuất công cụ vẽ:** Figma / Balsamiq / draw\.io / Excalidraw.

**B. TODO khác — Assignment 2:**
- [ ] **Đổi tên file biểu đồ** *(không bắt buộc, nhưng nên)* — có vài file
      đang chứa khoảng trắng / typo (`acitivity diagram...`,
      `state-chart diagram for...`). Đổi thành snake_case sẽ giúp pdflatex
      compile ổn định hơn trên Windows.
- [ ] **Đối chiếu sequence ⇄ scenario**: kiểm tra mỗi bước trong sequence diagram
      có khớp với "Main Success Scenario" của use-case tương ứng không
      (rubric ưu tiên *realistic/detailed with desc: 10.0*).
- [ ] **Bonus state-chart**: nếu cá nhân nào muốn cộng thêm 1.0,
      vẽ thêm state-chart cho `Sensor` hoặc `Invoice`.
- [ ] **Phần lý thuyết** đã có sẵn theory ngắn cho mỗi loại biểu đồ. Nếu muốn
      dày hơn, có thể bổ sung:
  - [ ] So sánh activity diagram vs flowchart vs BPMN.
  - [ ] Khái niệm sync/async message, lifeline, activation bar trong sequence.
  - [ ] So sánh Mealy/Moore vs Harel state-chart.

---

## 3. ASSIGNMENT 3 — Submission #3 (Thiết kế kiến trúc & lớp)

### 3.1 Yêu cầu gốc từ đề bài
- **Deployment view**.
- **Development / Implementation view**.
- **Class diagram** + **Method descriptions** cho mọi method trong class diagram.
- **Test case** *(bonus)*.

### 3.2 Trạng thái hiện tại trong `main.tex`
| Mục | Trạng thái | Ghi chú |
|-----|-----------|---------|
| Architecture overview (4+1 view, layered + event-driven µservice) | DONE | Section 4.1 |
| Deployment view (mô tả text 5 tier) | DONE — **thiếu hình** | Hình đang là `example-image` (placeholder) |
| Development view (mô tả monorepo) | DONE — **thiếu hình** | Hình đang là `example-image` |
| Class diagram (entity / boundary / control) | DONE — **thiếu hình** | Hình đang là `example-image` |
| Method description table (9 method tiêu biểu) | DONE | Section 4.5 |
| Test case bonus (TC-01 → TC-10) | DONE | Section 4.6 |

### 3.3 TODO cho team — Assignment 3 (cần làm nhiều nhất)
**A. Hình bắt buộc cần vẽ và gửi vào `graphics/`:**
- [ ] `deployment_view.png` — node diagram (Edge ↔ Gateway ↔ Core cluster ↔ HCMUT_SSO/DATACORE/BKPay ↔ Client tier).
- [ ] `development_view.png` — package/component diagram cho codebase
      (firmware, gateway, services, web-operator, web-admin, mobile-member).
- [ ] `class_diagram.png` — class diagram đầy đủ
      (Entity / Boundary / Control như đã liệt kê trong section 4.4).
- [ ] *(Khuyến khích)* `process_view.png` — process / concurrency view
      (luồng MQTT, hàng đợi billing, batch job).
- [ ] *(Khuyến khích)* `component_diagram.png` — component diagram cho từng micro-service.

**B. Phần lý thuyết / nội dung cần bổ sung trong main.tex:**
- [ ] **Architectural Decision Records (ADR)** — liệt kê 3-5 quyết định lớn:
      ví dụ vì sao chọn micro-service thay vì monolith, vì sao chọn MQTT
      thay vì HTTP, vì sao tách bounded context Billing khỏi Access-control.
- [ ] **Bảng Method description đầy đủ** — bảng hiện tại mới có 9 method tiêu biểu.
      Mỗi thành viên cần thêm method của class mình phụ trách:
  - [ ] `SsoClient.verifyCard(cardId)`
  - [ ] `DataCoreClient.fetchUser(userId)`
  - [ ] `BkPayClient.createPaymentRequest(invoice)`
  - [ ] `Sensor.publish(event)`, `IoTGateway.forward(event)`
  - [ ] `ParkingSession.open()`, `ParkingSession.close()`, `ParkingSession.computeDuration()`
  - [ ] `Invoice.computeTotal(policy)`
  - [ ] `PricingPolicy.rateFor(role, hours)`
  - [ ] `ElectronicSign.render(state)`
  - [ ] `AuditLog.append(event)`
  - [ ] (thêm các method UI cho từng màn)
- [ ] **Sequence-to-class trace** — bảng đối chiếu mỗi bước trong sequence
      diagram (Assignment 2) ↔ method nào trong class diagram.
      Phần này giúp ăn rubric *good architecture with desc: 10.0*.
- [ ] **Test case mở rộng** *(bonus)*:
  - [ ] Test case về reliability: gateway disconnect 5 phút → đồng bộ trở lại.
  - [ ] Test case về security: SQL injection vào endpoint admin.
  - [ ] Test case về scalability: 1000 RPS xem hệ thống còn <2s không.

**C. Lý thuyết có thể viết thêm (nếu muốn rubric 10.0):**
- [ ] Tổng quan **4+1 View Model** của Kruchten — đã có dòng giới thiệu,
      có thể viết thêm 1 đoạn dài hơn về vai trò mỗi view.
- [ ] **Domain-Driven Design (DDD)** — bounded context, aggregate root,
      tại sao mỗi micro-service map 1-1 với 1 bounded context.
- [ ] **Event-driven architecture** — pattern Pub/Sub qua MQTT,
      eventual consistency, idempotency key cho retry.
- [ ] **CAP theorem** áp dụng cho IoT-SPMS — chấp nhận AP ở edge
      (có hộ chiếu offline) và CP ở core (consistency cho billing).

---

## 4. SUBMISSION FINAL — Tổng hợp

### 4.1 Yêu cầu gốc từ đề bài
- Toàn bộ nội dung **#1 + #2 + #3** trong **01 file PDF**.
- **Working demonstration** (chuỗi screen).
- **Tuyên bố sử dụng Generative AI** (tools, scope, level of contribution).

### 4.2 Trạng thái
| Mục | Trạng thái |
|-----|-----------|
| Generative AI Disclosure | DONE — Section 5 |
| Demonstration screens | TODO — chèn ảnh chụp MVP |
| Cover page, TOC | DONE |

### 4.3 TODO trước khi nộp
- [ ] Build MVP (HTML/JS/Python/C# tuỳ chọn — không bắt buộc DB).
- [ ] Quay/chụp **chuỗi screen demo** → bổ sung section *Demonstration*.
- [ ] Cập nhật `\date{...}` trên cover (hiện đang `OCTOBER 16, 2025`).
- [ ] Compile bằng `xelatex` hoặc `pdflatex` (do dùng `[T5]{fontenc}` cho tiếng Việt → khuyến nghị `xelatex` hoặc `lualatex` để tránh lỗi font).
- [ ] In ra PDF, kiểm tra tất cả figure đã hiển thị đúng (không còn `example-image*`).
- [ ] Chạy spell-check tiếng Anh.

---

## 5. Hướng dẫn nhanh — Bổ sung biểu đồ vào `main.tex`

1. Vẽ biểu đồ → xuất PNG/PDF → đặt file vào `graphics/`.
2. Mở `main.tex`, tìm khối `\includegraphics{example-image*}` tương ứng
   (đã đánh dấu *placeholder* bằng comment), thay bằng tên file mới.
   Ví dụ:
   ```latex
   \includegraphics[width=0.95\textwidth]{deployment_view.png}
   ```
3. Compile (khuyến nghị):
   ```powershell
   xelatex main.tex
   xelatex main.tex   # chạy 2 lần để TOC, label cập nhật
   ```
4. Kiểm tra log không có "File not found" cho phần graphics.

---

## 6. Quan hệ FR / NFR ↔ Use-case ↔ Class (truy vết yêu cầu)

| Yêu cầu | UC liên quan | Class chính |
|---------|--------------|-------------|
| FR-01, FR-02 (ID card + cổng) | UC-01 | `AccessController`, `SsoClient`, `Gate` |
| FR-03 (truy cập tạm) | UC-03, UC-04 | `TicketingController`, `TemporaryTicket` |
| FR-04 → FR-09 (IoT + signage) | UC-05 | `OccupancyController`, `Sensor`, `IoTGateway`, `ElectronicSign` |
| FR-10 (sync DATACORE) | UC-05, group | `DataCoreClient`, `User`, `Role` |
| FR-11, FR-12 (tính phí + BKPay) | UC-02 | `BillingController`, `Invoice`, `BkPayClient` |
| FR-13, FR-14 (RBAC + policy) | UC-05, group | `PolicyManager`, `Role` |
| FR-15 (audit) | toàn hệ thống | `AuditController`, `AuditLog` |
| NFR-01, NFR-02 (latency, RPS) | UC-01, UC-03 | (kiểm thử qua TC-10) |
| NFR-04, NFR-05 (fault tolerance, offline) | UC-01, UC-03 | `AccessController.handleOffline` |
| NFR-07, NFR-08 (security) | tất cả | `RBAC` filter, read-only client |
| NFR-09, NFR-10 (integration) | UC-02, group | REST/OAuth2 + MQTT/CoAP |
| NFR-11 (audit log) | UC-05 | `AuditController` |

---

*Cập nhật lần cuối:* `2026-04-29` — sinh tự động kèm chỉnh tay theo file `main.tex`.
