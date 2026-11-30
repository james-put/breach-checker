zadanie 1
PS C:\Users\jakub\Desktop\wm_lab\breach_checker> docker compose ps 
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

 zadanie2
 