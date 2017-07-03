# Book Service API

| Url        | Verb | Request      | Response                      |
|------------|------|--------------|-------------------------------|
| /books     | POST | [BookRequest](https://github.com/YumboRumbo/book-reviews/wiki/Book-Service#book-request)  | 200 OK, book id in header     |
| /books/:id | PUT  | [BookRequest](https://github.com/YumboRumbo/book-reviews/wiki/Book-Service#book-request)  | 204 OK                        |
| /books/:id | GET  | N/A          | 200 OK, [BookResponse](https://github.com/YumboRumbo/book-reviews/wiki/Book-Service#book-response) in body  |
| /books/:id | DELETE | N/A        | 204 OK                        |

# Headers

`Content-Type: application/json`

# Book Request

| Field | Type | Required |
|--------|--------|------|
| author | string | Yes |
| title | string | Yes |
| ISBN | string | Yes |
| publisher | string | No |
| publishDate | date | No |

```json
{
  "author": "Sang Yum",
  "title": "Motorcycles Guide",
  "ISBN": "979-0-900908-68-1",
  "publisher": "Penguin Books",
  "publishDate": "Mon Jul  3 12:56:15 PDT 2017"
}
```

# Book Response

| Field | Type |
|--------|--------|
| author | string |
| title | string |
| ISBN | string |
| publisher | string |
| publishDate | date |

```json
{
  "author": "Sang Yum",
  "title": "Motorcycles Guide",
  "ISBN": "979-0-900908-68-1",
  "publisher": "Penguin Books",
  "publishDate": "Mon Jul  3 12:56:15 PDT 2017"
}
```