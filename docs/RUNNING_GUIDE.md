# Running Guide

Run each exercise independently from the repository root:

```bash
node Q1_EventEmitter.js
node Q2_FileHandling.js
node Q3_HTTPServer.js
node Q4_TodoRoutes.js
node Q5_Bakery.js
```

## Notes

- **Q2 (`Q2_FileHandling.js`)** reads/writes `attendance.txt` in the working directory. Always run it from the repository root so paths resolve properly.
- **Q3 & Q4** start local servers — stop each server with `Ctrl+C` before starting another on the same port.
- Use `curl` or VS Code REST Client to test endpoints exposed by `Q4_TodoRoutes.js`.
