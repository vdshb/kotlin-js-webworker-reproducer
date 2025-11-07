## Steps to reproduce

### Check WorkerApi works correctly:
1) Run:
```bash
./gradlew jsBrowserDevelopmentRun
```

2) In browser console check that "WORKER RESPONSE" and "====== WORKER IS LOADED ======" messages are in console output.

### Check WorkerApi is not working in test environment:

1) Run:
```bash
./gradlew jsBrowserTest
```
2) In test output check that "WORKER RESPONSE" and "====== WORKER IS LOADED ======" are not in the output.
