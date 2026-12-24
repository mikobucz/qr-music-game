# Hitster PL — Player

Prosty odtwarzacz fragmentów YouTube bez spoilerów pod własne karty QR (GitHub Pages).

## Format linku

```text
https://<twoj-nick>.github.io/<nazwa-repo>/?v=<videoId>&s=<startSek>&e=<koniecSek>&id=<nrKarty>
```

Przykład:
`?v=CANx5RcdPdo&s=90&e=120&id=5`

- `v` — ID filmu na YouTube (wymagane)
- `s` — sekunda startu (domyślnie `0`)
- `e` — sekunda końca (domyślnie `s + 30`)
- `id` — opcjonalny numer karty wyświetlany na badge'u (np. `KARTA #05`)

## GitHub Pages

1. Utwórz nowe **publiczne** repo na GitHubie (np. `hitster-pl-player`).
2. Wypchnij to repo:
   ```bash
   git remote add origin https://github.com/<twoj-nick>/<nazwa-repo>.git
   git push -u origin main
   ```
3. Na GitHubie wejdź w **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.
4. Po ok. minucie strona będzie dostępna pod `https://<twoj-nick>.github.io/<nazwa-repo>/`.
