PS C:\Users\jakub\Desktop\wm_lab\breach_checker> docker compose exec backend touch /tmp/test           
touch: cannot touch '/tmp/test': Read-only file system

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"
PS C:\Users\jakub\Desktop\wm_lab\breach_checker> docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system

What's next:
    Debug this Compose error with Gordon → docker ai "help me fix this compose error"
PS C:\Users\jakub\Desktop\wm_lab\breach_checker> docker compose exec backend grep CapEff /proc/1/status
CapEff: 0000000000000000

