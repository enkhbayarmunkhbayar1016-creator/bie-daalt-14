# Part A — Setup

## Сонгосон API: JSONPlaceholder

**URL:** https://jsonplaceholder.typicode.com  
**Төрөл:** Public REST API (auth шаардахгүй)  
**Brief:** Үнэгүй fake REST API — прототип болон тест хийхэд зориулагдсан. CRUD үйлдлийг бүрэн дэмждэг (GET/POST/PUT/PATCH/DELETE).

## Endpoints

| Method | Endpoint | Тайлбар |
|--------|----------|---------|
| GET | /users | Бүх хэрэглэгчдийн жагсаалт |
| GET | /users/1 | ID-р нэг хэрэглэгч авах |
| POST | /users | Шинэ хэрэглэгч үүсгэх |
| PUT | /users/1 | Хэрэглэгчийг бүрэн шинэчлэх |
| PATCH | /users/1 | Хэрэглэгчийг хэсэгчлэн шинэчлэх |
| DELETE | /users/1 | Хэрэглэгч устгах |
| GET | /users/999 | 404 error тест |

## Auth

Auth шаардахгүй — token хэрэггүй.

## Base URL

`https://jsonplaceholder.typicode.com`

## Rate Limit

Хязгаар байхгүй (free tier).
