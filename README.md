# RESTful API 

This project is a simple RESTful API built with **Node.js** and **Express.js** to manage data about beautiful celebration places around the world. It supports basic CRUD (Create, Read, Update, Delete) operations on a collection of event venues ideal for parties like weddings, birthdays, engagements, and more.

---

## Features

- **GET /** — Retrieve the full list of celebration places.
- **GET /1** — Fetch details of the celebration place with ID `1`.
- **GET /:placeId** — Retrieve details of a celebration place by its dynamic ID.
- **POST /** — Add a new celebration place (via JSON body).
- **PUT /:placeId** — Update an existing celebration place by ID.
- **DELETE /:placeId** — Delete a celebration place by ID.

---

## Data Structure

Each celebration place includes:

- `_id`: Unique identifier (string)
- `name`: Name of the venue
- `location`: Geographic location
- `suitableFor`: Array of party types suited for this place (e.g., Wedding, Birthday)
- `image`: URL string to an image of the venue
- `description`: Brief description highlighting features and ambiance

Example:

```json
{
  "_id": "1",
  "name": "Sunset Soirée Beach",
  "location": "Maldives",
  "suitableFor": ["Engagement", "Wedding", "Surprise Party"],
  "image": "https://yourhost.com/images/sunset-soiree-beach.jpg",
  "description": "A serene white-sand beach venue that glows at sunset, perfect for romantic proposals, intimate weddings, or surprise celebrations."
}

```

## Output

<img width="640" height="154" alt="1" src="https://github.com/user-attachments/assets/3108254b-5a1a-4842-9b30-bf5d9d9d5c56" />
<img width="640" height="360" alt="2" src="https://github.com/user-attachments/assets/7ae78ae2-e25e-44da-8cde-f256471cf4da" />
<img width="632" height="349" alt="3" src="https://github.com/user-attachments/assets/8899fe58-d9b1-48c1-9ccd-c8414fd9aa69" />
<img width="642" height="161" alt="4" src="https://github.com/user-attachments/assets/d8b04709-8cef-4a27-9431-ffff0bc0ce4b" />
<img width="636" height="155" alt="5" src="https://github.com/user-attachments/assets/4a29466e-2449-4ea4-8ae5-7a5bb235f440" />
<img width="630" height="353" alt="6" src="https://github.com/user-attachments/assets/fc38eed7-dee8-435e-bd16-081d7789a266" />
<img width="636" height="360" alt="7" src="https://github.com/user-attachments/assets/eadf4527-ab8f-4c91-9889-af74cfac0c18" />
<img width="638" height="212" alt="8" src="https://github.com/user-attachments/assets/b7ee8d44-70ef-4195-a436-2b8ba4979ce1" />
<img width="642" height="346" alt="9" src="https://github.com/user-attachments/assets/f8af2449-78b5-4132-8063-d0c95f146de6" />

