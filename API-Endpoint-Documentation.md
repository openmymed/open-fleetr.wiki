HTTP Request Type | Endpoint | Results
--------|---------------------|--------
{POST}  |/OpenFleetr/user/auth | user token and id
{GET}   |/OpenFleetr/user/driver/{driver_id} | driver details
{GET}   |/OpenFleetr/user/driver | list of drivers
{PUT}   |/OpenFleetr/user/driver/{driver_id} | updates a driver
{POST}  |/OpenFleetr/user/driver | creates a new driver with a random username and password
{DELETE}|/OpenFleetr/user/driver/{driver_id} | deletes a driver
{GET}   |/OpenFleetr/vehicle/{vehicle_id} |  vehicle details
{GET}   |/OpenFleetr/vehicle | list of vehicles
{PUT}   |/OpenFleetr/vehicle/{vehicle_id} | updates a vehicle
{POST}  |/OpenFleetr/vehicle | creates a new vehicle
{DELETE}|/OpenFleetr/vehicle/{vehicle_id} | deletes a vehicle

