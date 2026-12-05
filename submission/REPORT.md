# Báo cáo công bố orders

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trong `results/quality.json`, Q01 accuracy có 32/4.054 đơn vị lỗi và Q02 consistency có 8/2.000, đều dẫn đến `HOLD`. Q03 completeness có 9/4.252 và Q04 validity có 27/4.252 đơn vị lỗi, đều dẫn đến `QUARANTINE`. Q05 uniqueness có 162/4.090 khóa lỗi và báo `WARN`; nếu nâng action lên `HOLD`, riêng replay đã có thể giữ Gold dù Silver đã khử trùng. Q06 timeliness có 60/4.252 lần nhận ngoài hạn, vẫn đạt ngưỡng 95%; `results/integration.json` ghi cảnh báo đến muộn riêng. Đối soát cả số hàng lẫn tiền theo cutoff, ngày UTC, vùng và tiền tệ giúp phát hiện sai lệch bù trừ giữa các nhóm. Trong `results/gate.json`, O-1042 có 240.000 VND ở Silver và 480.000 VND ở ứng viên cộng lặp, khiến cổng giữ `gold-prev`.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Q01 cách ly lần nhận `orders:0:816` của đơn `O-00141`, seq 2, theo `raw_ref` là `order_events.jsonl#L817` trong `results/quarantine.jsonl`. Dòng nguồn có trạng thái `paid` và số tiền nguyên không âm 261.500 VND nên đáp ứng Q04. Ledger ghi 261.000 VND cho cùng khóa `(O-00141, 2)`, khiến Q01 phát hiện lệch 500 VND. Trong hệ thống thật, cần một sổ thanh toán có nguồn gốc độc lập, chẳng hạn ledger của hệ thống thanh toán đã đối chiếu với giao dịch và gắn khóa phiên bản cho từng đơn.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

`results/ci/results.xml` ghi `BREAKING_REQUIRES_MAJOR` vì bản 1.5.0 xóa cột bắt buộc `status`. Ca 2.0.0 thiếu duyệt trả `MISSING_CONSUMER_APPROVAL`, còn ca có đủ phê duyệt khớp SHA-256 của candidate và fixture đạt trả `MIGRATION_VERIFIED` trong `results/ci/summary.json`. Đề xuất phát hành 1.5.0 với `order_status` là cột tùy chọn, duy trì hai cột trong 30 ngày, rồi phát hành 2.0.0 sau khi `revenue_dashboard`, `cancel_training_set` và `orders_agent` xác nhận đã chuyển đổi và duyệt đúng candidate. RACI theo `contracts/ownership.yaml` giao A cho `orders_owner`, R cho `orders_steward` và `platform_custodian`, C cho `privacy_officer` cùng ba consumer.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong `results/lineage/deck/events.jsonl`, `normalize_orders` có run ID `7924f02e-8cad-5692-bb04-7b3993fccb16` và đọc Bronze phiên bản `delta:14`. Đường tác động đi từ `source.orders/status` → `bronze.order_events/after.status` → `silver.orders/status` → `serving.orders_agent/order_status`. Với độ phủ 2/3 trong `deck/impact.json`, đường từ Bronze đến view đã được xác nhận, còn đường từ nguồn đến view ở mức `POSSIBLE_IMPACT`. Cặp `START` và `COMPLETE` của `ingest_orders` trong `full/events.jsonl` ghi nhận cạnh nguồn → Bronze, nâng độ phủ lên 3/3 và xác nhận tác động từ nguồn.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

Trong `results/audit.jsonl`, `req-01` được `ALLOW_REGION` và trả một hàng NORTH, còn `req-03` yêu cầu SOUTH bằng principal NORTH và bị `REGION_DENIED`; `results/access.json` ghi lần lượt một và không có lượt SQL. Bộ mẫu công khai trong `results/pii.json` có 78 span đúng, 0 dương tính giả và 0 bỏ sót. Nhãn `restricted` cùng projection giới hạn giúp giữ họ tên, điện thoại và số định danh ngoài phản hồi kể cả khi detector không nhận dạng được giá trị cột. Theo Luật 91/2025/QH15 Điều 2 khoản 1 và 11 cùng Nghị định 356/2025/NĐ-CP Điều 3 khoản 1, 7 và 11, cần bảo vệ họ tên, điện thoại, số định danh, email và mã khách hàng khi chúng có thể nhận diện hoặc liên kết tới một người. View áp dụng giới hạn cột, lọc vùng, che email và che span trong ghi chú; email đã che và mã đơn vẫn có khả năng liên kết. Đề xuất giới hạn quarantine ở 30 ngày cho đối soát và phát lại, xóa sớm khi hoàn thành mục đích và ghi nhận ngoại lệ lưu giữ có phê duyệt theo nguyên tắc tại Điều 3 khoản 2–4 và Điều 14 khoản 1, 3 của Luật. [Ghi chú điều khoản](../docs/LEGAL_NOTES.md) · [Toàn văn Luật](https://congbao.cdnchinhphu.vn/CongBaoCP/VanBan/2025/6/45578/57730-1-2025971-97291-2025-qh15.pdf) · [Bản ký Nghị định](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/356-nd.signed.pdf)
