# Отчет по ДЗ 5

Я нарешал на 6

## 4. Готовый инструмент на localhost

- `initialize`:
``` 
curl -d '{"jsonrpc": "2.0", "id": 1, "method": "initialize", "params": {"protocolVersion": "2025-11-25", "capabilities": {}, "clientInfo": {"name": "Client", "version": "1.0.0"}}}' -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -i http://127.0.0.1:8000/mcp 
```
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:33:27 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}% 
```
- `notifications/initialized`: 
```
curl -d '{"jsonrpc": "2.0", "method": "notifications/initialized"}' -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -i http://127.0.0.1:8000/mcp
```
```
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 18:44:17 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`:
```
curl -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": {}}' -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -i http://127.0.0.1:8000/mcp 
```
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:48:10 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":1,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```
- `tools/call`: 
```
curl -d '{"jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": {"name": "user", "arguments": {}}}' -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -i http://127.0.0.1:8000/mcp 
```
```
date: Sun, 20 Dec 2026 19:02:33 GMT
server: uvicorn
content-type: application/json
content-length: 106

{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Unknown tool: user","type":"text"}],"isError":true}
```
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: в `inputSchema` параметр "properties"

## 6. Поиск аудитории на localhost

- Вывод тестов:
```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```
- Список инструментов после регистрации поиска:
```
{"jsonrpc":"2.0","id":1,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}
```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:
```
curl -d '{"jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": {"name": "lookup_club_room", "arguments": {"club_id": "orbit"}}}' -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -i http://127.0.0.1:8000/mcp
```
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 20:49:51 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
```
curl -d '{"jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": {"name": "lookup_club_room", "arguments": {"club_id": "ORBIT"}}}' -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" -i http://127.0.0.1:8000/mcp
```
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 20:51:09 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```
