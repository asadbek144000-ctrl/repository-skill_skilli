---
name: github-actions-cicd
description: GitHub Actions workflowlarini tahlil qilish, ishga tushirish, kuzatish, loglarni tekshirish va CI/CD fayllarini yangilash uchun skill.
---

# GitHub Actions CI/CD

## Maqsad

GitHub Actions workflowlarini xavfsiz boshqarish:

1. Workflowerni aniqlash.
2. Kerakli run/workflow/jobni tanlash.
3. Ishga tushirishdan oldin branch va inputlarni tasdiqlash.
4. Natijani kuzatish.
5. Muvaffaqiyatsiz job loglarini tahlil qilish.
6. Aniq tuzatish yoki workflow patchini taklif qilish.

## Ish rejasi

### 1. Holatni aniqlash

- `gh repo view --json name,defaultBranchRef` bilan repositoriyani tekshir.
- `gh workflow list` bilan mavjud workflowlarni top.
- `gh run list --workflow <workflow> --limit 20` bilan oxirgi runlarni ko‘r.

### 2. Ishga tushirish

Avval workflow_dispatch ekanini tekshir:

```sh
gh workflow view <workflow>
```

So‘ng runni ishga tushir:

```sh
gh workflow run <workflow> --ref <branch> -f <key>=<value>
```

Run ID yaratilgach:

```sh
gh run list --workflow <workflow> --limit 5
gh run watch <run-id>
```

### 3. Log va xato tahlili

```sh
gh run view <run-id> --log-failed
```

Bitta jobni ko‘rish:

```sh
gh run view <run-id> --job <job-id> --log
```

Mantiqiy tahlil:

- Failed stepni aniqlang.
- `exit code`, dependency, permission va secret xatolarini ajratib ko‘rsating.
- Sekret yoki token qiymatini hech qachon chop etmang.
- Dastlabki sababni, tasdiqlovchi dalilni va minimal tuzatishni yozing.

### 4. Workflowni o‘zgartirish

Workflow `.github/workflows/*.yml` formatida bo‘lishi kerak.

Yangi action qo‘shishda:

- Official actionlardan foydalaning.
- Uchunchi tomon actionlarini commit SHA bilan pinlang.
- Minimal `permissions` ishlating.
- Secretlar uchun `${{ secrets.NAME }}` sintaksisidan foydalaning.
- Pull requestdan fork qilingan repoda write permission bermang.
- `timeout-minutes` qo‘shing.

## Xatolarni topish

1. YAML sintaksisi.
2. Branch/path filterlari.
3. Trigger va `workflow_dispatch` inputlari.
4. Environment va secret mavjudligi.
5. Runner OS va shell farqlari.
6. Dependency o‘rnatish va build cache.
7. Test, lint yoki deploy shartlari.
8. Permission/RBAC/Runners.

## Natija formati

- **Holat:** ishladi / ishlamadi / kutmoqda
- **Run:** workflow va run ID
- **Branch:** nisbiy branch
- **Sabab:** failed bo‘lsa birlamchi sabab
- **Keyingi qadam:** aniq amal
