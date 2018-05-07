# Management Endpoints
### Authentication
```POST``` /user/auth --> Authenticate a User.

### Notification
```GET``` /notifications/{token} --> Subscribe to notifications.

### Driver Management 
```GET``` /user/driver/manager/ --> List all drivers with passwords.

```GET``` /user/driver/manager/{driver_id} --> Read a particular driver

```POST``` /user/driver/manager/ --> Create a new driver with a random username and password.

```PUT``` /user/driver/manager/{driver_id} --> Edit a driver.

```DELETE``` /user/driver/manager/{driver_id} --> Delete a driver.

### API User Management
```GET``` /user/api/management/ --> List all API users with tokens.

```GET``` /user/api/management/{api_user_id} --> Read a particular API user.

```POST``` /user/api/management/ --> Create a new API user with a random token.

```PUT``` /user/api/management/{api_user_id} --> Edit an API user.

```DELETE``` /user/api/management/{api_user_id} --> Delete an API user.

### Dispatcher Management
```GET``` /user/dispatcher/manager/ --> List all Dispatchers with passwords.

```GET``` /user/dispatcher/manager/{dispatcher_id} --> Read a particular dispatcher.

```POST``` /user/dispatcher/manager/ --> Create a new dispatcher.

```PUT``` /user/dispatcher/manager/{dispatcher_id} --> Update a dispatcher.

```DELETE``` /user/dispatcher/manager/{dispatcher_id} --> Delete a dispatcher.

### Vehicle Management 
```GET``` /vehicle/manage/ --> List all vehicles.

```GET``` /vehicle/manage/{vehicle_id} --> Read a vehicle.

```POST``` /vehicle/manage/ --> Create a new vehicle, location entry, and status entry.

```PUT``` /vehicle/manage/{vehicle_id} --> Update a vehicle.

```DELETE``` /vehicle/manage/{vehicle_id} --> Delete a vehicle, its status entry, and its location entry.

---



