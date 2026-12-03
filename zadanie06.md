ZADANIE1

PS C:\Users\jakub\Desktop\wm_lab\breach_checker> docker compose exec backend pytest
\====================== test session starts =======================
platform linux -- Python 3.12.15, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 7 items                                                

tests/test_check.py .......                                [100%]

======================= 7 passed in 0.11s ========================
PS C:\Users\jakub\Desktop\wm_lab\breach_checker> 

ZADANIE2

PS C:\Users\jakub\Desktop\wm_lab\breach_checker> docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' breach-checker-backend-1

error: no such object: breach-checker-backend-1

PS C:\Users\jakub\Desktop\wm_lab\breach_checker> docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' breach_checker-backend-1
exited 1

ZADANIE 3

PS C:\Users\jakub\Desktop\wm_lab\breach_checker> curl.exe http://localhost:8080/nginx.conf
server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}
PS C:\Users\jakub\Desktop\wm_lab\breach_checker> 
PS C:\Users\jakub\Desktop\wm_lab\breach_checker> docker compose up -d
[+] up 3/3
 ✔ Container breach_checker-db-1       Healthy                0.5s
 ✔ Container breach_checker-backend-1  Healthy                0.5s
 ✔ Container breach_checker-frontend-1 Started                0.6s
PS C:\Users\jakub\Desktop\wm_lab\breach_checker> curl.exe -I http://localhost:8080/nginx.conf
HTTP/1.1 404 Not Found
Server: nginx/1.31.8
Date: Thu, 03 Dec 2026 13:33:01 GMT
Content-Type: text/html
Content-Length: 153
Connection: keep-alive

PS C:\Users\jakub\Desktop\wm_lab\breach_checker> 