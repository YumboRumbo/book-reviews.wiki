Book Service API

| Url        | Verb | Request      | Response                      |
|------------|------|--------------|-------------------------------|
| /books     | POST | BookRequest  | 200 OK, book id in header     |
| /books/:id | PUT  | BookRequest  | 204 OK                        |
| /books/:id | GET  | N/A          | 200 OK, BookResponse in body  |
| /books/:id | DELETE | N/A        | 204 OK                        |