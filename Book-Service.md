# Book Service API

| Url        | Verb | Request      | Response                      |
|------------|------|--------------|-------------------------------|
| /books     | POST | BookRequest  | 200 OK, book id in header     |
| /books/:id | PUT  | BookRequest  | 204 OK                        |
| /books/:id | GET  | N/A          | 200 OK, BookResponse in body  |
| /books/:id | DELETE | N/A        | 204 OK                        |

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