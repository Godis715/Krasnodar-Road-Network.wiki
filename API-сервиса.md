# API

GET /objects/find/closest

    Параметры
    * from: house_id[]
    * objects: object_id[]
    * metrics: "to"|"from"|"to-from"
    * velocity: double

    Возвращает словарь: house_id -> (object_id, node[]), т.е. пары (ближайший объект, путь до объекта)

GET /objects/find/in_radius

    Параметры:
    * from: house_id[]
    * objects: object_id[]
    * metrics: "to"|"from"|"to-from"
    * max_radius: double
    * velocity: double

    Возвращает словарь: house_id -> object_id[]

GET /objects/find/optimal

    Параметры:
    * from: house_id[]
    * criterion: "closest-furthest"|"min-dist-sum"|"min-tree-weight"
    * metrics: "to"|"from"|"to-from"
    * velocity: double

    Возвращает house_id

