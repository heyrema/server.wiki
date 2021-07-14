# Template API
A template is a basic boilerplate that can be used to create certificates.

The template API is used to create, manage, update, extend, and remove templates.
As of now, it isn't authenticated. It functions as a REST API, supporting a variety of routes and methods.

All APIs are mounted on the `/api` route, including the template API.

The following routes and methods are supported in the template API.

## `/api/template`
This route supports 3 methods: `GET`, `POST`, and `DELETE`.

### `GET`
Retrieves the names of all templates.

```http
GET /api/template
```
```json
{
	"msg": "3 template(s) found!",
	"count": 1,
	"data": [
		"empty-curly-borders",
		...
	]
}
```

### `POST`
Creates a new template.

```http
POST http://localhost:8080/api/template
Content-Type: application/json

{
	"name": "empty-curly-borders",
	"title": "Empty, Curly Borders",
	"background": "stock/empty/curly-borders.png",
	"dimensions": {
		"x": 990,
		"y": 765
	},
	"fields": [
		{ ... },
		{ ... }
	]
}
```
```json
{
	"data": {
		"name": "empty-curly-borders",
		"title": "Empty, Curly Borders",
		"background": "stock/empty/curly-borders.png",
		"dimensions": {
			"x": 990,
			"y": 765
		},
		"fields": [
			{ ... },
			{ ... }
		],
		"date": "2021-07-11T12:47:31.771Z"
	},
	"msg": "Template created!"
}
```

### `DELETE`
Deletes multiple templates.
Currently, it only supports deleting ALL templates at once.

```http
DELETE /api/template
```
```json
{
	"msg": "All templates deleted!",
	"data": [
		"empty-curly-borders",
		...
	],
	"count": 3
}
```

## `/api/template/{name}`
This route is used for operations pertaining to the template identified by `{name}`.
It supports the `GET`, `PATCH`, and `DELETE` methods.

### `GET`
Retrieves a particular template.

```http
GET /api/template/empty-curly-borders
```
```json
{
	"msg": "Template found!",
	"data": {
		"name": "empty-curly-borders",
		"title": "Empty, Curly Borders",
		"background": "stock/empty/curly-borders.png",
		"dimensions": {
			"x": 990,
			"y": 765
		},
		"fields": [
			{ ... },
			{ ... }
		],
		"date": "2021-07-11T12:53:36.294Z"
	}
}
```

### `PATCH`
Update a particular template.

```http
PATCH /api/template/empty-curly-borders
Content-Type: application/json

{
	"dimensions": {
		"x": 400,
		"y": 500
	},
	"title": "Chappal",
	"fields": [
		{
			"name": "Surname",
			"delete": true
		},
		{
			"name": "DP",
			"position": {
				"x": 200,
				"y": 300
			}
		}
	]
}
```
```json
{
	"data": {
		"name": "empty-curly-borders",
		"title": "Chappal",
		"background": "stock/empty/curly-borders.png",
		"dimensions": {
			"x": 400,
			"y": 500
		},
		"fields": [
			{
				"name": "Name",
				...
			},
			{
				"name": "DP",
				"position": {
					"x": 200,
					"y": 300
				},
				...
			}
		],
		"date": "2021-07-11T13:01:32.711Z"
	},
	"msg": "Template updated!"
}
```

### `DELETE`
Deletes a particular template.

```http
DELETE /api/template/empty-curly-borders
```
```json
{
	"msg": "Template deleted!",
	"data": {
		"name": "empty-curly-borders",
		"title": "Chappal",
		"background": "stock/empty/curly-borders.png",
		"dimensions": { ... },
		"fields": [
			{ ... },
			{ ... }
		],
		"date": "2021-07-11T13:01:32.711Z"
	}
}
```

## `/api/template/{name}/preview`
This route supports only `GET` requests and returns a
preview of the template identified by `{name}`. The format
is PNG by default. If the query parameter `pdf` is provided
with any value, the preview is rendered and returned
as a PDF.

- PNG:
  ```http
  GET /api/template/empty-curly-borders/preview
  ```
- PDF:
  ```http
  GET /api/template/empty-curly-borders/preview?pdf
  ```

## `/api/template/{name}/extend`
This route supports only `POST` requests and is used to create
new templates inheriting properties from the existing template
identified by `{name}`.

### `POST`
Creates a new template based on an existing template.

```http
POST /api/template/empty-curly-borders/extend
Content-Type: application/json

{
	"name": "empty-curly-borders-new",
	"dimensions": {
		"x": 400,
		"y": 500
	},
	"title": "Kurta",
	"fields": [
		{
			"name": "Surname",
			"delete": true
		},
		{
			"name": "DP",
			"image": {
				"expectedSize": {
					"x": 30,
					"y": 34
				}
			},
			"value": "data:image/png;base64,iVBORw0KG...CYII=",
			"fixed": true
		}
	]
}
```
```json
{
	"data": {
		"name": "empty-curly-borders-new",
		"title": "Kurta",
		"background": "stock/empty/curly-borders.png",
		"dimensions": { ... },
		"fields": [
			{
				"name": "Name",
				...
			},
			{
				"value": "data:image/png;base64,iVBORw0KG...CYII=",
				"name": "DP",
				"image": {
					"expectedSize": {
						"x": 30,
						"y": 34
					}
				},
				"fixed": true,
				...
			}
		],
		"date": "2021-07-11T13:14:40.685Z"
	},
	"msg": "Template created!"
}
```

## `/api/template/{name}/export`
This route supports only `GET` requests and returns and triggers
the download of the exported JSON document for the existing template
identified by `{name}`.

### `GET`
```http
GET /api/template/empty-curly-borders/export
```
```json
{
	"name": "empty-curly-borders",
	"title": "Empty, Curly Borders",
	"background": "data:image/svg+xml;base64,PD94bW...iIgb2Zm=",
	"dimensions": {
		"x": 990,
		"y": 765
	},
	"fields": [
		{ ... },
		{ ... }
	]
}
```

# Made with ❤ by [Param](https://www.paramsid.com).