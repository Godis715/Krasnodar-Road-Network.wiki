# API

### GET /objects/find/closest

Параметры:
* buildings: node_id[] - узлы "дома"
* metrics: "to" | "from" | "to-from" - способ измерения расстояния (туда, обратно, туда-обратно)

```json
{
    "buildings": ["111", "222", "333"],
    "metrics": "from-to"
}
```
Возвращает словарь: node_id -> (node_id, node[]), т.е. пары (ближайший объект, путь до объекта)
```json
{
    "111": {
        "object_id": "777",
        "paths": ["111", "888", "777"]
    },
    "222": {
        "...": "..."
    }
}
```

### GET /objects/find/in_radius
Параметры:
* buildings: node_id[]
* metrics: "to" | "from" | "to-from"
* max_dist: double - максимальное расстояние
```json
{
    "buildings": ["111", "222", "333"],
    "metrics": "from-to",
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

### GET /objects/find/optimal

Параметры:
* buildings: node_id[]
* criterion: "closest-furthest"|"min-dist-sum"|"min-tree-weight"
* metrics: "to" | "from" | "to-from"
```json
{
    "buildings": ["111", "222", "333"],
    "criterion": "min-tree-weight",
    "metrics": "from-to"
}
```
Возвращает node_id
```json
{
    "object_id": "444"
}
```
### GET /shortest_paths_tree
    
Параметры:
* buildings: node_id[]
* object: node_id
* metrics: "to" | "from" | "to-from" (нужно?)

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

### GET /clustering

Параметры:
* buildings: node_id[]
* metrics: "to" | "from" | "to-from" (нужно?)
* clusters_n: int
```json
{
    "buildings": ["111", "222", "333"],
    "metrics": "from-to"
}
```

Возвращает `clusters_n` дендрограмм:
```json
[
    {
        "height": 1,
        "children": [
            {
                "height": 3,
                "...": "..."
            },
            {
                "...": "..."
            }
        ]
    },
    {
        "...": "..."
    }
]
```