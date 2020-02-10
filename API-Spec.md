Welcome to the books-collection-TH wiki!
## GET /api/v1/scan/978-616-18-2996-4
### Response
```
{
    "id": 1,
    "isbn": "978-616-18-2996-4",
    "name": "ทำไม Netflix ถึงมีแต่คนโตครเก่ง",
    "writer": "แพตตี้ แมคคอร์ด",
    "translator": "วิกันดา จันทร์ทองสุข",
    "publisher": "บริษัทอมรินทร์พริ้นติ้งแอนด์พับลิชซิ่ง จำกัด (มหาชน)",
    "edition_note": "",
    "print_year": "2558",
    "no_of_page": "",
    "updated": "2020-01-28"
}
```

## GET /api/v1/collection/137499732
### Response
```
{
  "shelf": [
    {
      "id": 1,
      "isbn": "978-616-18-2996-4",
      "name": "ทำไม Netflix ถึงมีแต่คนโตครเก่ง",
      "writer": "แพตตี้ แมคคอร์ด",
      "translator": "วิกันดา จันทร์ทองสุข",
      "publisher": "บริษัทอมรินทร์พริ้นติ้งแอนด์พับลิชซิ่ง จำกัด (มหาชน)",
      "edition_note": "",
      "print_year": "2558",
      "score": 4
    }
  ],
  "wishlist": [
    {
      "id": 2,
      "isbn": "978-616-553-903-6",
      "name": "อินเทอร์เน็ตเพื่องานธุรกิจ",
      "writer": "สุนทรีย์ โพธิ์อิ่ม, ไมตรี ฉลาดธรรม",
      "translator": "",
      "publisher": "สำนักพิมพ์ศูนย์ส่งเสริมอาชีวะ",
      "edition_note": "",
      "print_year": "2562",
      "no_of_page": "",
      "updated": "2020-01-28"
    }
  ]
}
```

## POST /api/v1/book/shelf
### Request
```
{
  "user_id": 137499732,
  "book_id": 1,
  "score": 4
}
```
### Response
```
http status 201
```

## POST /api/v1/book/wishlist
### Request
```
{
  "user_id": 137499732,
  "book_id": 1
}
```
### Response
```
http status 201
```