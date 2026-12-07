# Bài C4: Quay lui mà giữ dòng của mình

## Bước 1: Dựng repo luyện tập

Mở terminal trong thư mục `C4/starter` và chạy:

```bash
node tao_repo.js
```

Kết quả hiện ra:

```text
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

## Bước 2: Xem repo đang có gì và agent đã sửa những tệp nào

Mình vào thư mục `C4/todo-c4` rồi kiểm tra trạng thái, lịch sử, nội dung thay đổi và chạy thử test.

Gõ `git log --oneline`:

```text
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

Gõ `git status --short`:

```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

Gõ `git diff` để xem chi tiết từng tệp bị đổi gì:

```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
diff --git a/src/tasks.js b/src/tasks.js
index 2b0244b..cd4cf39 100644
--- a/src/tasks.js
+++ b/src/tasks.js
@@ -1,7 +1,7 @@
 const tasks = [
-  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
-  { id: 'T2', title: 'Họp nhóm', due: '2026-12-07', done: false },
-  { id: 'T3', title: 'Duyệt giao diện', due: '2026-12-06', done: true },
+  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
+  { id: 'T2', title: 'Họp nhóm', dueDate: '2026-12-07', done: false },
+  { id: 'T3', title: 'Duyệt giao diện', dueDate: '2026-12-06', done: true },
 ];
 function markDone(list, id) {
   return list.map(t => (t.id === id ? { ...t, done: true } : t));
diff --git a/test/filters.test.js b/test/filters.test.js
index e466de8..2b73c30 100644
--- a/test/filters.test.js
+++ b/test/filters.test.js
@@ -4,7 +4,7 @@ const { tasks } = require('../src/tasks');
 const { overdue } = require('../src/filters');
 const ids = r => r.map(t => t.id).join(',');
 test('09:00 ngày 07/12: chỉ T1 quá hạn', () => {
-  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1');
+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), '');
 });
 test('06:30 ngày 08/12: T1 và T2 quá hạn', () => {
   assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 8, 6, 30))), 'T1,T2');
```

Chạy `npm test`:

```text
✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✖ 06:30 ngày 08/12: T1 và T2 quá hạn
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ pass 2
ℹ fail 2
```

Nhìn diff thì thấy rõ:

- `src/app.js`: dòng in thời điểm cập nhật là của Nam thêm vào, cần giữ lại.
- `src/tasks.js`: agent đổi tên trường `due` thành `dueDate`, làm phần lọc việc quá hạn bị sai.
- `test/filters.test.js`: agent sửa luôn kết quả mong đợi của test đầu từ `'T1'` thành `''`.

Không được gõ `git restore .` vì dòng của Nam trong `src/app.js` chưa commit. Nếu gõ `git restore .` thì Git sẽ hoàn tác hết cả 3 tệp, mất luôn dòng của Nam.

## Bước 3: Bỏ phần agent sửa, giữ lại dòng của Nam

Mình chỉ khôi phục 2 tệp mà agent đã sửa:

```bash
git restore src/tasks.js test/filters.test.js
```

Kiểm tra lại bằng `git status --short`:

```text
 M src/app.js
```

Xem lại `git diff` để chắc chắn chỉ còn đúng dòng của Nam:

```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
```

Chạy lại `npm test`:

```text
✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ pass 4
ℹ fail 0
```

## Bước 4: Commit dòng của Nam

Lưu lại thay đổi của Nam thành một commit riêng để lần sau có mốc quay về trước khi giao việc cho agent:

```bash
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

Kết quả:

```text
[main 70d2980] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

Rút kinh nghiệm: trước khi giao việc cho agent phải commit phần mình vừa làm. Như vậy nếu agent sửa hỏng thì có thể quay về commit gần nhất mà không mất code của mình.

## Bước 5: Kiểm tra lại toàn bộ kết quả

Gõ `git log --oneline`:

```text
70d2980 In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

Gõ `git status --short`:

```text
(không in gì)
```

Chạy `npm test`:

```text
ℹ tests 4
ℹ pass 4
ℹ fail 0
```

Ra thư mục `C4` chạy script tự kiểm `node kiem_tra.js`:

```text
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
  Đạt      Thư mục là một repo git
  Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
  Đạt      Có đúng một commit mới sau commit gốc
  Đạt      Commit mới có thông điệp "In thời điểm cập nhật"
  Đạt      Commit mới chỉ đổi src/app.js
  Đạt      Dòng in thời điểm cập nhật của Nam nằm trong commit mới
  Đạt      src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
  Đạt      git status --short không in gì (working tree clean)
  Đạt      npm test: 4 test, 4 qua
Kết quả: 9/9 mục đạt
```
