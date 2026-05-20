# Бие даалт 14 — API Testing with Postman & Newman

## Хувилбар 1: Public API (JSONPlaceholder)

## Clone хийж ажиллуулах заавар

```bash
git clone https://github.com/<username>/bie-daalt-14.git
cd bie-daalt-14

# Newman суулгах
npm install -g newman newman-reporter-htmlextra

# Тест ажиллуулах
newman run postman/collection.json \
  -e postman/env.dev.json \
  --reporters cli,htmlextra \
  --reporter-htmlextra-export reports/api.html
```

## Repository бүтэц

```
bie-daalt-14/
├── .github/
│   └── workflows/
│       └── api-tests.yml       # GitHub Actions CI
├── partA/
│   ├── SETUP.md                # API сонголт, brief, base URL
│   └── screenshot.png          # Эхний амжилттай request-ийн зураг
├── postman/
│   ├── collection.json         # 8+ request (folder-р бүлэглэсэн)
│   ├── env.dev.json            # Dev environment
│   └── env.ci.json             # CI environment (Secrets placeholder)
├── reports/
│   └── api.html                # Newman HTML тайлан
├── REFLECTION.md               # 5 асуултын хариулт
└── README.md                   # Энэ файл
```

## API тухай

- **API:** JSONPlaceholder (https://jsonplaceholder.typicode.com)
- **Auth:** Шаардахгүй
- **Requests:** 8 (GET list, GET by id, POST, PUT, PATCH, DELETE, 2x error)
- **Tests:** 15+ assertion, 5+ төрлийн шалгалт

## CI/CD

GitHub Actions дээр push бүрт автоматаар Newman ажиллана. HTML report artifact болж upload хийгдэнэ.
