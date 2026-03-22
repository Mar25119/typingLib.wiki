```
# Примеры кода

## Основная функция
```python
from typing import List, Dict, Union

User = Dict[str, Union[str, int]]

def filter_adults(users: List[User]) -> List[User]:
    return [user for user in users if user["age"] >= 18]
```

## Тестовые данные
```python
test_users = [
    {"name": "Алиса", "age": 25},
    {"name": "Боб", "age": 17},
    {"name": "Вася", "age": 30}
]

adults = filter_adults(test_users)
```

## Вывод
```
Совершеннолетние пользователи:
- Алиса, 25 лет
- Вася, 30 лет
```

Вы можете изменить `test_users` и запустить скрипт повторно.
```
