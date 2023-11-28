# API Reference

## Missions

Mission parameters:

| Parameter       | Type     | Description                            |
| :-------------- | :------- | :------------------------------------- |
| `spacecraft_id` | `id`     | **Required**. Spacecraft ID            |
| `planet_id`     | `id`     | **Required**. Planet ID                |
| `duration`      | `int`    | **Required**. Mission duration in days |
| `description`   | `string` | **Required**. Mission description      |
| `start_date`    | `date`   | **Required**. Mission start date       |



### Index

```http
  GET /missions
```

> Returns all missions


### Get mission

```http
  GET /missions/:id
```

| Parameter | Type     | Description                       |
| :-------- | :------- | :-------------------------------- |
| `id`      | `string` | **Required**. Mission ID |

> Returns mission with given ID

### Create mission

```http
  POST /missions
```

Payload:

| Parameter       | Type     | Description                            |
| :-------------- | :------- | :------------------------------------- |
| `spacecraft_id` | `id`     | **Required**. Spacecraft ID            |
| `planet_id`     | `id`     | **Required**. Planet ID                |
| `duration`      | `int`    | **Required**. Mission duration in days |
| `description`   | `string` | **Required**. Mission description      |
| `start_date`    | `date`   | **Required**. Mission start date       |

> Creates a new mission with status scheduled

### Update mission

```http
  PUT /missions/:id
```
> Updates a mission

### Delete mission

```http
  DELETE /missions/${id}
```

> Deletes a mission

## Missions per spacecraft

### Index

```http
  GET/spacecrafts/:spacecraft_id/missions
```

| Parameter | Type     | Description                       |
| :-------- | :------- | :-------------------------------- |
| `spacecraft_id`      | `string` | **Required**. Spacecraft ID |

> Returns all missions for a given spacecraft