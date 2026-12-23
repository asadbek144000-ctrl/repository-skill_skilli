---
name: github-actions-cicd
description: GitHub Actions workflowlarini tahlil qilish, ishga tushirish, kuzatish, loglarni tekshirish va CI/CD fayllarini yaratish yoki yangilash.
---

# GitHub Actions CI/CD Skill

## Vazifalar

- Workflow va runlarni inventarizatsiya qilish
- Dispatch workflowni tegishli branch/input bilan ishga tushirish
- Run/job holatini kuzatish
- Failed job loglarini xavfsiz tahlil qilish
- Workflow YAMLini yaratish yoki tuzatish
- CI, test, build va deploy amallarini tekshirish

## Bajarilish tartibi

1. Repositoriya va default branchni aniqlang.
2. `gh workflow list --json name,state,path` bilan workflowlarni ro‘yxatlang.
3. Faqat foydalanuvchi so‘ragan vazifani bajaring.
4. Workflow ishga tushirishdan oldin branch va inputlar bilan tasdiqlang.
5. Ishlash holatini `gh run watch` yoki `gh run list` bilan tekshiring.
6. Xato bo‘lsa `gh run view <id> --log-failed` orqali sababni aniqlang.
7. Workflowni o‘zgartirishda minimal permission va pinned actionlardan foydalaning.

## Xavfsizlik qoidalari

- Secretlarni yaratmang, ko‘chirmang yoki loglarga chiqarmang.
- Pull requestdan kelgan kodda maxsus write permission bermang.
- Tashqi action uchun commit SHA pinlang.
- `pull_request_target` bilan noaniq shell yoki dependency ishlatmang.
- Deploy yoki production operatsiyasini foydalanuvchi tasdig‘isiz bajarmang.

## Asosiy buyruqlar

```sh
gh workflow list
gh workflow view <workflow>
gh workflow run <workflow> --ref <branch>
gh run list --workflow <workflow> --limit 20
gh run watch <run-id>
gh run view <run-id> --log-failed
```

## Chiqarish

Foydalanuvchiga workflow/run ID, branch, holat, aniqlangan sabab va keyingi aniq qadamni bering.
