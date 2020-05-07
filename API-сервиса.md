# API

### GET /nodes/info

Возвращает словарь: 

node_id -> [double double] (lon lat)
```json
{
    "111": [
        38.9446268,
        45.0551932
    ],
}
```

### GET /links/info

Возвращает массив: 

[[node_id, node_id], ...]
```json
[["295168889", "297087349"],["297087349", "295168889"],]
```

### GET /objects/info

Возвращает словарь: 

object_id -> 
* type: str ('infrastructure', 'other')
* name: str (Например, 'hospital')
* location: [double double] (lon lat)
* ref: node_id
```json
{
    "111": {
        "type": "infrastructure",
        "name": "hospital",
        "location": [
            39.0625176,
            45.0233715
        ],
        "ref": "222"
    },
}
```

### POST /objects/find/closest

Параметры:
* nodes: node_id[] - узлы (любые)
* metrics: "to" | "from" | "to-from" - способ измерения расстояния (туда, обратно, туда-обратно)

```json
{
    "nodes": ["111", "222", "333"],
    "metrics": "to-from"
}
```
Возвращает словарь: node_id -> node_id, т.е. ближайший объект
```json
{
    "111": "777",
    "222": "333",
    "...": "..."
}
```

### POST /objects/find/in_radius
Параметры:
* nodes: node_id[]
* metrics: "to" | "from" | "to-from"
* max_dist: double - максимальное расстояние
```json
{
    "nodes": ["111", "222", "333"],
    "metrics": "to-from",
    "max_dist": 500
}
```
Возвращает словарь: node_id -> node_id[]
```json 
{
    "111": ["444"],
    "222": [],
    "333": ["444", "555"]
}
```

### POST /objects/find/optimal

Параметры:
* nodes: node_id[]
* criterion: "closest-furthest"|"min-dist-sum"|"min-tree-weight"
* metrics: "to" | "from" | "to-from"
```json
{
    "nodes": ["111", "222", "333"],
    "criterion": "min-tree-weight",
    "metrics": "to-from"
}
```
Возвращает node_id
```json
{
    "object_id": "444"
}
```
### POST /shortest_paths_tree
    
Параметры:
* nodes: node_id[]
* object: node_id

Возвращает дерево кратчайших путей, вес дерева и сумму кратчайших путей:

```json
   {
        "tree_weight": 500,
        "paths_weight": 1000,
        "shortest_paths_tree": {
            "root": {
                "node_id": "123",
                "children": [
                    {
                        "node_id": "456",
                        "...": "..."
                    }
                ]
            }
        }
    }
```

### POST /clustering

Параметры:
* nodes: node_id[]
* clusters_n: int
* metrics: "to" | "from" | "to-from"
```json
{
    "nodes": ["111", "222", "333"],
    "clusters_n": 5,
    "metrics": "to-from"
}
```

Возвращает `clusters_n` дендрограмм:
```json
[
    "Массив дендрограмм",
    [
        "Словарь-массив с индексами номерами кластеров",
        [
            "К кластеру 0 подключился кластер 2 на высоте 5",
            {
                "cluster": 2,
                "height": 5
            },
            "Затем - кластер i на высоте h",
            {
                "...": "..."
            }
        ],
        [
            {
                "cluster": 4,
                "height": 3
            },
            {
                "...": "..."
            }
        ]
    ]
]
```