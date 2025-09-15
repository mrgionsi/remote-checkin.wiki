The Remote Check-in system provides a comprehensive REST API built with Flask. All endpoints are prefixed with `/api/v1/` and require JWT authentication for admin operations.

### Authentication Endpoints

| Method | Endpoint                    | Description                             |
| ------ | --------------------------- | --------------------------------------- |
| `POST` | `/api/v1/admin/login`       | Admin user authentication               |
| `POST` | `/api/v1/admin/create-user` | Create new admin user (superadmin only) |
| `GET`  | `/api/v1/admin/profile`     | Get current user profile                |

### Room Management

| Method   | Endpoint             | Description                    |
| -------- | -------------------- | ------------------------------ |
| `GET`    | `/api/v1/rooms`      | List all rooms for a structure |
| `POST`   | `/api/v1/rooms`      | Create a new room              |
| `GET`    | `/api/v1/rooms/<id>` | Get room details               |
| `PUT`    | `/api/v1/rooms/<id>` | Update room information        |
| `DELETE` | `/api/v1/rooms/<id>` | Delete a room                  |

### Reservation Management

| Method | Endpoint                                        | Description                        |
| ------ | ----------------------------------------------- | ---------------------------------- |
| `GET`  | `/api/v1/reservations`                          | List all reservations              |
| `GET`  | `/api/v1/reservations/<structure_id>`           | Get reservations by structure      |
| `GET`  | `/api/v1/reservations/monthly/<structure_id>`   | Get monthly reservation statistics |
| `POST` | `/api/v1/reservations`                          | Create a new reservation           |
| `GET`  | `/api/v1/reservations/<reservation_id>/clients` | Get clients for a reservation      |

### Client Check-in Process

| Method | Endpoint                                     | Description                                   |
| ------ | -------------------------------------------- | --------------------------------------------- |
| `POST` | `/api/v1/reservations/<id>/client-images`    | Check client image upload status              |
| `GET`  | `/api/v1/images/<reservation_id>/<filename>` | Serve client identity images                  |
| `POST` | `/api/v1/upload-reservation`                 | Upload client documents and complete check-in |

### Email Configuration

| Method | Endpoint                       | Description                |
| ------ | ------------------------------ | -------------------------- |
| `GET`  | `/api/v1/email-config`         | Get email configuration    |
| `POST` | `/api/v1/email-config`         | Update email settings      |
| `GET`  | `/api/v1/email-config/test`    | Test email configuration   |
| `GET`  | `/api/v1/email-config/presets` | Get email provider presets |

### Authentication

All admin endpoints require a valid JWT token in the Authorization header:

```bash
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" \
     http://localhost:8000/api/v1/rooms
```

### Sample API Usage

**Create a new reservation:**

```bash
curl -X POST http://localhost:8000/api/v1/reservations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "reference_id": "RES-001",
    "start_date": "2024-01-15",
    "end_date": "2024-01-17",
    "room_id": 1,
    "clients": [
      {
        "name": "John",
        "surname": "Doe",
        "document_type": "passport",
        "document_number": "AB123456"
      }
    ]
  }'
```