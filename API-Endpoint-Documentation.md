
Login : ```POST /OpenFleetr/user/auth```

---

Driver List : ```GET /OpenFleetr/user/driver```

Driver Read : ```GET /OpenFleetr/user/driver/{driver_id}``` 

Driver Update : ```PUT /OpenFleetr/user/driver/{driver_id}```

Driver Create : ```POST /OpenFleetr/user/driver``` 

Driver Delete: ```DELETE /OpenFleetr/user/driver/{driver_id}```

---

Vehicle List : ```GET /OpenFleetr/vehicle```

Vehicle Read : ```GET /OpenFleetr/vehicle/{vehicle_id}```

Vehicle Update : ```PUT /OpenFleetr/vehicle/{vehicle_id}```

Vehicle Create : ```POST /OpenFleetr/vehicle```

Vehicle Delete : ```DELETE /OpenFleetr/vehicle/{vehicle_id}```

---

Vehicle Location List : ```GET /OpenFleetr/vehicle/location```

Vehicle Location Read : ```GET /OpenFleetr/vehicle/location/{vehicle_id}```

Vehicle Location Update : ```POST /OpenFleetr/vehicle```

---

Vehicle Status List : ```GET /OpenFleetr/vehicle/status```

Vehicle Status Read : ```GET /OpenFleetr/vehicle/status/{vehicle_id}```

Vehicle Location Update : ```PUT /OpenFleetr/vehicle/status/{vehicle_id}```

---

Vehicle Checkout : ```PUT /OpenFleetr/vehicle/checking/{vehicle_id}```

Vehicle Checkin : ```POST /OpenFleetr/vehicle/checking```

---

Dispatch Orders List : ```GET /OpenFleetr/vehicle/dispatch```

Dispatch Order Read : ```GET /OpenFleetr/vehicle/dispatch/{order_id}```

Dispatch Order Create : ```PUT /OpenFleetr/vehicle/dispatch/{vehicle_id}```

Dispatch Order Cancel : ```DELETE /OpenFleetr/vehicle/dispatch{order_id}```

---

Vehicle Location History List : ```GET /OpenFleetr/vehicle/location/history```

Vehicle Location History Read : ```GET /OpenFleetr/vehicle/location/history/{vehicle_id}```

---

Vehicle Status History List : ```GET /OpenFleetr/vehicle/status/history```

Vehicle Status History Read : ```GET /OpenFleetr/vehicle/status/history/{vehicle_id}```

---

Dispatch Order History : ```GET /OpenFleetr/vehicle/dispatch/history```

Vehicle Dispatch Order History : ```GET /OpenFleetr/vehicle/dispatch/history/{vehicle_id}```

---

Notifications Service : ```ws://OpenFleetr/notifications/{user_token}```

---
