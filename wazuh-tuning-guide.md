# Wazuh – Tuning indeksów i pamięci RAM
### Retencja 180 dni | Docker Compose | Krok po kroku

---

## 1. Zwiększenie limitu JVM Heap

Domyślnie Wazuh Indexer ma ustawione 2GB heap co jest za mało przy większych deploymentach.
Zasada: **heap = 50% dostępnej RAM kontenera, max 32GB**.

**Sprawdź aktualne ustawienie:**
```bash
docker inspect wazuh-wazuh.indexer-1 | grep -i java_opts
docker stats wazuh-wazuh.indexer-1 --no-stream
```

**Zmień w `docker-compose.yml`:**
```yaml
services:
  wazuh.indexer:
    environment:
      - "OPENSEARCH_JAVA_OPTS=-Xms4g -Xmx4g"
```

> Przykład: host ma 16GB RAM → kontener dostaje ~9GB → ustaw `-Xms4g -Xmx4g`

**Restart:**
```bash
docker-compose down && docker-compose up -d
```

**Weryfikacja po restarcie:**
```bash
docker exec wazuh-wazuh.indexer-1 env | grep JAVA_OPTS
docker stats wazuh-wazuh.indexer-1 --no-stream
```

---

## 2. Zwiększenie limitu shardów (jeśli zatrzymało indeksowanie)

Objaw: filebeat loguje błąd `this cluster currently has [1000]/[1000] maximum shards open`
i nowe alerty przestają być zapisywane.

**Zwiększ limit natychmiast (bez restartu):**
```bash
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  -X PUT "https://localhost:9200/_cluster/settings" \
  -H "Content-Type: application/json" \
  -d '{"persistent": {"cluster.max_shards_per_node": 2000}}'
```

**Sprawdź ile shardów aktualnie masz:**
```bash
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  "https://localhost:9200/_cat/indices/wazuh-alerts-4.x-*?v&s=index:asc&h=index,pri,rep,store.size" \
  | head -30
```

---

## 3. Usunięcie starych indeksów (jednorazowe sprzątanie)

Przed ustawieniem automatycznej retencji usuń ręcznie stare dane.
Poniższe komendy usuwają indeksy alertów starsze niż 6 miesięcy.

```bash
# Usuń wszystkie indeksy z 2025 roku (dostosuj do swoich potrzeb)
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  -X DELETE "https://localhost:9200/wazuh-alerts-4.x-2024.*"

docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  -X DELETE "https://localhost:9200/wazuh-alerts-4.x-2025.01.*"

docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  -X DELETE "https://localhost:9200/wazuh-alerts-4.x-2025.02.*"

# itd. - usuń miesiące starsze niż 180 dni
```

**Sprawdź stan po usunięciu:**
```bash
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  "https://localhost:9200/_cat/count/wazuh-alerts-4.x-*?v"
```

---

## 4. Automatyczna polityka retencji ISM (180 dni)

ISM (Index State Management) automatycznie usuwa indeksy starsze niż zadany okres.
Wystarczy wykonać **raz** – polityka sama przypina się do nowych indeksów.

**Dodaj politykę przez API:**
```bash
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  -X PUT "https://localhost:9200/_plugins/_ism/policies/wazuh-alerts-cleanup" \
  -H "Content-Type: application/json" \
  -d '{
    "policy": {
      "description": "Usuwaj indeksy wazuh-alerts starsze niz 180 dni",
      "default_state": "hot",
      "states": [
        {
          "name": "hot",
          "actions": [],
          "transitions": [
            {
              "state_name": "delete",
              "conditions": {
                "min_index_age": "180d"
              }
            }
          ]
        },
        {
          "name": "delete",
          "actions": [{"delete": {}}],
          "transitions": []
        }
      ],
      "ism_template": [
        {
          "index_patterns": ["wazuh-alerts-4.x-*"],
          "priority": 100
        }
      ]
    }
  }'
```

**Sprawdź czy polityka została dodana:**
```bash
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  "https://localhost:9200/_plugins/_ism/policies/wazuh-alerts-cleanup" \
  | python3 -m json.tool
```

---

## 5. Aktualizacja istniejącej polityki ISM

Jeśli polityka już istnieje i chcesz zmienić np. okres retencji:

```bash
# Krok 1 – pobierz _seq_no i _primary_term
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  "https://localhost:9200/_plugins/_ism/policies/wazuh-alerts-cleanup" \
  | python3 -m json.tool

# Krok 2 – zaktualizuj podając wartości z kroku 1
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  -X PUT "https://localhost:9200/_plugins/_ism/policies/wazuh-alerts-cleanup?if_seq_no=5&if_primary_term=1" \
  -H "Content-Type: application/json" \
  -d '{ ...nowa treść polityki... }'
```

**Alternatywnie – usuń i dodaj od nowa (prościej):**
```bash
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  -X DELETE "https://localhost:9200/_plugins/_ism/policies/wazuh-alerts-cleanup"

# Następnie wykonaj komendę z punktu 4
```

---

## 6. Weryfikacja zdrowia klastra

```bash
# Stan klastra (powinno być GREEN)
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  "https://localhost:9200/_cluster/health?pretty"

# Zużycie heap i RAM per node
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  "https://localhost:9200/_cat/nodes?v&h=name,heap.percent,heap.current,heap.max,ram.percent"

# Liczba aktualnych shardów
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  "https://localhost:9200/_cat/shards?v" | wc -l

# Ostatni zindeksowany alert (sprawdź timestamp)
docker exec wazuh-wazuh.indexer-1 curl -sk \
  -u admin:HASLO \
  "https://localhost:9200/wazuh-alerts-4.x-*/_search?sort=timestamp:desc&size=1" \
  | python3 -m json.tool
```

---

## Podsumowanie – kolejność działań

| Krok | Akcja | Kiedy |
|------|-------|-------|
| 1 | Zwiększ JVM heap w docker-compose.yml | Przy pierwszej konfiguracji |
| 2 | Zwiększ limit shardów przez API | Gdy indeksowanie przestało działać |
| 3 | Usuń stare indeksy ręcznie | Jednorazowo, przed wdrożeniem ISM |
| 4 | Dodaj politykę ISM przez API | Jednorazowo – potem działa automatycznie |
| 5 | Zweryfikuj stan klastra | Po każdej zmianie |

---

## Szybkie wskazówki

- Heap nigdy nie powinien przekraczać **32GB** (granica JVM compressed oops)
- Shard limit `2000` jest bezpieczną wartością dla pojedynczego node'a z 8-16GB RAM
- Polityka ISM sprawdza wiek indeksów co **5 minut** – nie działa natychmiast po dodaniu
- Jeśli klaster ma status **RED** – sprawdź logi: `docker logs wazuh-wazuh.indexer-1 --tail 100`
- Zamień `HASLO` we wszystkich komendach na aktualne hasło admina Wazuh Indexer
