
# Bun Crash Test 0

Steps to reproduce:

1. Clone the repository (maybe Windows only?).
2. Run `bun index.html`.
3. Open the browser and navigate to `http://localhost:3000`.
4. Edit main.css several times, just re-saving is sufficient.
5. Observe that the server crashes with an error similar to:
   ```
    Bun v1.2.19 (aad3abea) Windows x64
    Windows v.win11_dt
    CPU: sse42 avx avx2
    Args: "C:\Users\brend\.bun\bin\bun.exe" "index.html"
    Features: Bun.stdin(2) http_server jsc dev_server 
    Elapsed: 4704ms | User: 15ms | Sys: 62ms
    RSS: 0.22GB | Peak: 0.22GB | Commit: 0.31GB | Faults: 54071 | Machine: 33.78GB

    panic(main thread): index out of bounds: index 1, len 1
    oh no: Bun has crashed. This indicates a bug in Bun, not your code.
   ```

The referenced font file seems to be the culprit; removing the src line prevents the crash.