# Routes

**All routes fall under /api/v[version_number]**

### POST /workers
Uploads a new worker to the system. This route will check if data was sent correctly and save the worker metadata into a cloudant database.

**Data Params:**
```
{
  name: string,
  cpf: string,
  birthday: string,
  hiring_date: string,
  resignation_date: string,
  phone: string,
  email: string,
  address: {
	     street: string,
             number: number,
             zip_code: string,
             city: string,
             state: string,
             country: string
	}
  salary: number
}
```
**Success Response:**

**Code:** 200 OK.

**Body:**

```
{
    success: true,
    message: "The worker was successfully uploaded into the system",
    data: worker Object
}
```

**Error Response:**

**Body:**
```
{
    success: false,
    message: [string]
}
```

### PUT /workers/:id
Updates a worker by his id. This route will check if data was sent correctly and update the worker metadata into a cloudant database. The `cpf` will not be changed.

**Data Params:**
```
{
  name: string,
  birthday: string,
  hiring_date: string,
  resignation_date: string,
  phone: string,
  email: string,
  address: {
	     street: string,
             number: number,
             zip_code: string,
             city: string,
             state: string,
             country: string
	}
  salary: number
}
```
**Success Response:**

**Code:** 200 OK.

**Body:**

```
{
    success: true,
    message: "The worker was successfully updated into the system",
    data: worker Object
}
```

**Error Response:**

**Body:**
```
{
    success: false,
    message: [string]
}
```

### GET /workers/
This route will get all the workers registered in our database.

**Success Response:**

**Code:** 200 OK.

**Body:**

```
{
    success: true,
    message: "The worker was successfuly retrieved",
    data: worker Object[]
}
```

**Error Response:**

**Body:**
```
{
    success: false,
    message: [string]
}
```

### GET /workers/:id
This route will get a specific worker by his id.

**Success Response:**

**Code:** 200 OK.

**Body:**

```
{
    success: true,
    message: "The worker was successfuly retrieved",
    data: worker Object
}
```

**Error Response:**

**Body:**
```
{
    success: false,
    message: [string]
}
```

### DELETE /workers/:id
This route will delete a specific worker by his id.

**Success Response:**

**Code:** 200 OK.

**Body:**

```
{
    success: true,
    message: "The worker was successfuly removed",
}
```

**Error Response:**

**Body:**
```
{
    success: false,
    message: [string]
}
```
