# Git Training Repository

Repository này dùng để thực hành Git workflow cho team/học viên.

---

# Mục tiêu

Sau buổi thực hành mọi người có thể:

- Clone repository
- Tạo branch mới
- Commit code
- Push branch
- Tạo Pull Request
- Resolve conflict cơ bản
- Làm việc nhóm bằng Git

---

# 1. Clone Project

SSH:

```bash
git clone git@github-training:YOUR_USERNAME/git-training.git
```

Hoặc HTTPS:

```bash
git clone https://github.com/YOUR_USERNAME/git-training.git
```

Di chuyển vào project:

```bash
cd git-training
```

---

# 2. Tạo Branch Mới

Format branch:

```text
feature/ten-cua-ban
```

Ví dụ:

```bash
git checkout -b feature/thao
```

---

# 3. Thực Hành Thay Đổi Source

Ví dụ tạo file:

```bash
touch thao.txt
```

Hoặc sửa file có sẵn.

---

# 4. Kiểm Tra Thay Đổi

```bash
git status
```

---

# 5. Add File

```bash
git add .
```

Hoặc:

```bash
git add ten-file
```

---

# 6. Commit Code

Ví dụ:

```bash
git commit -m "feat: add thao practice file"
```

---

# 7. Push Branch

```bash
git push origin feature/thao
```

---

# 8. Tạo Pull Request

Sau khi push:

1. Vào GitHub
2. Chọn Compare & Pull Request
3. Tạo PR vào branch `main`

---

# 9. Update Code Mới Nhất

```bash
git checkout main
git pull origin main
```

---

# 10. Đồng Bộ Branch Cá Nhân

```bash
git checkout feature/thao
git merge main
```

Hoặc:

```bash
git rebase main
```

---

# 11. Xử Lý Conflict

Khi conflict Git sẽ hiện:

```text
<<<<<<< HEAD
Code hiện tại
=======
Code branch khác
>>>>>>> branch-name
```

Sửa lại file mong muốn sau đó:

```bash
git add .
git commit
```

---

# 12. Một Số Lệnh Git Quan Trọng

## Xem branch

```bash
git branch
```

## Xem lịch sử commit

```bash
git log --oneline
```

## Xem remote

```bash
git remote -v
```

## Xem thay đổi

```bash
git diff
```

---

# 13. Quy Tắc Thực Hành

- Không push trực tiếp vào `main`
- Luôn tạo branch riêng
- Commit message rõ ràng
- Pull code mới trước khi merge
- Không force push nếu chưa được yêu cầu

---

# 14. Workflow Cơ Bản

```text
Clone Repo
    ↓
Create Branch
    ↓
Code
    ↓
Commit
    ↓
Push Branch
    ↓
Create Pull Request
    ↓
Review & Merge
```

---

# 15. Bài Tập Gợi Ý

## Bài 1

- Tạo file tên của bạn
- Commit
- Push branch
- Tạo PR

## Bài 2

- Sửa chung một file với người khác
- Resolve conflict

## Bài 3

- Rebase branch mới nhất từ main

---

Happy Coding 🚀