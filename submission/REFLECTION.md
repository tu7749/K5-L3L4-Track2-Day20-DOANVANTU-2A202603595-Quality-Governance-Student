# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Baseline cộng hai lần nhận của O-1042 thành 480.000 VND và `test_replay_keeps_one_row` thất bại trên starter. Pipeline hoàn thiện giữ một lần nhận cho mỗi khóa nguồn sau khi so payload, rồi dùng Silver để đối soát Gold. Cùng phép kiểm sau triển khai đã đạt với 240.000 VND cho O-1042. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector dùng mẫu cho ba loại PII. Tên người hoặc số điện thoại viết bằng chữ trong ghi chú tự do có thể thoát bộ lọc dù toàn bộ span trong bộ mẫu công khai đều được nhận diện đúng. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | OpenAI Codex đọc tài liệu, viết SQL, Python và bước CI, điền nhãn ODCS và soạn hai tệp nộp. Kết quả được kiểm bằng `run.py test`, ca `hold`, `ci-matrix`, `run.py all`, `evaluate.py`, và đối chiếu các tệp bằng chứng với fixture, ledger và audit. |
