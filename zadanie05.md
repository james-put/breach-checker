zadanie 1
PS C:\Users\jakub\Desktop\wm_lab\breach_checker> docker compose ps
[+] up 5/5
 ✔ Image breach_checker-frontend       Built                  2.0s
 ✔ Image breach_checker-backend        Built                  2.0s
 ✔ Container breach_checker-db-1       Healthy                0.0s
 ✔ Container breach_checker-backend-1  Healthy                5.6s
 ✔ Container breach_checker-frontend-1 Started    
NAME                        IMAGE                                                                     COMMAND                  SERVICE    CREATED          STATUS                    PORTS
breach_checker-backend-1    breach_checker-backend                                                    "python app.py"          backend    22 seconds ago   Up 18 seconds (healthy)   5000/tcp
breach_checker-db-1         postgres:16-alpine                                                        "docker-entrypoint.s…"   db         5 minutes ago    Up 5 minutes (healthy)    5432/tcp
breach_checker-frontend-1   sha256:ab911a3731f969eb042d9997dbf485505291e617f76f5b9f8ce5b07262026a94   "/docker-entrypoint.…"   frontend   11 minutes ago   Up 5 minutes              0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

 => [backend] resolving provenance for metadata file                                             0.0s
[+] up 5/5
 ✔ Image breach_checker-frontend       Built                                                      1.0s
 ✔ Image breach_checker-backend        Built                                                      0.9s
 ✔ Container breach_checker-frontend-1 Running                                                    0.0s
 ✔ Container breach_checker-db-1       Healthy                                                    3.3s
 ✔ Container breach_checker-backend-1  Healthy        

 zadanie3
 
 backend-1   | 172.21.0.4 - - [03/Dec/2026 12:53:38] "POST /check HTTP/1.1" 200 -
backend-1   | check: hash=bc454...
backend-1   | 172.21.0.4 - - [03/Dec/2026 12:53:38] "POST /check HTTP/1.1" 200 -
backend-1   | 127.0.0.1 - - [03/Dec/2026 12:53:43] "GET /health HTTP/1.1" 200 -

knjkhjjkjnknjk
po restarcie
backend-1   |  * Running on http://127.0.0.1:5000
backend-2   | check: hash=bc454...
backend-2   | 172.21.0.4 - - [03/Dec/2026 12:55:05] "POST /check HTTP/1.1" 200 -