# REFLECTION.md — Бие даалт 14

## 1. Аль assertion (тест) хамгийн их үнэ цэнэтэй санагдсан вэ? Яагаад?

**Schema validation** тест хамгийн үнэ цэнэтэй гэж санагдсан. Зөвхөн статус кодыг шалгах нь хангалтгүй — response-ийн бүтэц зөв эсэх, шаардлагатай талбарууд (`id`, `email`, `name`) байгаа эсэх, өгөгдлийн төрөл (`id` нь number, `email` нь string) зөв эсэхийг шалгах нь API-ийн бодит ажиллагааг баталгаажуулдаг. `pm.expect(d.email).to.match(/@/)` гэх мэт business rule шалгалт нь зөвхөн талбар байгааг биш, утгын зөрчил байхгүй гэдгийг баталгаажуулдаг.

## 2. Negative test 1+ жишээгээ дэлгэрэнгүй тайлбарла — яг ямар алдааг олох вэ?

`GET /users/999999` endpoint-д хийсэн negative test нь **404 Not Found** статус буцаадаг эсэхийг шалгана. Энэ тест нь:
- API нь байхгүй resource-д 200 биш 404 буцаадаг эсэх
- Response body нь хоосон эсвэл алдааны объект байдаг эсэх
- "Хэзээ ч алдаагүй" мэт боловч ирэх өдрийн deploy-д тэр 999999 ID-тэй өгөгдөл нэмэгдвэл анхааруулах

Нэмэлтэд `/invalidendpoint` шалгах нь API router буруу configured үед эсвэл wildcard route асуудал илрүүлдэг.

## 3. Postman дотор амжилттай ажиллаж байсан тест Newman-д орвол fail болсон уу? Яагаад?

JSONPlaceholder бол тогтвортой public API тул тийм асуудал гараагүй. Гэхдээ боломжит шалтгаанууд:
- **Environment variable**: Postman-д `baseUrl` нь хувийн environment-д байвал Newman-д `-e env.json` дамжуулахгүй бол `undefined` болно
- **Rate limit**: Newman дараалан олон request явуулахад зарим API хязгаарладаг
- **SSL/TLS**: CI орчин дахь certificate шалгалт

## 4. Token эсвэл secret-ыг хэрхэн зохицуулсан вэ?

JSONPlaceholder auth шаардахгүй тул token байхгүй. Гэхдээ token шаардах API-д:
- `env.dev.json`-д `"REPLACE_THIS"` placeholder ашиглаж, README-д тайлбарлана
- GitHub Secrets-т `API_TOKEN` нэртэй нууц хадгалж, workflow-д `${{ secrets.API_TOKEN }}` хэлбэрээр оруулна
- `env.ci.json`-д хэзээ ч real token бичихгүй — CI орчинд GitHub Secrets-аас тарааж өгнө

## 5. API өөрчлөгдвөл collection-ийн аль хэсэг ХАМГИЙН ИХ эвдрэх вэ? Үүнийг тестийн "эмзэг газар" гэж нэрлэдэг — яаж буурулах вэ?

**Хамгийн эмзэг хэсэг:** Schema validation тестүүд — `pm.expect(d).to.have.property("email")` гэх мэт тестүүд. JSONPlaceholder-ийн response бүтэц өөрчлөгдвөл (жишээ нь `email` → `emailAddress`) олон тест нэг дор эвдэрнэ.

**Буурулах арга:**
- **JSON Schema validator** ашиглах (`tv4` эсвэл `ajv`) — нэг schema-д бүх талбарыг тодорхойлж, нэг газраас удирдах
- `pm.environment.set` ашиглан dynamic value-уудыг хадгалж chain хийх
- Schema-г тусдаа `pre-request script`-т тодорхойлж, бүх тест ашиглах
- Тестийн тоог хэт их болгохоос зайлсхийж, эрэмбэлэлт хийх (critical → smoke → regression)
