- **Ile procesów tworzy Flask?** W trybie `--debug` tworzy dwa: jeden pilnuje zmian w plikach (reloader), a drugi obsługuje żądania i restartuje się po zmianie kodu.

- **Różnica między `docker-compose.yml` a `docker-compose.override.yml`:** Pierwszy to baza produkcyjna, a drugi zawiera tylko różnice deweloperskie (np. `Dockerfile.dev`, bind mount) dokładane automatycznie (pominięcie: `docker compose -f docker-compose.yml up -d`).

- **Po co kontener deweloperski?** Eliminuje konieczność przebudowy obrazu po każdej zmianie kodu (live reload) przy zachowaniu tego samego środowiska co na produkcji.

- **Teoria o kontenerze deweloperskim:** Kod montowany przez bind mount (`./backend:/app`), osobny `Dockerfile.dev` z narzędziami (np. `pytest`) i tryb `--debug` — nie trafia na produkcję przez większą powierzchnię ataku i wyciek tracebacków/debuggera.

- **3 komendy diagnostyczne dla „wiszącego” kontenera:** 1) `docker compose logs --tail 20 backend` (ślad błędu lub urwane logi), 2) `docker compose ps` i `docker stats --no-stream` (status `Exited`/`Up`, CPU ~0% = blokada, ~100% = pętla), 3) `docker compose top backend` / `docker compose exec` / `docker inspect` (procesy, blokady w bazie, kod wyjścia).

- **Jak odpalić testy z poziomu kontenera?** Poleceniem `docker compose exec backend pytest -v` (lub bez `-v`), co zapewnia właściwe środowisko i dostęp do bazy `db`.